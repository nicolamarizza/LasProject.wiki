# Configurazione VM

## Creazione su QNAP Virtualization Station

![alt text](screenshots/kdc1/vm_creation/01.png)

![alt text](screenshots/kdc1/vm_creation/02_network.png)

## Installazione Ubuntu Server
![alt text](screenshots/generic_vm_installation/00_try_or_install.png)

![alt text](screenshots/generic_vm_installation/01_language_eng.png)

![alt text](screenshots/generic_vm_installation/02_keyboard_it.png)

![alt text](screenshots/generic_vm_installation/03_ubuntu_server.png)

![alt text](screenshots/kdc1/vm_creation/04_network.png)

![alt text](screenshots/generic_vm_installation/05_proxy_address.png)

![alt text](screenshots/generic_vm_installation/06_mirror_address.png)

![alt text](screenshots/kdc1/vm_creation/07_guided_storage_configuration.png)

## Partizionamento

Questo server dovrà solamente runnare il KDC e un server LDAP, 10GB di root partition sono sufficienti.

In questo server risiederanno le utility dell'amministratore sotto /root, perciò sarebbe opportuno dedicargli una partizione per non perderli
qualora si dovesse reinstallare il sistema operativo.

Allochiamo 20GB di partizione di log in quanto opportuno per un server di auth.

Allochiamo 20GB di /var in quanto hosteremo un database LDAP. Le dimensioni dell'azienda sono ridotte, quindi 20GB dovrebbero essere più che sufficienti.

Alloco una partizione di swap con metodo classico, che con una ram da 8GB ammonta a 12GB.

I restanti 28GB sono allocabili con LVM.

```
/:          10GB
/root:      10GB
/var/log:   20GB
/var:       20GB
/swap:      12GB
```

![alt text](screenshots/kdc1/vm_creation/08_storage_configuration.png)

![alt text](screenshots/kdc1/vm_creation/09_storage_configuration_continue.png)

![alt text](screenshots/generic_vm_installation/10_username_password.png)

![alt text](screenshots/generic_vm_installation/11_skip_ubuntu_pro.png)

![alt text](screenshots/generic_vm_installation/12_install_ssh_server.png)

![alt text](screenshots/generic_vm_installation/13_featured_server_snaps.png)

# Network

Modifichiamo `/etc/netplan/00-installer-config.yaml` in modo da usare le informazioni ottenute tramite dhcp:
```
network:
  version: 2
  ethernets:
    ens1:
      match:
        macaddress: 00:0c:29:80:06:da
      set-name: ens1
      dhcp4: true
      dhcp4-overrides:
        use-dns: true
```

E applichiamo le modifiche
```
netplan apply
```

## SSH

Le principali operazioni di amministrazione avverranno da questo host e coinvolgeranno altri host distribuiti all'interno della rete.
È necessario quindi che l'amministratore abbia accesso remoto a tutti questi host come root.

La scelta dell'algoritmo è personale, solitamente uso ed25519, in quanto la chiave pubblica è breve e facilmente leggibile.

![ssh-keygen](screenshots/kdc1/admin/keygen.png)

# Kerberos

Per il servizio di autenticazione Kerberos ci serviremo dell'implementazione [MIT-Kerberos](https://web.mit.edu/kerberos/) con un backend database [OpenLDAP](https://www.openldap.org/).

## Configurazione database LDAP

Installiamo slapd
```
apt update
apt install slapd
```

![alt text](screenshots/kdc1/ldap/dpkg-reconfigure_04.png)

![alt text](screenshots/kdc1/ldap/dpkg-reconfigure_05.png)

Configuriamo il database
```
dpkg-reconfigure slapd
```

![alt text](screenshots/kdc1/ldap/dpkg-reconfigure_01.png)

![alt text](screenshots/kdc1/ldap/dpkg-reconfigure_02.png)

![alt text](screenshots/kdc1/ldap/dpkg-reconfigure_03.png)

![alt text](screenshots/kdc1/ldap/dpkg-reconfigure_04.png)

![alt text](screenshots/kdc1/ldap/dpkg-reconfigure_05.png)

![alt text](screenshots/kdc1/ldap/dpkg-reconfigure_06.png)

![alt text](screenshots/kdc1/ldap/dpkg-reconfigure_07.png)

![alt text](screenshots/kdc1/ldap/dpkg-reconfigure_output.png)

Per predisporre il database per kerberos è necessario scaricare lo schema che kerberos, ottenibile tramite pacchetto krb5-kdc-ldap
```
apt install krb5-kdc-ldap schema2ldif
```

![alt text](screenshots/kdc1/kerberos/00_default_realm.png)

![alt text](screenshots/kdc1/kerberos/01_servers.png)

![alt text](screenshots/kdc1/kerberos/02_servers.png)

Lo schema verrà automaticamente installato in `/usr/share/doc/krb5-kdc-ldap/kerberos.schema.gz`.
Lo estraiamo:
```
cp /usr/share/doc/krb5-kdc-ldap/kerberos.schema.gz /etc/ldap/schema/
gunzip /etc/ldap/schema/kerberos.schema.gz
```

E lo importiamo come ldif aggiungendolo al `cn=config` tree
```
ldap-schema-manager -i kerberos.schema
```

![alt text](screenshots/kdc1/kerberos_ldap/kerberos_schema.png)

Kerberos si serve di entità amministrative che necessitano di determinati permessi per poter accedere al DIT ed effettuare le loro
operazioni di routine. Queste entità sono `kdc-service` e `kadmin.service`.
Creiamo entrambe queste entità loggandoci come il default slapd admin account:
```
ldapadd -x -D cn=admin,dc=mycompany,dc=lan -W << EOF
dn: uid=kdc-service,dc=mycompany,dc=lan
uid: kdc-service
objectClass: account
objectClass: simpleSecurityObject
userPassword: {CRYPT}x
description: Account used for the Kerberos KDC

dn: uid=kadmin-service,dc=mycompany,dc=lan
uid: kadmin-service
objectClass: account
objectClass: simpleSecurityObject
userPassword: {CRYPT}x
description: Account used for the Kerberos Admin server
EOF
```

![alt text](screenshots/kdc1/kerberos_ldap/add_ldap_entities.png)

La direttiva `userPassword: {CRYPT}x` è solamente un placeholder per la password. Possiamo definirla ora noi manualmente
tramite l'utility tool `ldappasswd`
```
ldappasswd -x -D cn=admin,dc=mycompany,dc=lan -W -S uid=kdc-service,dc=mycompany,dc=lan
ldappasswd -x -D cn=admin,dc=mycompany,dc=lan -W -S uid=kadmin-service,dc=mycompany,dc=lan
```

![alt text](screenshots/kdc1/kerberos_ldap/add_ldap_entities_passwords.png)

Infine settiamo i permessi. Dobbiamo consentire la lettura dell'attributo `krbPrincipalKey` all'agent `kdc-service`
e la scrittura a `kadmin-service`. Inoltre dobbiamo consentire la lettura del kerberos container (vedremo più avanti cosa significa) a `kdc-service`, e la scrittura a `kadmin-service`.
I numeri fra parentesi graffe sono l'id della regola e ne determinano l'ordine di valutazione, è pertanto importante che siano
esattamente questi.
Infine notare che l'indentazione è voluta e fa parte della sintassi ldif:
```
ldapmodify -Q -Y EXTERNAL -H ldapi:/// <<EOF
dn: olcDatabase={1}mdb,cn=config
add: olcAccess
olcAccess: {2}to attrs=krbPrincipalKey
  by anonymous auth
  by dn.exact="uid=kdc-service,dc=mycompany,dc=lan" read
  by dn.exact="uid=kadmin-service,dc=mycompany,dc=lan" write
  by self write
  by * none
-
add: olcAccess
olcAccess: {3}to dn.subtree="cn=krbContainer,dc=mycompany,dc=lan"
  by dn.exact="uid=kdc-service,dc=mycompany,dc=lan" read
  by dn.exact="uid=kadmin-service,dc=mycompany,dc=lan" write
  by * none
EOF
```

![alt text](screenshots/kdc1/kerberos_ldap/add_ldap_entities_permissions.png)

## Configurazione Kerberos

Ora che il database LDAP è configurato ci rimane da configurare Kerberos in modo che lo utilizzi come database backend.

Installiamo il pacchetto krb5-admin-server
```
apt install krb5-admin-server
```

![alt text](screenshots/kdc1/kerberos/admin_server_installation_00.png)

Vengono così generati i file di configurazione `/etc/krb5.conf` e la directory `/etc/krb5kdc`

In `/etc/krb5.conf` scriviamo le informazioni principali del realm, che chiameremo MYCOMPANY.LAN in accordo con la zona DNS
```
[domain_realm]
    .mycompany.lan = MYCOMPANY.LAN
    mycompany.lan = MYCOMPANY.LAN

[libdefaults]
    default_realm = MYCOMPANY.LAN

[realms]
    MYCOMPANY.LAN = {
        default_domain = mycompany.lan
        kdc = kdc1.mycompany.lan
        admin_server = kdc1.mycompany.lan
    }
```

In `/etc/krb5kdc/kdc.conf` settiamo tutte le configurazioni relative al KDC. Alcune opzioni sono di default, per quelle degne di nota fornirò una breve spiegazione.

In [realms] abbiamo le informazioni del default realm:
1) database_module: necessaria per settare il database ldap come backend database
2) key_stash_file: il key stash all'interno del quale storeremo le chiavi di accesso degli agent `kdc-service` e `kadmin.service`
3) acl_file: l'access control list per i permessi dei kerberos principals

In [dbdefaults] abbiamo le impostazioni specifiche del backend database
1) ldap_kerberos_container_dn: il subtree all'interno del quale verranno storati i kerberos principals

In [dbmodules] abbiamo altre opzioni relative al backend database
1) db_library: il database module
2) ldap_kdc_dn: il distinguished name dell'agent `kdc-service`
3) ldap_kadmind_dn: il distinguished name dell'agent `kadmin.service`
4) ldap_service_password_file: contiene le password degli utenti LDAP usati da `kdc-service` e `kadmin.service`
```
[libdefaults]
    forwardable = true
    proxiable = true

[realms]
    MYCOMPANY.LAN = {
        database_module = openldap_ldapconf
        admin_keytab = FILE:/etc/krb5kdc/kadm5.keytab
        key_stash_file = /etc/krb5kdc/stash
        acl_file = /etc/krb5kdc/kadm5.acl
        default_principal_flags = +preauth
    }

[dbdefaults]
    ldap_kerberos_container_dn = cn=krbContainer,dc=mycompany,dc=lan

[dbmodules]
    openldap_ldapconf = {
        db_library = kldap

        # if either of these is false, then the ldap_kdc_dn needs to
        # have write access
        disable_last_success = true
        disable_lockout  = true

        # this object needs to have read rights on
        # the realm container, principal container and realm sub-trees
        ldap_kdc_dn = "uid=kdc-service,dc=mycompany,dc=lan"

        # this object needs to have read and write rights on
        # the realm container, principal container and realm sub-trees
        ldap_kadmind_dn = "uid=kadmin-service,dc=mycompany,dc=lan"

        ldap_service_password_file = /etc/krb5kdc/service.keyfile
        ldap_servers = ldapi:///
        ldap_conns_per_server = 5
    }

[logging]
    default = FILE:/var/log/krb5/kdc.log
    kdc = FILE:/var/log/krb5/kdc.log
```

Creiamo la directory per i file di log
```
mkdir /var/log/krb5
```

Ora creiamo il file relativo all'opzione `ldap_service_password_file`:
```
kdb5_ldap_util -D cn=admin,dc=mycompany,dc=lan stashsrvpw -f /etc/krb5kdc/service.keyfile uid=kdc-service,dc=mycompany,dc=lan
kdb5_ldap_util -D cn=admin,dc=mycompany,dc=lan stashsrvpw -f /etc/krb5kdc/service.keyfile uid=kadmin-service,dc=mycompany,dc=lan
```

![alt text](screenshots/kdc1/kerberos/service_keyfile.png)

Ora siamo pronti per creare il realm:
```
kdb5_ldap_util -D cn=admin,dc=mycompany,dc=lan create -r MYCOMPANY.LAN -s -H ldapi:///
```

![alt text](screenshots/kdc1/kerberos/create_realm.png)

Per permettere le normali operazioni di amministrazione è necessario aggiungere i permessi dell'admin principal al file `/etc/krb5kdc/kadm5.acl`. In questo caso stiamo dando tutti i permessi ai principals aventi "admin" instance:
```
*/admin@MYCOMPANY.LAN *
```

Possiamo ora avviare il kdc e l'admin server
```
systemctl start krb5-kdc.service krb5-admin-server.service
```

![alt text](screenshots/kdc1/kerberos/start_services.png)

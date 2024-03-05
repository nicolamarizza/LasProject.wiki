# Configurazione VM

## Creazione su QNAP Virtualization Station

![alt text](screenshots/crm/vm_creation/01.png)

![alt text](screenshots/crm/vm_creation/02_network.png)

## Installazione Ubuntu Server
![alt text](screenshots/generic_vm_installation/00_try_or_install.png)

![alt text](screenshots/generic_vm_installation/01_language_eng.png)

![alt text](screenshots/generic_vm_installation/02_keyboard_it.png)

![alt text](screenshots/generic_vm_installation/03_ubuntu_server.png)

![alt text](screenshots/crm/vm_creation/04_network.png)

![alt text](screenshots/generic_vm_installation/05_proxy_address.png)

![alt text](screenshots/generic_vm_installation/06_mirror_address.png)

![alt text](screenshots/crm/vm_creation/07_guided_storage_configuration.png)

## Partizionamento

In questo server hosteremo il nostro sito CRM.

Per la root partition 20GB sono più che sufficienti, in quanto non dovremo installare molti programmi.

Supponiamo di avere 48GB di ram, alloco una partizione di swap da 25GB (circa 0.5*ram)

Riservo 50GB di log

Per questa dimostrazione dovremo hostare un solo sito, comunque dobbiamo tenere in considerazione che potremmo
volerne hostare altri. Supponiamo che ciascun sito occupi 50GB, 40GB di sito e 10GB di database. Possiamo hostare
un massimo di 3 siti.

Alloco lo spazio rimanente a root

```
/:              25GB
/var/log:       50GB
/var/www:       120GB
/var:           30GB
/swap:          25GB
```

![alt text](screenshots/crm/vm_creation/08_storage_configuration.png)

![alt text](screenshots/crm/vm_creation/09_storage_configuration_continue.png)

![alt text](screenshots/generic_vm_installation/10_username_password.png)

![alt text](screenshots/generic_vm_installation/11_skip_ubuntu_pro.png)

![alt text](screenshots/generic_vm_installation/12_install_ssh_server.png)

![alt text](screenshots/generic_vm_installation/13_featured_server_snaps.png)


# Overview

A scopo dimostrativo questo webserver avrà 4 pagine:
1) crm.mycompany.lan/anon/: non richiede nè autenticazione nè autorizzazione
2) crm.mycompany.lan/common/: richiede autenticazione kerberos, nessuna autorizzazione
3) crm.mycompany.lan/sales/: richiede autenticazione kerberos e appartenenza del client al dipartimento vendite
4) crm.mycompany.lan/customercare/: richiede autenticazione kerberos e appartenenza del client al dipartimento customercare

Ovviamente i dettagli implementativi del webserver in sè verranno semplificati e ci limiteremo solamente ad analizzare le risposte
per verificare il corretto funzionamento del meccanismo di autentcazione/autorizzazione.

# File statici del webserver

Installiamo apache2
```bash
apt update
apt install apache2
```

Durante l'installazione verrà automaticamente creato l'unix user `www-data`.

I file statici verranno serviti dalla directory `/var/www/crm`. Se non esiste già la creiamo e ne modifichiamo l'ownership in modo che www-data
vi abbia accesso
```bash
mkdir /var/www/crm
chown -R www-data:www-data /var/www/
```

La directory `/var/www/crm` conterrà le seguenti directory, ciascuna contenente il proprio index.html
1) `anon/index.html`:
```html
<html>
    <body>
        <h1>Anonymous area</h1>
    </body>
</html>
```
2) `common/index.html`:
```html
<html>
    <body>
        <h1>Page reserved to generic Kerberos principals</h1>
    </body>
</html>
```
3) `sales/index.html`:
```html
<html>
    <body>
        <h1>Page reserved to the sales department</h1>
    </body>
</html>
```
4) `customercare/index.html`:
```html
<html>
    <body>
        <h1>Page reserved to the customercare department</h1>
    </body>
</html>
```

La struttura finale dei file statici è questa:

![alt text](screenshots/crm/var_www_tree.png)


# Autenticazione Kerberos

Il processo di autenticazione Kerberos storicamente veniva gestito dal modulo apache mod_auth_kerb, ora sostituito da [mod_auth_gssapi](https://github.com/gssapi/mod_auth_gssapi).
Questo modulo astrae i dettagli implementativi del meccanismo di autenticazione sottostante (nel nostro caso appunto Kerberos) esponendo un GSSAPI (Generic Security Services API).

Il meccanismo che utilizza è [www-authenticate:Negotiate](https://www.ietf.org/rfc/rfc4559.txt), ne dovremo quindi tenere
conto quando faremo i nostri test con curl.
Questo modulo consente comunque [www-authenticate:Basic](https://datatracker.ietf.org/doc/html/rfc7617) come meccanismo di fallback, nel caso di kerberos
proverà ad ottenere un TGT loggandosi come kerberos principal utilizzando username e password forniti tramite http request


Installiamo i pacchetti necessari
```bash
apt install krb5-user libapache2-mod-auth-gssapi
```

![alt text](screenshots/crm/krb5_01.png)

![alt text](screenshots/crm/krb5_02.png)

![alt text](screenshots/crm/krb5_03.png)

Modifichiamo `/etc/krb5.conf`, impostando il default realm e inserendo il nome DNS del KDC server:
```
[libdefaults]
        default_realm = MYCOMPANY.LAN
        kdc_timesync = 1
        ccache_type = 4
        forwardable = true
        proxiable = true

[realms]
        MYCOMPANY.LAN = {
                kdc = kdc1.mycompany.lan
                admin_server = kdc1.mycompany.lan
                krb_master = kdc1.mycompany.lan
        }

[domain_realm]
        .mycompany.lan = MYCOMPANY.LAN
        mycompany.lan = MYCOMPANY.LAN
```

Ora dobbiamo registrare il servizio CRM come kerberos principal. Torniamo al server kdc1.mycompany.lan ed eseguiamo:
```bash
kadmin.local addprinc -randkey HTTP/crm.mycompany.lan
```

Utilizziamo l'opzione -randkey in quanto non è importante impostare una password, perchè ora creeremo un keytab che il webserver utilizzerà per
autenticarsi verso il KDC:
```bash
kadmin.local ktadd -k ./http.keytab HTTP/crm.mycompany.lan
```

![alt text](screenshots/crm/ktadd.png)

Ora non ci resta che spostare questo file nel webserver. Decidiamo di storarlo come `/etc/apache2/http.keytab`.
Non dimentichiamoci di settare i permessi in modo tale che sia leggibile dall'utente www-data:
```bash
chown www-data:www-data /etc/apache2/http.keytab
```

# Autorizzazione LDAP


Il processo di autorizzazione verrà gestito dal modulo [mod_authnz_ldap](https://httpd.apache.org/docs/2.4/mod/mod_authnz_ldap.html).

Questo modulo prevede due fasi: la fase di autenticazione e la fase di autorizzazione.
Durante la fase di autenticazione di default si serve del meccanismo [www-authenticate:Basic](https://datatracker.ietf.org/doc/html/rfc7617) per cercare all'interno del DIT l'utente con l'username ottenuto dalla richiesta http, e prova a loggarsi usando la password fornita. Dopo di che passa alla fase di autorizzazione, effettuando un'ulteriore ricerca.

Noi vogliamo fare bypassare la parte di autorizzazione, in quanto nel nostro caso è gestita da **mod_auth_gssapi**, pertanto faremo in modo che **mod_authnz_ldap** si logghi sempre con un account LDAP dedicato al webserver.

Spostiamoci quindi nuovamente sul server kdc1.mycompany.lan e creiamo l'utente LDAP per il webserver.

Prima di tutto generiamo una password a piacere utilizzando l'utility slappasswd (nel mio caso la password sarà letteralmente "secret")
```
slappasswd -h {SHA}
```

![alt text](screenshots/crm/slappasswd.png)

Successivamente creiamo l'utente LDAP usando l'hash ottenuto allo step precedente come userPassword:
```
ldapadd -x -D cn=admin,dc=mycompany,dc=lan -W << EOF
dn: uid=HTTP/crm.mycompany.lan@MYCOMPANY.LAN,cn=MYCOMPANY.LAN,cn=krbContainer,dc=mycompany,dc=lan
uid: HTTP/crm.mycompany.lan@MYCOMPANY.LAN
objectClass: account
objectClass: simpleSecurityObject
userPassword: {SHA}5en6G6MezRroT3XKqkdPOmY/BfQ=
description: Account used by crm.mycompany.lan for authorization purposes
EOF
```

![alt text](screenshots/crm/ldapadd_http.png)

Infine aggiungiamo i permessi di lettura verso il subtree del realm
```
ldapmodify -Q -Y EXTERNAL -H ldapi:/// <<EOF
dn: olcDatabase={1}mdb,cn=config
add: olcAccess
olcAccess: {2}to dn.subtree=cn=MYCOMPANY.LAN,cn=krbContainer,dc=mycompany,dc=lan
  by dn.exact="uid=HTTP/crm.mycompany.lan@MYCOMPANY.LAN,cn=MYCOMPANY.LAN,cn=krbContainer,dc=mycompany,dc=lan" read
  by * write
EOF
```

![alt text](screenshots/crm/olcaccess.png)

Ricordo che i numeri fra parentesi graffe determinano l'ordine della regola, essenziale per il corretto funzionamento.

Per verificare la correttezza delle regole possiamo effettuare un ldapsearch sul subtree cn=config
```bash
ldapsearch -Q -Y EXTERNAL -H ldapi:/// -b olcDatabase={1}mdb,cn=config -s sub
```

![alt text](screenshots/kdc1/ldap/olcaccess.png)


# Webserver Config

Ora che tutti gli attori del processo di auth sono pronti, possiamo tornare sul server CRM e creare i file di configurazione.

Ci serviremo di un file di configurazione comune a tutte le location, che storeremo come `/etc/apache2/sites-available/crm_auth_common.conf`:
```
AuthType GSSAPI
GssapiCredStore keytab:/etc/apache2/http.keytab
GssapiAllowedMech krb5
GssapiBasicAuth On
GssapiBasicAuthMech krb5

AuthLDAPBindDN "uid=HTTP/crm.mycompany.lan@MYCOMPANY.LAN, cn=MYCOMPANY.LAN, cn=krbContainer, dc=mycompany, dc=lan"
AuthLDAPBindPassword secret
AuthLdapUrl "ldap://kdc1.mycompany.lan/cn=MYCOMPANY.LAN, cn=krbContainer, dc=mycompany, dc=lan?krbPrincipalName"
```

Spiego le direttive più importanti:
1) AuthType: serve ad attivare mod_auth_gssapi
2) GssapiCredStore: è la location del keytab che abbiamo creato nella [fase precedente](##Autenticazione-Kerberos). Verrà usata
   dal webserver per autenticarsi verso il KDC
3) GssapiAllowedMech: è il meccanismo principale di autenticazione ([www-authenticate:Negotiate](https://www.ietf.org/rfc/rfc4559.txt))
4) GssapiBasicAuth: abilita il meccanismo ([www-authenticate:Basic](https://datatracker.ietf.org/doc/html/rfc7617)) di fallback di autenticazione 
5) GssapiBasicAuthMech: è il meccanismo di fallback
6) AuthLDAPBindDN: consente l'override della fase di autenticazione di **mod_authnz_ldap**, qui specifichiamo che vogliamo effettuare il bind con l'utente dedicato al webserver
7) AuthLDAPBindPassword: la password in chiaro dell'utente LDAP per la fase di bind. Qui "secret" non è una keyword, ma la password che ho impostato nella [fase precedente](##Autorizzazione-LDAP)
8) AuthLdapUrl: specifica il base DN per la ricerca in fase di autorizzazione e l'attributo da cercare (krbPrincipalName). Il valore dell'attributo viene fornito dal modulo **mod_auth_gssapi** una volta completata la fase di autenticazione


Passiamo ora al config principale, storato in `/etc/apache2/sites-available/crm.conf`
```
ServerName          crm.mycompany.lan

<VirtualHost *:80>
    DocumentRoot        /var/www/crm/
    ErrorLog            /var/log/apache2/crm.error.log
    CustomLog           /var/log/apache2/crm.access.log combined

    LoadModule  ldap_module /usr/lib/apache2/modules/mod_ldap.so
    LoadModule  authnz_ldap_module /usr/lib/apache2/modules/mod_authnz_ldap.so

    <Location /anon>
    </Location>

    <Location /common>
        Include /etc/apache2/sites-available/crm_auth_common.conf
        Require valid-user
    </Location>

    <Location /sales>
        Include /etc/apache2/sites-available/crm_auth_common.conf

        <RequireAll>
            Require valid-user
            Require ldap-group cn=sales, ou=sales, cn=MYCOMPANY.LAN, cn=krbContainer, dc=mycompany, dc=lan
        </RequireAll>
    </Location>

    <Location /customercare>
        Include /etc/apache2/sites-available/crm_auth_common.conf

        <RequireAll>
            Require valid-user
            Require ldap-group cn=customercare, ou=customercare, cn=MYCOMPANY.LAN, cn=krbContainer, dc=mycompany, dc=lan
        </RequireAll>
    </Location>
</VirtualHost>
```

Da notare che:
1) La location /anon non richiede nè autenticazione nè autorizzazione
2) la location /common richiede valid-user, ovvero il successo della fase di autenticazione kerberos
3) le altre due location, oltre a richiedere valid-user, richiedono anche che l'utente faccia parte del gruppo LDAP di cui il DN è specificato.
Questa direttiva costituisce la fase di autorizzazione gestita da **mod_authnz_ldap**


Attiviamo il website e restartiamo il server
```bash
a2dissite 000-default
a2ensite crm
systemctl restart apache2
```

![alt text](screenshots/crm/a2ensite_restart.png)

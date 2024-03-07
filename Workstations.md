# Creazione VM

Queste configurazioni sono comuni a tutte le workstation di tutti i dipartimenti.

In questa sezione mostrerò l'esempio della configurazione di ws1.sales.mycompany.lan

## Creazione su QNAP Virtualization Station

![alt text](screenshots/router/vm_creation/01.png)

![alt text](screenshots/router/vm_creation/02_network.png)

## Installazione Ubuntu Server
![alt text](screenshots/generic_vm_installation/00_try_or_install.png)

![alt text](screenshots/generic_vm_installation/01_language_eng.png)

![alt text](screenshots/generic_vm_installation/02_keyboard_it.png)

![alt text](screenshots/generic_vm_installation/03_ubuntu_server.png)

![alt text](screenshots/router/vm_creation/04_network.png)

![alt text](screenshots/generic_vm_installation/05_proxy_address.png)

![alt text](screenshots/generic_vm_installation/06_mirror_address.png)

![alt text](screenshots/router/vm_creation/07_guided_storage_configuration.png)

Considerando che lo spazio sarà occupato principalmente da programmi, potrebbe essere verosimile attrezzarle di 250GB NVME ciascuna.

Alloco 10GB per la swap (circa 0.5 * ram, verosimilmente di 16GB) e 10GB per i file di log.

Le home sono fornite dal servizio di home export, quindi non è necessaria una partizione dedicata.

```
/:              230GB
/var/log:       10GB
/swap:          10GB
```

![alt text](screenshots/router/vm_creation/08_storage_configuration.png)

![alt text](screenshots/router/vm_creation/09_storage_configuration_continue.png)

![alt text](screenshots/generic_vm_installation/10_username_password.png)

![alt text](screenshots/generic_vm_installation/11_skip_ubuntu_pro.png)

![alt text](screenshots/generic_vm_installation/12_install_ssh_server.png)

![alt text](screenshots/generic_vm_installation/13_featured_server_snaps.png)

# Configurazioni

Tutte le configurazioni che seguono (ad eccezione della sezione [SSH](##SSH)) verranno eseguite automaticamente dall'amministratore 
tramite script, e pertanto le includerò solo per spiegarne i dettagli.

Le configurazioni che vedremo ora sono prese da una workstation del dipartimento vendite.
Bisogna quindi tenere conto che tutte le occorrenze di "sales" varieranno in base al dipartimento della workstation.


## SSH

Per consentire le normali operazioni di amministrazione è necessario copiare la chiave pubblica ssh dell'amministratore 
generata nella sezione [Kerberos Server](https://github.com/nicolamarizza/LasProject/wiki/Kerberos-Server) e aggiungerla al file `/root/.ssh/authorized_keys`.

## Kerberos

### Configurazione Realm

Installiamo krb5-user
```bash
apt update
apt install krb5-user
```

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

### Configurazione PAM

Vogliamo che l'utente si autentichi automaticamente verso il server Kerberos al momento del login. Per questo
installiamo il pacchetto `libpam-krb5`
```
apt install libpam-krb5
```

I tre gruppi PAM fondamentali a questo scopo si trovano sotto `/etc/pam.d` e sono:
1) **common-auth**: essenziale per effettuare la login presso il KDC
2) **common-password**: essenziale per sincronizzare le operazioni di modifica della password verso il KDC
3) **common-account**: alcune accortezze vanno anche verso questo gruppo, per il corretto funzionamento di **common-auth**

Al momento dell'installazione di libpam-krb5 verranno automaticamente modificati i gruppi sopra elencati, abbiamo però bisogno di apportare alcune modifiche.
Vogliamo infatti che l'utente utilizzi unicamente il suo nome per loggarsi, mentre l'informazione del dipartimento dovrebbe essere aggiunta automaticamente
prima di essere inviata al KDC.

Modifichiamo `/etc/pam.d/common-auth`
```
auth    [success=2 default=ignore]      pam_krb5.so minimum_uid=1000 force_alt_auth alt_auth_map=%s/sales
auth    [success=1 default=ignore]      pam_unix.so nullok try_first_pass
auth    requisite                       pam_deny.so
auth    required                        pam_permit.so
auth    optional                        pam_cap.so
```

Il flusso del meccanismo di auth funziona così:
Per prima cosa viene tentata l'autenticazione verso il KDC, a patto che l'uid dell'utente sia almeno 1000 (altrimenti si passa all'autenticazione default)
Prima di inviare l'username e la password al kdc, all'username viene concatenata la stringa "/sales". Questo impedisce all'impiegato alla workstation di 
impersonare un impiegato di un altro dipartimento. L'opzione **force_alt_auth** fa sì che in caso di fallimento non venga usato l'username inserito senza la concatenazione (comportamento di fallback di default).

Modifichiamo `/etc/pam.d/common-password`
```
password        [success=2 default=ignore]      pam_krb5.so minimum_uid=1000 force_alt_auth alt_auth_map=%s/sales
password        [success=1 default=ignore]      pam_unix.so obscure use_authtok try_first_pass yescrypt
password        requisite                       pam_deny.so
password        required                        pam_permit.so
```

Modifichiamo `/etc/pam.d/common-account`
```
account [success=1 new_authtok_reqd=done default=ignore]        pam_unix.so
account requisite                       pam_deny.so
account required                        pam_permit.so
account required                        pam_krb5.so minimum_uid=1000 force_alt_auth alt_auth_map=%s/sales
```

## Home export

Per montare l'export delle home ci serviremo del pacchetto autofs
```bash
apt install autofs
```

Modifichiamo il file `/etc/auto.master` e aggiungiamo la riga
```
/home /etc/auto.home
```

Creiamo `/etc/auto.home`:
```
*       -fstype=nfs4,rw homes.mycompany.lan:/homes/sales/&
```

"&" è un placeholder che verrà rimpiazzato a runtime dal nome della home richiesta.

Infine applichiamo le modifiche
```bash
systemctl restart autofs
```

![alt text](screenshots/client/autofs/configure_restart.png)

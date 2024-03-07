# Overview

Le principali operazioni di amministrazione verranno eseguite dal server KDC

# Tool di amministrazione

Sotto `/root/utilities` troviamo una directory per ogni possibile azione:
1) [`wsinit`](https://github.com/nicolamarizza/LasProject/tree/main/kdc1.mycompany.lan/root/utilities/wsinit): contiene tutti i file e gli script necessari per inizializzare una workstation
2) [`addprinc`](https://github.com/nicolamarizza/LasProject/tree/main/kdc1.mycompany.lan/root/utilities/addprinc): contiene tutti gli script necessari per creare un utente
3) [`delprinc`](https://github.com/nicolamarizza/LasProject/tree/main/kdc1.mycompany.lan/root/utilities/delprinc): contiene tutti gli script necessari per eliminare un utente

Nelle prossime sezioni vediamo le entry point per ciascuna di queste directory, ed i loro script ausiliari.

## [wsinit.sh](https://github.com/nicolamarizza/LasProject/tree/main/kdc1.mycompany.lan/root/utilities/wsinit/wsinit.sh)

Questo script viene eseguito per inizializzare una workstation.
Quando viene installata una nuova workstation, l'unica configurazione in loco necessaria è l'installazione
di ssh e la copiatura della chiave pubblica dell'amministratore in `/root/.ssh/authorized_keys`. Tutto il resto viene gestito qui.

Lo script chiede in input il dipartimento e il numero della workstation.
A partire da queste informazioni costruisce il nome DNS e si occupa di:
1) installare autofs, krb5-user, libpam-krb5 e chrony
2) copiare i [file di configurazione](https://github.com/nicolamarizza/LasProject/tree/main/kdc1.mycompany.lan/root/utilities/wsinit/etc) del Kerberos client, PAM, autofs e chrony, modificandoli in base al dipartimento della workstation

## [addprinc.sh](https://github.com/nicolamarizza/LasProject/blob/main/kdc1.mycompany.lan/root/utilities/addprinc/addprinc.sh)

Questo script si occupa della creazione dell'account di un impiegato.

Nello specifico si occupa di:
1) Creare il kerberos principal
2) Aggiungerlo all'organizational unit e al gruppo LDAP relativo al suo dipartimento
3) Creare l'utente e il suo gruppo (dipartimento) localmente, l'unico scopo di questo step è quello di generare UID e GID unici all'interno dell'intera LAN
4) Creare tramite ssh la sua home all'interno di homes.mycompany.lan
5) Creare l'utente all'interno di una delle workstation, utilizzando UID e GID generati al passo **3**

Lo script [`addprinc_ws.sh`](https://github.com/nicolamarizza/LasProject/blob/main/kdc1.mycompany.lan/root/utilities/addprinc/addprinc_ws.sh) si occupa di creare l'utente (ed eventualmente il gruppo) presso la workstation.

Lo script [`addprinc_home.sh`](https://github.com/nicolamarizza/LasProject/blob/main/kdc1.mycompany.lan/root/utilities/addprinc/addprinc_home.sh) si occupa di creare la home directory in homes.mycompany.lan, settare
i permessi corretti e la quota.

### Quota

Durante il [partizionamento](https://github.com/nicolamarizza/LasProject/wiki/Home-Export#Partizionamento) abbiamo stabilito una hard-quota di 25GB per utente.
Per impostare la quota giusta sui blocchi dobbiamo sapere la dimensione del blocco.
Spostiamoci su homes.mycompany.lan

Cerchiamo il nome della partizione
```bash
fdisk -l
```

E vediamo la dimensione del blocco
```bash
dumpe2fs $PARTITION_NAME | grep "Block size"
```

Nel mio caso tutte le partizioni hanno blocchi da 4096 byte

![alt text](screenshots/homes/quota/blocksize.png)

Questo significa che ogni utente deve avere una hard quota di 6553600 blocchi.
Impostiamo una soft quota al 90% della hard quota, ovvero 5898240 blocchi.

## [delprinc.sh](https://github.com/nicolamarizza/LasProject/blob/main/kdc1.mycompany.lan/root/utilities/delprinc/delprinc.sh)

Questo script si occupa di eliminare l'account di un impiegato

Nello specifico si occupa di:
1) Eliminare il kerberos principal
2) Rimuoverlo dal gruppo LDAP relativo al suo dipartimento
3) Eliminare l'utente unix localmente
4) Eliminare l'utente dalla sua workstation
5) Eliminare tramite ssh la sua home all'interno di homes.mycompany.lan


# Creazione symlinks

Questa è la struttura finale di `/root/utilities`

![alt text](screenshots/admin/utilities_tree.png)

come menzionato all'inizio, all'interno di ciascuna di queste directory vi è un'unico script che agisce da entry point. Per comodità
conviene creare un symlink in `/usr/bin`. Possiamo servirci di questo semplice script:
```bash
for dir in $(ls -1 /root/utilities); do
    script=/root/utilities/$dir/$dir.sh

    chmod +x $script
    ln -fsT $script /usr/bin/$dir

    echo "created symlink /usr/bin/$dir for $script"
done
```

![util_symlink](screenshots/kdc1/admin/util_symlink.png)

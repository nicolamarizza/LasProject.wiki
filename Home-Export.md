# Creazione VM

## Creazione su QNAP Virtualization Station

![alt text](screenshots/homes/vm_creation/01.png)

![alt text](screenshots/homes/vm_creation/02_network.png)

## Installazione Ubuntu Server
![alt text](screenshots/generic_vm_installation/00_try_or_install.png)

![alt text](screenshots/generic_vm_installation/01_language_eng.png)

![alt text](screenshots/generic_vm_installation/02_keyboard_it.png)

![alt text](screenshots/generic_vm_installation/03_ubuntu_server.png)

![alt text](screenshots/homes/vm_creation/04_network.png)

![alt text](screenshots/generic_vm_installation/05_proxy_address.png)

![alt text](screenshots/generic_vm_installation/06_mirror_address.png)

![alt text](screenshots/homes/vm_creation/07_guided_storage_configuration.png)

## Partizionamento

Supponiamo di voler accomodare almeno 10 home per dipartimento, ciascuna da 25GB massimo.
Questo porta lo spazio minimo richiesto per le home ad un totale di 500GB.

Dato che questo server fornirà unicamente un servizio di home export, non ci sarà bisogno di allocare
più di 10GB per la root partition.

Disponendo di molto spazio, possiamo allocare una partizione generosa per lo swapping, che calcolata con il metodo classico ammonta a 24GB.

Riserviamo altri 20GB per il logging.

Questo porta lo schema di partizionamento a:
```
/:                          10GB
/homes/sales:               250GB
/homes/customercare:        250GB
/var/log:                   20GB
/swap:                      24GB
```

Abbiamo ancora 446GB disponibili.
Possiamo allocare il rimanente ai due dipartimenti già esistenti:
```
/:                          10GB
/homes/sales:               450GB
/homes/customercare:        450GB
/var/log:                   20GB
/swap:                      24GB
```

Oppure, considerando che in futuro potremmo voler creare un nuovo dipartimento con le stesse necessità di storage,
ridimensioniamo i dipartimenti a 10 home ciascuno e lasciamo lo spazio rimanente libero.
```
/:                          10GB
/homes/sales:               300GB
/homes/customercare:        300GB
/var/log:                   20GB
/swap:                      24GB
```

![alt text](screenshots/homes/vm_creation/08_storage_configuration.png)

![alt text](screenshots/homes/vm_creation/09_storage_configuration_continue.png)

![alt text](screenshots/generic_vm_installation/10_username_password.png)

![alt text](screenshots/generic_vm_installation/11_skip_ubuntu_pro.png)

![alt text](screenshots/generic_vm_installation/12_install_ssh_server.png)

![alt text](screenshots/generic_vm_installation/13_featured_server_snaps.png)


# Configurazione NFS

Installiamo nfs-server
```bash
apt update
apt install nfs-server
```

aggiungiamo la seguente riga a `/etc/exports`:
```
/homes  *(rw,sync,crossmnt,no_root_squash,no_subtree_check)
```

applichiamo le modifiche:
```bash
systemctl restart nfs-server
```

![alt text](screenshots/homes/create_export.png)

# Configurazione Quota

```bash
apt install quota
```

verifichiamo di essere in possesso dei moduli kernel necessari
```bash
find /lib/modules/ -type f -name '*quota_v*.ko*'
```

![alt text](screenshots/homes/quota/modules.png)

Modifichiamo `/etc/fstab` in modo da abilitare il sistema di quota

![alt text](screenshots/homes/quota/fstab.png)

Rimontiamo i filesystem
```bash
mount -o remount /homes/sales
mount -o remount /homes/customercare
```

Creiamo i file di quota
```bash
quotacheck -cugm /homes/sales
quotacheck -cugm /homes/customercare
```

Aggiungiamo i moduli della quota al kernel usando la versione ottenuta al secondo step
```bash
modprobe quota_v1 -S 5.15.0-97-generic
modprobe quota_v2 -S 5.15.0-97-generic
```

![alt text](screenshots/homes/quota/modprobe.png)

Infine abilitiamo la quota
```bash
quotaon -v /homes/sales
quotaon -v /homes/customercare
```

Le quote per i dipendenti verranno settate tramite [script](https://github.com/nicolamarizza/LasProject/blob/main/kdc1.mycompany.lan/root/utilities/addprinc/addprinc_home.sh) dall'amministratore del kdc

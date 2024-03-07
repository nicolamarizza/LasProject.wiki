# Configurazione VM

## Creazione su QNAP Virtualization Station
Il router, come tutte le VM che andrò a creare in seguito, verranno create a partire dall'immagine ubuntu-22.04.3-live-server-amd64.iso

![alt text](screenshots/router/vm_creation/01.png)

Nelle schermate successive aggiungeremo i virtual adapter da collegare ai relativi virtual switch

![alt text](screenshots/router/vm_creation/02_network.png)

![alt text](screenshots/router/vm_creation/03_network.png)

## Installazione Ubuntu Server
![alt text](screenshots/generic_vm_installation/00_try_or_install.png)

![alt text](screenshots/generic_vm_installation/01_language_eng.png)

![alt text](screenshots/generic_vm_installation/02_keyboard_it.png)

![alt text](screenshots/generic_vm_installation/03_ubuntu_server.png)

![alt text](screenshots/router/vm_creation/04_network.png)

![alt text](screenshots/generic_vm_installation/05_proxy_address.png)

![alt text](screenshots/generic_vm_installation/06_mirror_address.png)

![alt text](screenshots/router/vm_creation/07_guided_storage_configuration.png)

## Partizionamento

Siccome questa VM svolgerà unicamente la funzione di router non saranno necessari partizionamenti particolari, 
se non un minimo di accortezza per i file di log:
```
/:          10GB
/var/log:   10GB
```

![alt text](screenshots/router/vm_creation/08_storage_configuration.png)

![alt text](screenshots/router/vm_creation/09_storage_configuration_continue.png)

![alt text](screenshots/generic_vm_installation/10_username_password.png)

![alt text](screenshots/generic_vm_installation/11_skip_ubuntu_pro.png)

![alt text](screenshots/generic_vm_installation/12_install_ssh_server.png)

![alt text](screenshots/generic_vm_installation/13_featured_server_snaps.png)


# Network

I servizi di rete che dovremo fornire saranno
1) DHCP
2) DNS
3) NTP

Installiamo i pacchetti necessari
```
apt update
apt install net-tools isc-dhcp-server bind9 chrony
```

## Configurazione delle NIC

Modifichiamo [`/etc/netplan/00-installer-config.yaml`](https://github.com/nicolamarizza/LasProject/blob/main/router/etc/netplan/00-installer-config.yaml) assegnando i nomi delle interfacce ai relativi indirizzi mac e le subnet alle relative NIC secondo lo [schema](schema.png)

Applichiamo le modifiche
```
netplan apply
```

## Configurazione DHCP

Modifichiamo [`/etc/dhcp/dhcpd.conf`](https://github.com/nicolamarizza/LasProject/blob/main/router/etc/dhcp/dhcpd.conf) in modo da offrire a tutte e tre le subnet i [servizi](#Network) sopra elencati
specificando gli indirizzi statici per crm, kerberos server, home export server, e infine un esempio di una workstation del dipartimento vendite che ci tornerà utile dopo per effettuare dei test.

Applichiamo le modifiche
```
systemctl restart isc-dhcp-server
```

## Configurazione firewall

Creiamo i seguenti file sotto `/root/iptables`

1) [`clear.sh`](https://github.com/nicolamarizza/LasProject/blob/main/router/root/iptables/clear.sh): utility per resettare tutte le regole
2) [`variables.sh`](https://github.com/nicolamarizza/LasProject/blob/main/router/root/iptables/variables.sh): usato per mettere a disposizione degli altri script variabili e funzioni
3) [`main.sh`](https://github.com/nicolamarizza/LasProject/blob/main/router/root/iptables/main.sh): lo script principale. È l'unico script che va eseguito in quanto è lui a fare un source di tutti gli altri script.
4) [`testing.sh`](https://github.com/nicolamarizza/LasProject/blob/main/router/root/iptables/testing.sh): ho deciso di includere questo file che mi è stato utile in fase di sviluppo, consente tramite nat di accedere con ssh alle macchine delle varie subnet virtuali. Qualora si intenda usarlo bisogna ricordarsi uncommentarlo da main.sh e di aggiungere le static routes per quelle subnet sulla macchina host:
```bash
ip route add 192.168.11.0/24 via $LAS_ROUTER_BRIDGED_IP
ip route add 192.168.22.0/24 via $LAS_ROUTER_BRIDGED_IP
ip route add 192.168.33.0/24 via $LAS_ROUTER_BRIDGED_IP
```


## Configurazione DNS

Anche se non strettamente necessario forniremo le informazioni delle zone tramite view. 
Le view consentono di mostrare le informazioni delle zone in base alla natura del DNS client. Questo in pratica mi consente
di esportare il nome "router.mycompany.lan" come:
1) 192.168.1.1 ai client della subnet 192.168.1.0/24
2) 192.168.2.1 ai client della subnet 192.168.2.0/24
3) 192.168.3.1 ai client della subnet 192.168.3.0/24

Per ciascuna di queste view creeremo il relativo file di zona (nb: non sono zone diverse, è sempre la stessa zona):
1) servers.mycompany.lan per la subnet 192.168.1.0/24
2) sales.mycompany.lan per la subnet 192.168.2.0/24
3) customercare.mycompany.lan per la subnet 192.168.3.0/24

Per evitare una eccessiva duplicazione di configurazioni ci serviremo di un ulteriore file di zona che chiameremo "common".
Questo file conterrà tutte le informazioni che sono condivise fra tutte le view, e verrà importato da ciascuna di esse.

Per prima cosa creiamo la directory `/etc/bind/zones`.

Al suo interno creiamo la view [`common`](https://github.com/nicolamarizza/LasProject/blob/main/router/etc/bind/zones/common)
Qui troviamo i nomi kdc1, crm e homes, ovvero i servizi comuni all'intera LAN.

Creiamo la view [`servers.mycompany.lan`](https://github.com/nicolamarizza/LasProject/blob/main/router/etc/bind/zones/servers.mycompany.lan)

Creiamo la view [`sales.mycompany.lan`](https://github.com/nicolamarizza/LasProject/blob/main/router/etc/bind/zones/sales.mycompany.lan)

Creiamo la view [`customercare.mycompany.lan`](https://github.com/nicolamarizza/LasProject/blob/main/router/etc/bind/zones/customercare.mycompany.lan)

Da notare che `servers.mycompany.lan` include le voci:
```
ws1.sales		IN		A		192.168.2.5
ws1.customercare	IN		A		192.168.3.5
```
Questo perchè ho deciso di rendere gli indirizzi delle workstation visibili solamente per questioni di amministrazione,
e quindi saranno disponibili solo nella subnet 192.168.1.0/24


Ora modifichiamo il file [`/etc/bind/named.conf.options`](https://github.com/nicolamarizza/LasProject/blob/main/router/etc/bind/named.conf.options). Alcune informazioni sono presenti di default, quelle che invece sono state
modificate sono
1) allow-recursion: in quanto DNS locale vogliamo che gli host interni ci possano delegare query ricorsive
2) allow-query-cache: vogliamo che gli host interni possano accedere alla cache
3) allow-query: stiamo fornendo il servizio di DNS agli host interni
4) listen-on: vogliamo accettare richieste solamente provenienti dall'interno

Ora modifichiamo il file [`/etc/bind/named.conf.local`](https://github.com/nicolamarizza/LasProject/blob/main/router/etc/bind/named.conf.local). In questo file definiamo con che criterio mostrare determinate
view ai client.

Quando si decide di utilizzare le view, non si possono avere zone al di fuori di esse. Dobbiamo quindi modificare il file 
[`/etc/bind/named.conf.default-zones`](https://github.com/nicolamarizza/LasProject/blob/main/router/etc/bind/named.conf.default-zones) e racchiudere il tutto in una view.

Ora possiamo testare le configurazioni e le zone.
Per testare le configurazioni è sufficiente testare named.conf, in quanto è il file principale nel quale vengono incluse
tutte le altre configurazioni.
```
named-checkconf /etc/bind/named.conf
```

Infine testiamo le zone
```
named-checkzone mycompany.lan /etc/bind/zones/servers.mycompany.lan
named-checkzone mycompany.lan /etc/bind/zones/sales.mycompany.lan
named-checkzone mycompany.lan /etc/bind/zones/customercare.mycompany.lan
```

Se tutto è a posto possiamo riavviare bind9
```
systemctl restart bind9
```

![alt text](screenshots/router/dns/checkconf_checkzone.png)

## Configurazione NTP

Di default le distribuzioni Ubuntu vengono shippate con timedatectl e timesyncd

Mentre per gli NTP client questi pacchetti sono sufficienti, noi installeremo chrony, che è una versione analoga
a timesyncd ma più avanzata e recente.

Useremo chrony anche lato server

In [`/etc/chrony/chrony.conf`](https://github.com/nicolamarizza/LasProject/blob/main/router/etc/chrony/chrony.conf) aggiungiamo in fondo al file le seguenti righe per consentire ai client di contattarci
```
allow 192.168.1.0/24
allow 192.168.2.0/24
allow 192.168.3.0/24
```

Successivamente, sempre in `/etc/chrony/chrony.conf` scegliamo i server pool geograficamente più vicini a cui appoggiarci. Per individuarli possiamo servirci di [questo sito](https://support.ntp.org/bin/view/Servers/NTPPoolServers). Nel nostro caso sono
```
pool 0.it.pool.ntp.org
pool 1.it.pool.ntp.org
pool 2.it.pool.ntp.org
pool 3.it.pool.ntp.org
```

Una volta sostituiti ai pool di default possiamo riavviare chrony
```
systemctl restart chrony
```

### Configurazione client NTP

Tutti gli host della rete (tranne il router) dovranno seguire questa configurazione.
Le workstation verranno automaticamente configurate dalle [utility dell'amministratore](https://github.com/nicolamarizza/LasProject/wiki/Amministrazione).

Installare il pacchetto chrony:
```bash
apt update
apt install chrony
```

Modifichiamo `/etc/chrony/chrony.conf` in modo che il client usi ntp.mycompany.lan
come il suo unico server. Quindi eliminiamo le direttive `pool` di default e le sostituiamo con: 
```
server ntp.mycompany.lan iburst
```

Infine applichiamo le modifiche:
```
systemctl restart chrony
```
Opzionalmente possiamo verificare lo status di sincronizzazione eseguendo `chronyc sources`.
L'output dovrebbe restituire qualcosa di simile (mostro l'output di 4 client diversi):

![alt text](screenshots/router/ntp/chronyc-sources.png)

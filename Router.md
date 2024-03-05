# Creazione VM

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
Come menzionato nella sezione [Ambiente di sviluppo](https://github.com/nicolamarizza/LasProject/wiki/Ambiente-di-Sviluppo), Qnap non mi consente
di partizionare il disco virtuale della VM, comunque proporrò una possibile strategia.
Siccome questa VM svolgerà unicamente la funzione di router non saranno necessari partizionamenti particolari, se non un minimo di accortezza per i
file di log:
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

Modifichiamo `/etc/netplan/00-installer-config.yaml` assegnando i nomi delle interfacce ai relativi indirizzi mac e le subnet alle relative NIC secondo lo [schema](schema.png)
```
network:
  version: 2
  ethernets:

    ens0:
      match:
          macaddress: 00:0c:29:fb:7c:85
      set-name: ens0
      dhcp4: true

    ens1:
      match:
          macaddress: 00:0c:29:fb:7c:7b
      set-name: ens1
      addresses: [192.168.1.1/24]
      nameservers:
        addresses: [127.0.0.1]

    ens2:
      match:
          macaddress: 00:0c:29:fb:7c:99
      set-name: ens2
      addresses: [192.168.2.1/24]
      nameservers:
        addresses: [127.0.0.1]

    ens3:
      match:
          macaddress: 00:0c:29:fb:7c:8f
      set-name: ens3
      addresses: [192.168.3.1/24]
      nameservers:
        addresses: [127.0.0.1]
```

Applichiamo le modifiche
```
netplan apply
```

## Configurazione DHCP

Modifichiamo `/etc/dhcp/dhcpd.conf` in modo da offrire a tutte e tre le subnet i [servizi](##Network) sopra elencati
specificando gli indirizzi statici per crm, kerberos server, home export server, e infine un esempio di una workstation del dipartimento vendite che ci tornerà utile dopo per effettuare dei test.
```
default-lease-time 600;
max-lease-time 7200;
ddns-update-style none;

subnet 192.168.1.0 netmask 255.255.255.0 {
        option domain-name-servers 192.168.1.1;
        option netbios-name-servers 192.168.1.1;
        option ntp-servers 192.168.1.1;
        option routers 192.168.1.1;
        option subnet-mask 255.255.255.0;
        range 192.168.1.10 192.168.1.253;


        host crm {
                hardware ethernet 00:0c:29:de:9f:5c;
                fixed-address 192.168.1.5;
        }

        host kdc1 {
                hardware ethernet 00:0c:29:80:06:da;
                fixed-address 192.168.1.2;
        }

        host homes {
                hardware ethernet 52:54:00:d5:31:6a;
                fixed-address 192.168.1.6;
        }

}

subnet 192.168.2.0 netmask 255.255.255.0 {
        option domain-name-servers 192.168.2.1;
        option netbios-name-servers 192.168.2.1;
        option ntp-servers 192.168.2.1;
        option routers 192.168.2.1;
        option subnet-mask 255.255.255.0;
        range 192.168.2.20 192.168.2.253;

        host sales_ws1 {
                hardware ethernet 52:54:00:44:68:38;
                fixed-address 192.168.2.5;
        }
        
}

subnet 192.168.3.0 netmask 255.255.255.0 {
        option domain-name-servers 192.168.3.1;
        option netbios-name-servers 192.168.3.1;
        option ntp-servers 192.168.3.1;
        option routers 192.168.3.1;
        option subnet-mask 255.255.255.0;
        range 192.168.3.20 192.168.3.253;

        host customercare_ws1 {
                hardware ethernet 52:54:00:78:07:5b;
                fixed-address 192.168.3.5;
        }
}
```

Applichiamo le modifiche
```
systemctl restart isc-dhcp-server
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

Al suo interno creiamo la view `common`:
```
$ORIGIN mycompany.lan.

$TTL		604800
@		IN		SOA		mycompany.lan. admin.lan. (
							2024022810
							604800
							86400
							2419200
							604800
						)

; A records
kdc1				IN		A		192.168.1.2
crm					IN		A		192.168.1.5
homes				IN		A		192.168.1.6
```

Non ci sorprenderà vedere le voci kdc1, crm e homes, in quanto sono proprio i servizi comuni all'intera LAN.

Creiamo la view `servers.mycompany.lan`:
```
$INCLUDE /etc/bind/zones/common

; name servers - NS records
@		IN		NS		router

; aliases
dns				IN		CNAME		router
ntp				IN		CNAME		router

; A records
router                  IN		A		192.168.1.1
ws1.sales		IN		A		192.168.2.5
ws1.customercare	IN		A		192.168.3.5
```

Creiamo la view `sales.mycompany.lan`:
```
$INCLUDE /etc/bind/zones/common

; name servers - NS records
@		IN		NS		router

; aliases
dns				IN		CNAME		router
ntp				IN		CNAME		router

; A records
router				IN		A		192.168.2.1
```

Creiamo la view `customercare.mycompany.lan`:
```
$INCLUDE /etc/bind/zones/common

; name servers - NS records
@		IN		NS		router

; aliases
dns				IN		CNAME		router
ntp				IN		CNAME		router

; A records
router				IN		A		192.168.3.1
```

Da notare che `servers.mycompany.lan` include le voci:
```
ws1.sales		IN		A		192.168.2.5
ws1.customercare	IN		A		192.168.3.5
```
Questo perchè ho deciso di rendere gli indirizzi delle workstation visibili solamente per questioni di amministrazione,
e quindi saranno disponibili solo nella subnet 192.168.1.0/24


Ora modifichiamo il file `/etc/bind/named.conf.options`. Alcune informazioni sono presenti di default, quelle che invece sono state
modificate sono
1) allow-recursion: in quanto DNS locale vogliamo che gli host interni ci possano delegare query ricorsive
2) allow-query-cache: vogliamo che gli host interni possano accedere alla cache
3) allow-query: stiamo fornendo il servizio di DNS agli host interni
3) listen-on: vogliamo accettare richieste solamente provenienti dall'interno

```
options {
	directory "/var/cache/bind";
	dnssec-validation no;
	listen-on-v6 { any; };

	recursion yes;
	allow-recursion {127.0.0.1; 192.168.1.0/24; 192.168.2.0/24; 192.168.3.0/24;};
	allow-query-cache {127.0.0.1; 192.168.1.0/24; 192.168.2.0/24; 192.168.3.0/24;};
	allow-query {127.0.0.1; 192.168.1.0/24; 192.168.2.0/24; 192.168.3.0/24;};
	listen-on {127.0.0.1; 192.168.1.0/24; 192.168.2.0/24; 192.168.3.0/24;};
	
	forward first;
	forwarders {8.8.8.8; 8.8.4.4;};
};
```

Ora modifichiamo il file `/etc/bind/named.conf.local`. In questo file definiamo con che criterio mostrare determinate
view ai client
```
//
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
//include "/etc/bind/zones.rfc1918";

view "servers-view" {
	match-clients { 192.168.1.0/24; localhost; };

	zone "mycompany.lan" {
		type master;
		file "/etc/bind/zones/servers.mycompany.lan";
	};
};

view "sales-view" {
	match-clients { 192.168.2.0/24; };

	zone "mycompany.lan" {
		type master;
		file "/etc/bind/zones/sales.mycompany.lan";
	};
};

view "customercare-view" {
	match-clients { 192.168.3.0/24; };

	zone "mycompany.lan" {
		type master;
		file "/etc/bind/zones/customercare.mycompany.lan";
	};
};
```

Quando si decide di utilizzare le view, non si possono avere zone fuori dalle view. Dobbiamo quindi modificare il file 
`/etc/bind/named.conf.default-zones` e racchiudere il tutto in una view:
```
view "def" {
        // prime the server with knowledge of the root servers
        zone "." {
                type hint;
                file "/usr/share/dns/root.hints";
        };

        // be authoritative for the localhost forward and reverse zones, and for
        // broadcast zones as per RFC 1912

        zone "localhost" {
                type master;
                file "/etc/bind/db.local";
        };

        zone "127.in-addr.arpa" {
                type master;
                file "/etc/bind/db.127";
        };

        zone "0.in-addr.arpa" {
                type master;
                file "/etc/bind/db.0";
        };

        zone "255.in-addr.arpa" {
                type master;
                file "/etc/bind/db.255";
        };
};
```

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

In `/etc/chrony/chrony.conf` aggiungiamo in fondo al file le seguenti righe per consentire ai client di contattarci
```
allow 192.168.1.0/24
allow 192.168.2.0/24
allow 192.168.3.0/24
```

Successivamente, sempre in `/etc/chrony/chrony.conf` scegliamo i server pool geograficamente più vicini a cui appoggiarci. Per individuarli possiamo servirci di [questo sito](https://support.ntp.org/bin/view/Servers/NTPPoolServers). Nel mio caso sono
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

Installare il pacchetto chrony:
```bash
apt update
apt install chrony
```

Modifichiamo `/etc/chront/chrony.conf` in modo che il client usi ntp.mycompany.lan
come il suo unico server. Quindi eliminiamo le direttive `pool` di default e le sostituiamo con: 
```
server ntp.mycompany.lan
```

Infine applichiamo le modifiche:
```
systemctl restart chrony
```
Opzionalmente possiamo verificare lo status di sincronizzazione eseguendo `chronyc sources`.
L'output dovrebbe restituire qualcosa di simile (mostro l'output di 4 client diversi):

![alt text](screenshots/router/ntp/chronyc-sources.png)

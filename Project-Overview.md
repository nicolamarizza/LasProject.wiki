![alt text](schema.png)

## Obbiettivi del progetto e overview

In questo progetto andremo a configurare la rete privata di una piccola azienda.
La nostra azienda (mycompany) è composta da due dipartimenti: il dipartimento vendite e il dipartimento customercare.
I servizi principali che dovremo implementare per questa azienda sono 3:
1) Autenticazione centralizzata con Kerberos
2) Autorizzazione department-based ad un ipotetico webserver CRM (Customer Relationship Management) condiviso
3) Export delle home centralizzato

Naturalmente dovranno anche essere implementati servizi ausiliari quali DNS, NTP, DHCP, firewall con iptables

La topologia di rete aziendale è a stella, al centro della quale vi è il router centrale che agisce da gateway verso la WAN.
Ci sono tre sottoreti principali
1) 192.168.1.0/24: comprende tutti quei server che forniscono servizi globalmente all'interno dell'intera LAN
2) 192.168.2.0/24: sottorete del dipartimento vendite
3) 192.168.3.0/24: sottorete del dipartimento customercare


I servizi elencati all'inizio verranno forniti da:
1) 192.168.1.2: il server Kerberos che comprende AS e KDC
2) 192.168.1.5: il webserver CRM
3) 192.168.1.6: il server NFS per l'export delle home


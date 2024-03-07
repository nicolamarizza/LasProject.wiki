Tutte le macchine virtuali di questo progetto verranno create (per motivi pratici) su un home-nas Qnap.

Per la realizzazione della rete virtuale ho creato dei virtual switch, quelli coinvolti nel progetto sono
1) bridged_vmnet: mette in comunicazione l'interfaccia WAN del router centrale della rete virtuale con la rete della macchina host
2) las_vmnet1: mette in comunicazione l'interfaccia 192.168.1.1 del router con tutti i server della subnet 192.168.1.0/24
3) las_vmnet2: mette in comunicazione l'interfaccia 192.168.1.2 del router con tutti gli host del dipartimento sales
4) las_vmnet2: mette in comunicazione l'interfaccia 192.168.1.2 del router con tutti gli host del dipartimento customercare

![alt text](screenshots/qnap/network.png)

Qnap mi consente di virtualizzare la ram solo fino ad un certo punto. Durante la creazione delle macchine virtuali quindi non farò particolare attenzione
ad allocare un quantitativo di ram sensato, ne terrò però conto durante la fase di partizionamento per la swap.

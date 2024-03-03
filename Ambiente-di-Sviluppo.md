Tutte le macchine virtuali di questo progetto verranno create (per motivi pratici) su un home-nas Qnap.
Il downside è che Qnap non consente di creare partizionamenti per i dischi virtuali. Tutti i partizionamenti
che documenterò saranno quindi prettamente delle proposte.


Per la realizzazione della rete virtuale ho creato degli virtual switch, quelli coinvolti nel progetto sono
1) bridged_vmnet: è collegato all'interfaccia WAN del router centrale della rete virtuale
2) las_vmnet1: mette in comunicazione l'interfaccia 192.168.1.1 del router con tutti i server della subnet 192.168.1.0/24
3) las_vmnet2: mette in comunicazione l'interfaccia 192.168.1.2 del router con tutti gli host del dipartimento sales
4) las_vmnet2: mette in comunicazione l'interfaccia 192.168.1.2 del router con tutti gli host del dipartimento customercare

![alt text](screenshots/qnap/network.png)

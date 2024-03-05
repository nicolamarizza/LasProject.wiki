# --negotiate

Per ogni client effettuo
1) una richiesta ad /anon senza autentcazione
2) una richiesta a /common, /sales /customercare con --negotiate

Come desiderato, bob non ha autorizzazione ad entrare in /sales e alice non ha autorizzazione ad entrare in /customercare

![alt text](screenshots/demo/crm/requests.png)

## Wireshark

Vediamo due esempi di richiesta con autorizzazione, una con successo e una con fallimento.
Prima di ogni richiesta elimino manualmente il service ticket in modo tale da vedere la negoziazione.

Vediamo la richiesta di alice verso /sales

![alt text](screenshots/demo/crm/wireshark_alice_sales.png)

E verso /customercare

![alt text](screenshots/demo/crm/wireshark_alice_customercare.png)

# --basic

Fornisco manualmente nome utente e password del kerberos principal, che verranno poi usati dal webserver
per effettuare l'autenticazione al posto mio.

![alt text](screenshots/demo/crm/alice_basic.png)

## Wireshark

TODO: find out what's going on with this packets
Notiamo che
1) Dal pacchetto 12 al 45 il webserver si autentica al posto nostro con le credenziali fornitegli
2) Con i pacchetti 75 e 77 ottiene un TGS
![alt text](screenshots/demo/crm/wireshark_alice_basic.png)

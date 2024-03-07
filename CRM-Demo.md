# --negotiate

Per ogni client effettuo
1) una richiesta ad /anon senza autentcazione
2) una richiesta a /common, /sales e /customercare con --negotiate

Come desiderato, bob non non è autorizzato ad accedere a /sales e alice non non è autorizzata ad accedere a /customercare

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
per effettuare l'autenticazione e chiedere un service ticket al posto del client.

![alt text](screenshots/demo/crm/alice_basic.png)

## Wireshark

![alt text](screenshots/demo/crm/wireshark_alice_basic.png)

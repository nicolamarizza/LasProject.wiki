# Creazione di utenti

In senso orario partendo da in alto a sinistra abbiamo
1) l'admin loggato nel kdc da cui eseguiremo i comandi
2) il contenuto dello share /homes
3) gli utenti in ws1.sales.mycompany.lan
4) gli utenti in ws1.customercare.mycompany.lan

Cominciamo con zero utenti registrati e zero home export

![alt text](screenshots/demo/addprinc/0.png)

In questo momento il database ldap contiene solo i principals dei servizi e del KDC, nessun dipartimento

![alt text](screenshots/demo/addprinc/ldap_start.png)

Cominciamo aggiungendo l'utente mike del dipartimento vendite

![alt text](screenshots/demo/addprinc/mike_sales.png)

Vediamo che è stata creata automaticamente l'organizational unit e il gruppo LDAP relativi al dipartimento sales

![alt text](screenshots/demo/addprinc/ldap_mike_sales.png)

Creiamo un nuovo utente, sempre di nome mike ma del dipartimento customercare

![alt text](screenshots/demo/addprinc/mike_customercare.png)

Creiamo un nuovo utente, jake del dipartimento vendite

![alt text](screenshots/demo/addprinc/jake_sales.png)

Vediamo che i due impiegati del dipartimento vendite sono stati aggiunti correttamente all'organizational unit e al gruppo LDAP

![alt text](screenshots/demo/addprinc/ldap_final.png)


# Eliminazione utenti

Eliminiamo mike di customercare

![alt text](screenshots/demo/delprinc/mike_customercare.png)

Era l'ultimo impiegato del dipartimento customercare, l'intera organizational unit è stata eliminata

![alt text](screenshots/demo/delprinc/ldap_mike_customercare.png)

Eliminiamo mike di sales

![alt text](screenshots/demo/delprinc/mike_sales.png)

Esistono ancora altri impiegati del dipartimento vendite, quindi viene semplicemente rimosso dall'organizational unit e dal gruppo ldap

![alt text](screenshots/demo/delprinc/ldap_mike_sales.png)




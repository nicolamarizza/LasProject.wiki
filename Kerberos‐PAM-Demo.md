# Creazione account impiegati

Creiamo due impiegati: alice di sales e bob di customercare:

![alt text](screenshots/demo/kerberos-pam/princ_creation.png)

# Login sales

Effettuiamo il login di alice

![alt text](screenshots/demo/kerberos-pam/alice_login.png)

## Wireshark

Dimostro che il login ha coinvolto il KDC

![alt text](screenshots/demo/kerberos-pam/wireshark_alice_login.png)

# Login customercare

Effettuiamo il login di bob

![alt text](screenshots/demo/kerberos-pam/bob_login.png)

## Wireshark

Dimostro che il login ha coinvolto il KDC

![alt text](screenshots/demo/kerberos-pam/wireshark_bob_login.png)

# Cambio password

![alt text](screenshots/demo/kerberos-pam/password_change.png)

## Wireshark

![alt text](screenshots/demo/kerberos-pam/wireshark_password_change.png)


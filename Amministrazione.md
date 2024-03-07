# Overview

Le principali operazioni di amministrazione verranno eseguite dal server KDC

# Tool di amministrazione

Sotto `/root/utilities` troviamo una directory per ogni possibile azione:
1) [`wsinit`]()https://github.com/nicolamarizza/LasProject/tree/main/kdc1.mycompany.lan/root/utilities/wsinit: contiene tutti i file e gli script necessari per inizializzare una workstation
2) [`addprinc`](https://github.com/nicolamarizza/LasProject/tree/main/kdc1.mycompany.lan/root/utilities/addprinc): contiene tutti gli script necessari per creare un utente
3) [`delprinc`](https://github.com/nicolamarizza/LasProject/tree/main/kdc1.mycompany.lan/root/utilities/delprinc): contiene tutti gli script necessari per eliminare un utente

## [wsinit.sh](https://github.com/nicolamarizza/LasProject/tree/main/kdc1.mycompany.lan/root/utilities/wsinit/wsinit.sh)

Questo script viene eseguito alla creazione di una workstation.
Quando viene installata una nuova workstation, l'unica configurazione in loco necessaria è l'installazione
di ssh e la copiatura della chiave pubblica dell'amministratore in `/root/.ssh/authorized_keys`. Tutto il resto viene gestito da questo script.

Lo script chiede in input il dipartimento e il numero della workstation.
A partire da queste informazioni costruisce il nome DNS e si occupa di:
1) eseguire `/root/utilities/wsinit/init_remote.sh` sulla workstation
2) copiare i file di configurazione del Kerberos client e di PAM, modificandoli in base al dipartimento della workstation

```bash
#!/bin/bash

cd /root/utilities/wsinit

read -p "department: " DEP
read -p "workstation number: " WS_NO

WS_IP=ws$WS_NO.$DEP.mycompany.lan

DEP=$(echo $WS_IP | cut -d. -f2)

ssh root@$WS_IP "bash -s" -- $DEP < ./init_remote.sh

TEMP_DIR=$(mktemp -d)
cp -r ./etc $TEMP_DIR/

sed -i "s/WS_DEP/$DEP/g" $TEMP_DIR/etc/pam.d/*

scp -r $TEMP_DIR/etc root@$WS_IP:/

rm -r $TEMP_DIR
```

lo script `init_remote.sh` si occupa di
1) installare i pacchetti necessari
2) configurare autofs per l'export della home

```bash
#!/bin/bash

DEP=$1

apt update
apt install nfs-common autofs krb5-user libpam-krb5

echo -e "/home\t/etc/auto.home" >> /etc/auto.master
echo -e "*\t-fstype=nfs4,rw\thomes.mycompany.lan:/homes/$DEP/&" > /etc/auto.home

systemctl restart autofs
```

## addprinc.sh

Questo script si occupa della creazione dell'account di un impiegato.

Nello specifico si occupa di:
1) Creare il kerberos principal
2) Aggiungerlo al gruppo LDAP relativo al suo dipartimento
3) Creare l'utente e il suo gruppo (dipartimento) localmente, in questo modo verranno generati UID e GID unici all'interno dell'intera LAN. Non è fatto per essere utilizzato in alcun modo.
4) Creare tramite ssh la sua home all'interno di homes.mycompany.lan
5) Creare l'utente all'interno di una delle workstation, utilizzando UID e GID generati al passo **3**

```bash
#!/bin/bash

cd /root/utilities/addprinc

read -sp "LDAP admin password: " LDAP_ADMIN_PWD
echo ""
read -p "principal name: " PRINC_NAME
read -p "principal department: " PRINC_DEP
read -sp "principal password: " PRINC_PWD
echo ""
read -p "workstation number: " WS_NO
echo ""

OU_DN="ou=$PRINC_DEP,cn=MYCOMPANY.LAN,cn=KrbContainer,dc=mycompany,dc=lan"
PRINC_FULL_NAME="$PRINC_NAME/$PRINC_DEP@MYCOMPANY.LAN"
ADMIN_DN="cn=admin,dc=mycompany,dc=lan"
PRINC_DN="krbPrincipalName=$PRINC_FULL_NAME,$OU_DN"


# check if department ou exists
ou_search=$(ldapsearch -H ldapi:/// -x -D $ADMIN_DN -w $LDAP_ADMIN_PWD -b $OU_DN | grep 'numEntries')


# create department ou if it doesn't exist
if [ -z "$group_search" ]; then
    echo "creating organizational unit for department $PRINC_DEP"

ldapadd -x -H ldapi:/// -D "cn=admin,dc=mycompany,dc=lan" -w $LDAP_ADMIN_PWD <<EOF
dn: $OU_DN
objectClass: organizationalUnit
ou: $PRINC_DEP
EOF

fi


# create principal in the correct department container
if ! kadmin.local -q "addprinc -pw \"$PRINC_PWD\" -x \"containerdn=$OU_DN\" \"$PRINC_FULL_NAME\""; then
    echo "there was a problem while creating the kerberos principal"
    exit 1
fi


# check if LDAP group exists for that department
group_search=$(ldapsearch -H ldapi:/// -x -D $ADMIN_DN -w $LDAP_ADMIN_PWD -b $OU_DN "(objectClass=groupOfNames)" objectClass | grep 'numEntries')


# create LDAP group for department if it doesn't exist yet
# else just add the principal dn to that group
if [ -z "$group_search" ]; then
    echo "first LDAP group member, creating group"

ldapadd -x -H ldapi:/// -D $ADMIN_DN -w $LDAP_ADMIN_PWD <<EOF
dn: cn=$PRINC_DEP,$OU_DN
objectClass: groupOfNames
cn: $PRINC_DEP
member: $PRINC_DN
EOF
else

ldapmodify -x -H ldapi:/// -D $ADMIN_DN -w $LDAP_ADMIN_PWD <<EOF
dn: cn=$PRINC_DEP,$OU_DN
changetype: modify
add: member
member: $PRINC_DN
EOF
    
    echo "added user to LDAP group"
fi


# create department unix group if it doesn't exist yet
if [ -z "$(getent group $PRINC_DEP | cut -d: -f3)" ]; then
    addgroup $PRINC_DEP
    echo "created unix $PRINC_DEP group"
fi


# create the local unix user
USER_GID=$(getent group $PRINC_DEP | cut -d: -f3)
USER_FULL_NAME="${PRINC_NAME}_$PRINC_DEP"
useradd --no-create-home --gid $USER_GID "$USER_FULL_NAME"
USER_UID=$(getent passwd "$USER_FULL_NAME" | cut -d: -f3)
echo "created local user $USER_FULL_NAME with uid=$USER_UID, gid=$USER_GID"


# create the home share over at homes.mycompany.lan
if ! ssh -i /root/.ssh/id_ed25519 homes.mycompany.lan 'bash -s' -- "$PRINC_NAME" "$PRINC_DEP" $USER_UID $USER_GID < ./addprinc_home.sh; then
    echo "a problem occurred while creating the user home share"
    exit 2
fi


# create the user at the workstation
WS_IP="ws$WS_NO.$PRINC_DEP.mycompany.lan"
if [ -n $WS_IP ]; then

    if ! ssh -i /root/.ssh/id_ed25519 $WS_IP 'bash -s' -- "$PRINC_NAME" "$PRINC_DEP" $USER_UID $USER_GID "$PRINC_PWD" < ./addprinc_ws.sh; then
        echo "a problem occurred while creating the user in the remote host"
        exit 3
    fi

    echo "created user $PRINC_NAME on workstation $WS_IP"
fi
```


lo script `addprinc_home.sh` si occupa di creare la home directory in homes.mycompany.lan e settare
i permessi corretti
```bash
#!/bin/bash

PRINC_NAME=$1
PRINC_DEP=$2
USER_UID=$3
USER_GID=$4

HOME_SHARE="/homes/$PRINC_DEP/$PRINC_NAME"

mkdir -p "$HOME_SHARE"
chmod 700 "$HOME_SHARE"
chown $USER_UID:$USER_GID "$HOME_SHARE"

echo "created home share $HOME_SHARE"
```


Infine lo script `addprinc_ws.sh` si occupa di creare l'utente (ed eventualmente il gruppo) presso la workstation
```bash
#!/bin/bash

PRINC_NAME=$1
PRINC_DEP=$2
USER_UID=$3
USER_GID=$4
PRINC_PWD=$5

if [ -z $(getent group $USER_GID) ]; then
    addgroup --gid $USER_GID "$PRINC_DEP"
    echo "created $PRINC_DEP group on remote host"
fi

useradd --shell /bin/bash --password "$PRINC_PWD" --uid $USER_UID --gid $USER_GID "$PRINC_NAME"
```


## delprinc.sh

Questo script si occupa di eliminare l'account di un impiegato

Nello specifico si occupa di:
1) Eliminare il kerberos principal
2) Rimuoverlo dal gruppo LDAP relativo al suo dipartimento
3) Eliminare l'utente unix localmente
4) Eliminare l'utente dalla sua workstation
5) Eliminare tramite ssh la sua home all'interno di homes.mycompany.lan


```bash
#!/bin/bash

read -sp "LDAP admin password: " LDAP_ADMIN_PWD
echo ""
read -p "principal name: " PRINC_NAME
read -p "principal department: " PRINC_DEP
read -p "workstation number: " WS_NO
echo ""

OU_DN="ou=$PRINC_DEP,cn=MYCOMPANY.LAN,cn=KrbContainer,dc=mycompany,dc=lan"
PRINC_FULL_NAME="$PRINC_NAME/$PRINC_DEP@MYCOMPANY.LAN"
ADMIN_DN="cn=admin,dc=mycompany,dc=lan"
LDAP_GROUP_DN="cn=$PRINC_DEP,$OU_DN"
PRINC_DN="krbPrincipalName=$PRINC_FULL_NAME,$OU_DN"


# delete principal
kadmin.local delprinc $PRINC_FULL_NAME
echo "deleted principal $PRINC_FULL_NAME"


# if LDAP group only contains this principal, delete organizational unit
if [ $(ldapsearch -H ldapi:/// -x -D $ADMIN_DN -w $LDAP_ADMIN_PWD -b $LDAP_GROUP_DN member | grep -E '^member:' | wc -l) -eq 1 ]; then
    ldapdelete -r -x -H ldapi:/// -D $ADMIN_DN -w $LDAP_ADMIN_PWD "$OU_DN"
    echo "$PRINC_FULL_NAME was the last member of LDAP group $PRINC_DEP, organizational unit removed"
else 
# remove principal from department group
ldapmodify -x -H ldapi:/// -D $ADMIN_DN -w $LDAP_ADMIN_PWD <<EOF
dn: $LDAP_GROUP_DN
delete: member
member: $PRINC_DN
EOF
echo "removed principal $PRINC_FULL_NAME from LDAP group"
fi

# delete local user
deluser ${PRINC_NAME}_$PRINC_DEP > /dev/null 2>&1
echo "deleted local user ${PRINC_NAME}_$PRINC_DEP"

# delete user from workstation
ssh root@ws$WS_NO.$PRINC_DEP.mycompany.lan "deluser --force $PRINC_NAME > /dev/null 2>&1"
if [ $? -eq 0 ]; then
    echo "deleted user $PRINC_NAME from workstation"
else
    echo "an exception occurred while deleting user $PRINC_NAME from workstation"
fi

# delete home share
ssh root@homes.mycompany.lan "rm -r /homes/$PRINC_DEP/$PRINC_NAME"
echo "deleted home share /homes/$PRINC_DEP/$PRINC_NAME"
```

# Creazione symlinks

Questa è la struttura finale di `/root/utilities`

![alt text](screenshots/admin/utilities_tree.png)

all'interno di ciascuna di queste directory vi è un'unico script che agisce da "entry point". Per comodità
conviene creare un symlink in `/usr/bin`. Possiamo servirci di questo semplice script:
```bash
for dir in $(ls -1 /root/utilities); do
    script=/root/utilities/$dir/$dir.sh

    chmod +x $script
    ln -fsT $script /usr/bin/$dir

    echo "created symlink /usr/bin/$dir for $script"
done
```

![util_symlink](screenshots/kdc1/admin/util_symlink.png)

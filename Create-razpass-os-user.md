# Create p user on razpass host as root

First login as root and create the user that will own the p program and database:

```
useradd -m p 
```

And also enable the login with setting a password for the new user:

```
root@razpass:~# passwd p
Geben Sie ein neues Passwort ein: 
Geben Sie das neue Passwort erneut ein: 
passwd: Passwort erfolgreich geändert
```
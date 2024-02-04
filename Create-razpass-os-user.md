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

# Installation of p program in the home directory of the p user

Create p folder

```
mkdir p
cd p
```
Download p executable for raspberry pi (arm64)
```
wget https://github.com/binbash23/p/raw/master/dist/raspberry/p
```
And make the program executable
```
chmod +x p
```

Append some commands to the file .bashrc in the home folder of the p user

```
cat >> ~/.bashrc << EOF
# run p on login:
cd p
echo "Please wait..."
./p
EOF
```

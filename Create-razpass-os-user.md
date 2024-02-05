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

# Prepare ssh connections
Create some folders/files as the p user on razpass host
```
cd ~
mkdir .ssh
chmod 700 .ssh/
```

# Make p start automatically when logging in

Append these commands to the file .bash_profile in the home folder of the p user

```
cat >> ~/.bash_profile << EOF
# when bash starts as a login shell: run p on login and exit the bash when p exists:
cd p
echo "Please wait..."
./p
exit
EOF
```
# First login to the razpass host with the p user
Very good. Now we can login for the first time from another host with ssh and we will see that tha p password program will start immediatly after loggin in. We have to set the p master database password because this is the first time we start p and the password database we be created now.
```
melvin@deeplap:~$ ssh p@razpass
p@razpass's password: 
Linux razpass 6.1.0-rpi8-rpi-v8 #1 SMP PREEMPT Debian 1:6.1.73-1+rpt1 (2024-01-25) aarch64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Sun Feb  4 14:32:22 2024 from 2001:9e8:d701:9e00:244:3874:a102:8eec
Please wait...

[p] by Jens Heine <binbash@gmx.net> version: 2024.02.03

Database filename         : /home/p/p/p.db

> Information: Database file does not exist and will be created now.
> Create a new password to encrypt the database file. Do not forget this password!
> If you do not want to encrypt the database, leave the password empty.

Enter database password   : 
```

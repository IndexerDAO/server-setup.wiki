# Host device
## Install Ubuntu (From rescue)
`installimage` 

`Ubuntu`

`Ubuntu-2004-focal-64-minimal`

```
SWRAIDLEVEL 0
...

HOSTNAME <Our Name>
...

PART swap swap 128G 
PART /boot ext3 1024M
PART / ext4 all
```

`F10` -> `yes` -> `yes`

`reboot`

`hostname -I`
* copy IP address for use in Launchpad configuration

## Set up basic dependencies

```
apt update && apt upgrade
apt install build-essential
apt install git
apt install unzip
```

## User management

```
adduser paka
usermod -aG sudo paka
su paka
cd ~
mkdir .ssh
touch .ssh/authorized_keys
chmod 700 .ssh
chmod 600 .ssh/authorized_keys
cd .ssh
nano authorized_keys
```
* add public key(s) to `authorized_keys`, one key per line

`sudo nano /etc/ssh/sshd_config`
* set `PasswordAuthentication no` if not already set as such

# Client device
## Taskfile
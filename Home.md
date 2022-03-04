<!-- For images : !["Infa ICT-239"](img/schemainfra.PNG "Infra Schema")   -->
# Documentation ICT-239
For images : !["Infa ICT-239"](img/schemainfra.PNG "Infra Schema")

## Configuration
### VMWare
#### Version : 16.1.0
### Debian
#### Version : 11.2.0 Bllueye

### Virtual machine configuration
#### RAM : 2GB
#### CPU : 2 Cores
#### Storage : 20GB 


## Install a Debian VM
### Create a new virtual machine in VMWare Workstation Pro
### Install the virtual machine following the instructions on moodle [Here]("https://moodle.cpnv.ch/moodle/mod/page/view.php?id=3547")
#### *You can use a custom installation*
Use these command to install the virtual machine. 


## Change the virtual machine language
To Change the language we need to use the following command:
```
export LANG=en_US.UTF-8

export LANGUAGE=en_US.UTF-8

export PATH=$PATH:/usr/sbin

dpkg-reconfigure locales
```
Select EN US UTF-8 
If your language does not appear, choose C.UTF-8 instead
Reboot you Debian machine and your language will be automatically used.


## Install SSH 
To get the SSH we need to install a package with the following command with root user:
```
apt-get install openssh-server
```
The machine Debian will be running the installation by itself. We need to accept installation we it's demand.
After this the openssh server will be installed and running.


## Install sudo for Debian
(Link Here)[https://www.osradar.com/how-to-enable-sudo-on-debian-10/]
To install sudo we need to be with root privileges
To get them we need to run sudo and use the password

After we install the sudo package with this command: 
```
apt-get install sudo
```
We need to edit a file containing the configuration for the sudo role with this command:
```
nano /etc/sudoers
```
To make a user able to use sudo we need to add his username down of the configuration file: 
```
your-user ALL=(ALL:ALL) ALL
```
!["Infa ICT-239"](img/Installsudo.png "Infra Schema")


## Create a new user account named `apacheadmin`
To crate a new user account, we need to use the following command:

```
/sbin/adduser username
```
In our case we will create a new user named `apacheadmin` so the command will be:

```
/sbin/adduser apacheadmin
```
For the password, we will use the password : `Pa$$w0rd`

We need to add apacheadmin to the admin group with the following command:

```
/sbin/usermod -aG sudo apacheadmin
```

Add apacheadmin to the sudo group by adding the following line to the visudo file:

```
sudo visudo
```
Add this line to the visudo file:
```
apacheadmin ALL=(ALL) NOPASSWD:ALL
```

## Add a SSH key to avoid connexion

We need to generate a ssh key with the following software:  

Puttygen generate key and move the mouse on the window  

Save private key somewhere secured  

Create a directory with the user apacheadmin named `.shh` in /home/apacheadmin  

change right of `.shh` with the following command:
```
chmod 700 .ssh
```

In the `.shh` directory create a file named `authorized_keys` and past in it the public you've just generated

change right of `authorized_keys` with the following command:
```
chmod 600 .ssh
```

Save the file and go on putty connection/SSH/Auth and private key click on browse, select your key you've saved 

Try to login with putty with apacheadmin

## Remove the password for SSH login

Use this command to remove the password:
```
nano /etc/ssh/sshd_config
```
In the file edit to change these values :
```
PasswordAuthentication --> no
ChallengeResponseAuthentication --> no
UsePAM --> no
```
After save the file


## Install apache2
To download the service we need to use the following command:
```
apt-get install apache2
```
Now we can go on a web browser and put in the url the server's ip

### Edit apache's configurations files
Go to the directory where the apache configuration files are located:
```
cd /etc/apache2
```
### install lynx (debian web browser)
Use the following command to install lynx:
```
apt-get install lynx
```
to load the webpage on the debian server, use this command:
```
lynx [server's ip address]
```
### Check logs of the web server
Use this command to check the logs:
```
tail -f /var/log/apache2/access.log
```

### Control apache server
Use this command to control the server: 
*Stop*
```
/etc/init.d/apache2 stop
```
#### Or
```
apache2ctl stop
```

*Start*
```
/etc/init.d/apache2 start
```
#### Or
```
apache2ctl start
```

## Web server's files location
Use this command to access the web server's files:
```
cd /var/www/html
```
To transfer files to the web server use this NOT WORKING DIRECT
```

```
yes yes | scp -r -i "C:\Users\benoit.pierrehumbert\VM\ICT-239\Keys\private key apacheadmin 239.ppk" C:\Users\benoit.pierrehumbert\Documents\PARATGE\login-form-v10\Login_v10 apacheadmin@192.168.112.130:/home/apacheadmin/
```
after move the content of the directory to /var/www/html with the following command:
```
sudo mv Login_v10/* /var/www/html
```
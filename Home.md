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
Add down of the configuration file: 
```
your-user ALL=(ALL:ALL) ALL
```
!["Infa ICT-239"](img/Installsudo.png "Infra Schema")

## Create a new user account named `admin`
To crate a new user account, we need to use the following command:

```
/sbin/adduser username
```
In our case we will create a new user named `admin` so the command will be:

```
/sbin/adduser admin
```





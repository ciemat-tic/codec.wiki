##§lurm virtual machines

####Configuration

This is my experience on following https://computing.llnl.gov/linux/slurm/quickstart_admin.html

Note that there are two users. In the master machine everythign is executed as root. In the computing elements, slurm daemons and stuff is executed as "slurm". This is different that in the configuration manuals, and explains the manual creation of several folders.



* Start with a clean machine. in this case, image called "CentOS-minimal"

* Network configuration:
    * we want that the machine obtains its name via DNS. To do so, 
    * remove any /etc/hostname
    * remove name (if any) from /etc/sysconfig/network
    * add the following /etc/hosts. The idea is that to obtain its name, the machine first look at the previous file (that don't provide any information) and then employ its /etc/hosts to determine its own name based on its IP. 
```bash
127.0.0.1   localhost.localdomain
::1         localhost localhost.localdomain

192.168.122.2 slurm-master
192.168.122.11 slurm-master

192.168.122.121 slurm-compute1
(...)
192.168.122.129 slurm-compute9
```
* Configure IPtables. 
    * On Master: TODO
    * On Computing: TODO
    * While not set, just iptables -F to allow everything

* Configure NTP server so all the machines have the same time
```bash
yum install ntp
/etc/init.d/ntpd restart

#make it start on boot by adding same line on 
vi /etc/rc.local
```

* Configure NFS server, so they share "/home"
```
#SERVER
#install packages
yum install nfs-utils nfs-utils-lib

#start services
chkconfig nfs on 
service rpcbind start
service nfs start

#export home directory
vi /etc/exports
/home 192.168.122.*(rw,sync,no_root_squash,no_subtree_check)

#start exporting
 exportfs -a

#CLIENTS
#install
yum install nfs-utils nfs-utils-lib

#create folders
mkdir /home

#and mount!
mount slurm-master:/home /home

#add it to /etc/fstab, so it starts at init time
slurm-master:/home  /home   nfs      auto,noatime,nolock,bg,nfsvers=3,intr,tcp,actimeo=1800 0 0


```

* make sure that users and groups have consistent PIDs. In my case, 
```bash

#/etc/group
munge:x:499:
slurm:x:500:

#/etc/passwd
slurm:x:500:500::/home/slurm:/bin/bash

```

* Install:
```bash 
#Install epel, gcc and some basic stuff
yum install epel gcc wget perl

#mysql 
sudo yum install mysql mysql-dev

```

* Install [MUNGE](https://code.google.com/p/munge/), employed for security. I followed guide here https://code.google.com/p/munge/wiki/InstallationGuide
```bash
#install
yum install munge munge-devel

#create random key
dd if=/dev/urandom bs=1 count=1024 >/etc/munge/munge.key
chown munge /etc/munge/munge.key

#and required folder (¿?)
mkdir /var/run/munge/
chown munge /var/run/munge/

#permission fix
chmod 400 /etc/munge/munge.key
chmod 711 /var/lib/munge/
chmod 755 /var/run/munge/

#make it start on system boot


```
 
* Install slurm
```bash
# Download SLURM from http://www.schedmd.com/#repos . I used
wget http://www.schedmd.com/download/latest/slurm-14.03.8.tar.bz2

#untar
tar --bzip -x -f slurm*tar.bz2
#CD
cd xxxxx

#build
./configure
make
make install

#Create slurm user
useradd -p slurm -m slurm

```

* Create folder for Slurm sequrity copies
```bash
mkdir /var/spool/slurmState
chown slurm slurmState/
```

*folder for some slurm info
```bash
 mkdir /var/run/slurm
 chown slurm /var/run/slurm/
```


* Configure: 
    * Execute doc/html/configurator.html. My options are:
```bash
master: slurm-master
computing nodes: slurm-compute[1-9]
partition: debug
CPUs y tal: 1
Memory: 1 # this is a minnimum, so no problem
slurm user: slurm
SlurmdUser: slurm (who will run slurm daemon and thus execute stuff on the clusters)
StateSaveLocation=/var/spool/slurmState

SlurmctldPidFile=/var/run/slurm/slurmctld.pid 
SlurmdPidFile=/var/run/slurm/slurmd.pid




and the rest, by default
```
    * copy resulting file to "/usr/local/etc/slurm.conf"


* Start it!
    * Master: ``` slurmctl```
    * worker nodes: ```slurmd```
    * (add -Dvvv for debug)



####Testing
There is an automatic regression testing suite. It is located in the downloaded folder with the source code and so, "/testsuite/expect".

* it requires a packages. 
```bash
yum install expect 
```
* Configuration file: say where are the slurm executables.
```bash
 whereis scontrol # now you know  where they are
vi globals.local
   set slurm_dir     "/usr/local"  #where this is the location obtained with the whereis command
```

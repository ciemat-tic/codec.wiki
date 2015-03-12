##Installation with CentOS/ KVM

As root:

Install EPEL

```
wget https://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
yum install epel-release-7-5.noarch.rpm
yum update
```

Install Open Nebula repo
```
 cat << EOT > /etc/yum.repos.d/opennebula.repo
[opennebula]
name=opennebula
baseurl=http://downloads.opennebula.org/repo/4.12/CentOS/7/x86_64
enabled=1
gpgcheck=0
EOT
```

Install Open Nebula and the related libs

```
yum install opennebula-server opennebula-sunstone opennebula-ruby novnc
/usr/share/one/install_gems
```


## Configuration

As oneadmin, change password
```
mkdir ~/.one
echo "oneadmin:password" > ~/.one/one_auth
chmod 600 ~/.one/one_auth

#copy it in the remote sites for a passworless ssh
 scp -r /var/lib/one/.ssh root@vmpool016:/var/lib/one/
```

Configure frontend for shared storage
```
mkdir /auto_nfs
mkdir /auto_nfs/VMdisks/
chmod -R /auto_nfs

vi /etc/fstab
scr4.ciemat.es:/disco_nfs32/VMsOpenNebula01 /auto_nfs/VMdisks	  nfs	  defaults	  0 0


cd /var/lib/one/
rm -r datastores
ln -s /auto_nfs/VMdisks/ datastores
```


Create a couple of config files
```
pwd
/var/lib/one/.one
[root@one01 .one]# more one_auth 
oneadmin:password
[root@one01 .one]# more sunstone_auth 
oneadmin:oneadmin

```

Set IP for sunstone server
```
vi /etc/one/sunstone-server.conf
:host: 192.101.161.227 #well, your server's IP
```



* (EYE!) (OJO) If you configure SSH_PUBLIC_KEY with Sunstone graphic interface, be aware of the copy/paste: DO NOT INTRODUCE line breaks when copy/pasting from shell. If not, passwordless ssh will fail

* Configure ssh server in host machine (in my case, localhost), so passwordless connections can be stablished between "oneadmin" and "root" at localhost.
```bash

#start ssh server
sudo service sshd start # start ssh

# (optional). Make ssh server to start on boot
 sudo systemctl enable sshd

#(as oneadmin) configuración passwordless ssh
cat << EOT > ~/.ssh/config
Host *
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
EOT    
chmod 600 ~/.ssh/config
```

* Move datastore to user space (if desired). In my case, it was on a 50 GB drive and I wanted it to be at my home (250 GB)
    * Move it .
```bash
mkdir /home/one_files/datastores #or any other
chown oneadmin:oneadmin /home/one_files -R #permissions
mv /var/lib/one/datastores/* /home/one_files/datastores #move content
rmdir /var/lib/one/datastores
ln -s /home/one_files/datastores /var/lib/one/datastores #and create symlink
```
    * Change info in open nebula config file
```bash
vi /etc/one/oned.conf

#look for this variable, uncomment and set value
DATASTORE_LOCATION  = /home/one_files/datastores
DATASTORE_BASE_PATH = /home/one_files/datastores
```


* start VM with
```bash
 onetemplate instantiate "CentOS-6.5" --name "My Scratch VM"  
```

## Usage

Mostly everything can be done through Sunstone interface. This are some notes on particular stuff

####Creating persistent / non persistent images

When you create an image, there is a "persistent" option (just right to "clone").

Note that when you declare an image to be persistente, you can only instantiate it once. The basic idea is then to have a set of "persistent" images with the correct configuration and clone them to try stuff


####Random notes

* If the following error appears when starting the VM, the problem is with the "Template" config. Add "qcow2" (or whatever type the image is) to "storage - driver"

```bash
Carácter de escape es ^] 
Error:error interno: No se puede encontrar dispositivo de caracteres (null)
``` 
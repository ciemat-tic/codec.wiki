##Installation on Xen

http://docs.opennebula.org/4.8/design_and_installation/quick_starts/qs_centos_xen.html

* descarga de paquetes desde http://opennebula.org/index.php/software/software
* eliminacion del paquete de kvm opennebula-node-kvm-4.8.0-1.x86_64.rpm
* desinstalar mySQLserver para evitar conflicto de paquetes
* instalación con 
```bash
yum localinstall *rpm
/usr/share/one/install_gems


```
* start with:
```bash
service opennebula start
service opennebula-sunstone start
```



##Installation with CentOS/ KVM

This is an extract of the [official guide]  (http://docs.opennebula.org/4.8/design_and_installation/quick_starts/qs_centos_xen.html). You probably want to check it.


* Create repo
```bash
$ more /etc/yum.repos.d/opennebula.repo 
[opennebula]
name=opennebula
baseurl=http://downloads.opennebula.org/repo/4.8/CentOS/7/x86_64/
enabled=1
gpgcheck=0
```

* Install 
```bash 
#packages
yum install opennebula-server opennebula-sunstone

#required gems (ruby stuff)
sudo /usr/share/one/install_gems
```

*config sunstone port. Edit /etc/one/sunstone-server.conf and change **:host: 127.0.0.1** to **:host: 0.0.0.0**

* start with:
```bash
service opennebula start
service opennebula-sunstone start
```

## Configuration

* change passwords. Sunstone password is stored in /var/lib/one/.one/one_auth . 
    * Log in with that 
    * Change password in sunstone
    * put the same one in the file
    * (there probably is a better way to do this. This one works though) 


```bash

onehost create localhost -i xen -v xen -n dummy #Some xen-specific confign
onehost create localhost -i kvm -v kvm -n dummy #and KVM

onevnet create mynetwork.one # crea red para opennebula (fichero presente en /opennebula/ de este repo )

oneimage create --name "CentOS-6.5_x86_64" \
    --path "http://appliances.c12g.com/CentOS-6.5/centos6.5.qcow2.gz" \
    --driver qcow2 \
    --datastore default #crea una imagen

onetemplate create --name "CentOS-6.5" --cpu 1 --vcpu 1 --memory 512 \
    --arch x86_64 --disk "CentOS-6.5_x86_64" --nic "private" --vnc \
    --ssh  #crea una template para esa imagen, con su memoria, CPUs y tal

EDITOR=vi onetemplate update CentOS-6.5   #edita la template, diciendo que el editor sea vi
    add  BOOTLOADER = "pygrub", to the "CPU" section

EDITOR=vi oneuser update oneadmin
   add SSH_PUBLIC_KEY="(content of cat ~/.ssh/id_dsa.pub)"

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
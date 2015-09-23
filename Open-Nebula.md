IMPORTANT NOTE: 

This installation is oriented to install OpenNebula on a local workstation and run the virtual machines on the same one. 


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

#passwordless ssh to this same machine. 
 ssh-keygen -t rsa
 ssh root@localhost
 ssh root@localhost mkdir -p .ssh
 cat .ssh/id_rsa.pub | ssh root@localhost 'cat >> .ssh/authorized_keys'
 ssh root@localhost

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

This should not be neccesary, but it was a problem in my installation. DON'T DO IT, just kept here as reference. 
```
(as oneadmin)

oneuser list 

(see ID of user "serveradmin", likely to be 1)
oneuser passwd 1 myPassword --sha1
echo serveradmin:myPassword >  /var/lib/one/.one/sunstone_auth

oneuser passwd 0 oneadmin
```


###Network configuration
Basic idea is:
- host connects to the internet
- Bridge connects to host
- Virtual machines connect to bridge
- host translates information from virtual machines to the internet.

To create bridge and host internet connection
```
[root@localhost network-scripts]# pwd
/etc/sysconfig/network-scripts
```

this is the connection with outside world
```
[root@localhost network-scripts]# more ifcfg-eno1
TYPE=Ethernet
BOOTPROTO=dhcp
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
NAME=eno1
UUID=11c2543d-939a-4435-a5f4-98f10ea5de90
ONBOOT=yes
HWADDR=FC:4D:D4:4B:27:62
PEERDNS=yes
PEERROUTES=yes
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
```

this is the bridge. 
- the IP is internal, so you can set the one you want.
- Gateway is the IP of eno1, as it will provide conection to the outside world
- DNS is any DNS server (this one is google one)
```
[root@localhost network-scripts]# more ifcfg-br0
DEVICE=br0
TYPE=Bridge
IPADDR=192.168.1.1
NETMASK=255.255.255.0
GATEWAY=172.17.0.183  (here comes the IP of our local machine) 
DNS=8.8.8.8
ONBOOT=yes
BOOTPROTO=static
NM_CONTROLLED=no
DELAY=0
```

Configure iptables to route info from bridge to the outside world with NAT (extracted from http://www.bctes.com/nat-linux-iptables.html) . Note that eno1 is the internet connection and br0 the bridge
```
#flush old rules
iptables -F
iptables -t nat -F
iptables -t mangle -F

#enable NAT 
iptables -t nat -A POSTROUTING -o eno1 -j MASQUERADE
iptables -A FORWARD -i br0 -j ACCEPT
```
To can tell the system to execute these commands on startup (they are not persistent):

- Make rc.local executable
```
# chmod +x /etc/rc.d/rc.local
```
 
- And write in it the commands:
```
# vi /etc/rc.d/rc.local
```
```
iptables -F
iptables -t nat -F
iptables -t mangle -F
iptables -t nat -A POSTROUTING -o eno1 -j MASQUERADE
iptables -A FORWARD -i br0 -j ACCEPT
```

Enable IP forwarding. this commands come from this guide. http://www.ducea.com/2006/08/01/how-to-enable-ip-forwarding-in-linux/
```
 #enable it on the fly
sysctl -w net.ipv4.ip_forward=1 

#permanent enabling
/etc/sysctl.conf:
net.ipv4.ip_forward = 1

#reload new info
service network restart
```


OpenNebula virtual network
- bridge : br0
- IP start: 192.168.1.10 (same range than br0)
- Number of IPs: whatever you want. 10 for example
- GATEWAY="192.168.1.1"
- NETWORK_ADDRESS="192.168.1.0"
- NETWORK_MASK="255.255.255.0"
- DNS: 8.8.8.8

Two virtual networks must be configured in Open Nebula Infrastructure to correctly set the slurm-master and slurm-compute nodes respective IPs. Example of setting: one network "slurm-master" for the slurm-master virtual network, which comprises only one IP (i.e: IP start: 192.168.1.10). And another network "slurm-compute" linked to all the computing nodes, with IP start at the following IP (i.e. 192.168.1.11) and IPs spanning, at least, the number of slurm-compute nodes. 

Start OpenNebula and the Sunstone graphical interface
```
#as root
service opennebula restart
service opennebula-sunstone restart
```


When Open Nebula is running, resulting network should look like

```
[oneadmin@tecno6 ~]$ onevnet show 4
VIRTUAL NETWORK 4 INFORMATION                                                   
ID             : 4                   
NAME           : private             
USER           : oneadmin            
GROUP          : oneadmin            
CLUSTER        : -                   
BRIDGE         : br0                 
VLAN           : No                  
USED LEASES    : 2                   

PERMISSIONS                                                                     
OWNER          : um-                 
GROUP          : ---                 
OTHER          : ---                 

VIRTUAL NETWORK TEMPLATE                                                        
BRIDGE="br0"
DNS="8.8.8.8"
GATEWAY="192.168.1.1"
NETWORK_ADDRESS="192.168.1.0"
NETWORK_MASK="255.255.255.0"
PHYDEV=""
SECURITY_GROUPS="0"
VLAN="NO"
VLAN_ID=""

ADDRESS RANGE POOL                                                              
AR 0                                                                            
SIZE           : 10                  
LEASES         : 2                   

RANGE                                   FIRST                               LAST
MAC                         02:00:c0:a8:01:0a                  02:00:c0:a8:01:13
IP                               192.168.1.10                       192.168.1.19

```


##Additional configuration and random stuff

IMPORTANT: this is not required for CODEC project. It is just a series of notes on OpenNebula related things required at some moments, left here as a reference and for historical reasons

###Convert CHAIN (or other) virtual images into OpenNebula format

The problem is that the images are in a format not supported by Open Nebula.

The AppMArket and AppConverter should to this automatically, but until it is correctly configured the best alternative is to do it manually.

```
#download image: OVA format
#open OVA
tar -xvf generic_www.ova 

#convert extracted OVA to RAW
 qemu-img convert -f vmdk  generic_www-disk1.vmdk  -O raw converted_www.raw
```
and this RAW does work with OpenNebula


### Installation of a worker node on localhost

Create  host with name localhost, 

If configuring to employ Localhost as a computing resource, there may be problems (in CentOS ) with security.  What it helped me was 
```
#When you start virt-manager as a regular user, you may still be asked for the root password, even when you have setup the correct unix socket permissions (notification: “system policy prevents management of local virtualized systems”). This is because older versions of libvirt were using PolicyKit by default. Disable the use of PolicyKit by editing /etc/libvirt/libvirtd.conf. Uncomment the following options and change them to none :

vi /etc/libvirt/libvirtd.conf
and set
auth_unix_ro = "none"
auth_unix_rw = "none"
```

Create network with name localnetwork, driver dummy, bridge eno1, start mac 02:00:c0:65:a1:f0 , start IP 192.168.1.2


Change some security stuff on libvirt
```
vi  /etc/libvirt/qemu.conf

#values:
user = "root"
group = "root"
cgroup_device_acl = [
    "/dev/null", "/dev/full", "/dev/zero",
    "/dev/random", "/dev/urandom",
    "/dev/ptmx", "/dev/kvm", "/dev/kqemu",
    "/dev/rtc","/dev/hpet", "/dev/vfio/vfio"
]
ear_emulator_capabilities = 0
#
service libvirtd restart
```

### AppMarket installation

IMPORTANT NOTE: when this documentation was written, this was far from working fine. Look for the newest documentation in OpenNebula web


Install MongoDB. 
To do so, create a repo

```
[root@one01 one]# more /etc/yum.repos.d/mongodb.repo 
[mongodb-org-3.0]
name=MongoDB Repository
baseurl=http://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.0/x86_64/
gpgcheck=0
enabled=1
```
Install it 
```
yum install mongodb-org
```
And start it. NOTA: ¿ESTO SE TIENE QUE HACER AUTOMATICO AL ARRANCAR? IMAGINO QUE SI...
```
service mongod start
```

Install required packages
```
yum install patch
```


Get the rpms and install them. This might be done from source too (I guess...). I did it from 
```
wget http://downloads.opennebula.org/packages/appmarket-2.0.3/appmarket-worker_2.0.3.rpm
wget http://downloads.opennebula.org/packages/appmarket-2.0.3/appmarket_2.0.3.rpm

sudo yum localinstall appmarket_*.rpm
```

Install ruby stuff 
```
gem install bundler

/usr/lib/one/ruby/oneapps/market
bundle install
```

Configure IP
```
vi /etc/one/appmarket-server.conf
:host: 192.101.161.227 #well, your server's IP
```

Start it!

```
appmarket-server  start
```

Now, connect it with Sunstone. This is copypasted from AppMarket we.

Enabling the Sunstone Tabs
--------------------------

The AppMarket tabs are not included in sunstone by default. To enable them, edit */etc/one/sunstone-views.yaml* and include the AppMarket tabs

* */etc/one/sunstone-views.yaml*

        ...
        available_tabs:
            - dashboard-tab
            ...

            - apptools-appmarket-dashboard
            - apptools-appmarket-appliances

Also include the appmarket in the routes section of */etc/one/sunstone-server.conf*

* */etc/one/sunstone-server.conf*

        ...
        routes:
        ...
            - appmarket

Also edit */etc/one/sunstone-views/admin.yaml* and */etc/one/sunstone-views/user.yaml* and add  the Appmarket tabs inside *enabled_tabs*:

* */etc/one/sunstone-views/admin.yaml* and */etc/one/sunstone-views/user.yaml*

        enabled_tabs:
            dashboard-tab: true

            ...

            apptools-appmarket-dashboard: true
            apptools-appmarket-appliances: true

And the corresponding sections for the tabs at the end of the file. These tabs are configurable and can be adapted depending on the kind of user that is interacting with the AppMarket. These are the two options that we propose as an example, one for the admin of the marketplace and another one for regular users.

#### Admin View /etc/one/sunstone-views/admin.yaml

The admin will be able to:

* List all the appliances even those that are not in ready state
* Create appliances
* Convert appliances
* Delete appliances
* Import appliances into OpenNebula from Sunstone

![appmarket_admin_view](images/appmarket_admin_view.png)

Yaml /etc/one/sunstone-views/admin.yaml:

        # BOTTOM OF FILE
        apptools-appmarket-dashboard:
            panel_tabs:
            table_columns:
            actions:
        apptools-appmarket-appliances:
            panel_tabs:
                appmarketplace_info_tab: true
                appmarketplace_jobs_tab: true
                appmarketplace_template_tab: true
            panel_tabs_actions:
                appmarketplace_jobs_tab:
                    Job.del: true
            table_columns:
                - 0         # Checkbox
                #- 1         # ID
                - 2         # Name
                - 3         # Status
                - 4         # Publisher
                - 5         # Hypervisor
                - 6         # Arch
                - 7         # Format
                #- 8         # Tags
                - 9         # Created
            actions:
                AppMarket.refresh: true
                AppMarket.import: true
                AppMarket.delete: true
                AppMarket.convert: true
                AppMarket.create_dialog: true

#### User View /etc/one/sunstone-views/user.yaml

The user will be able to:

* List the appliances in ready state
* Import appliances into OpenNebula from Sunstone


Yaml /etc/one/sunstone-views/user.yaml:

        # BOTTOM OF FILE
        apptools-appmarket-dashboard:
            panel_tabs:
            table_columns:
            actions:
        apptools-appmarket-appliances:
            panel_tabs:
                appmarketplace_info_tab: true
                appmarketplace_jobs_tab: false
                appmarketplace_template_tab: true
            panel_tabs_actions:
                appmarketplace_jobs_tab:
                    Job.del: false
            table_columns:
                - 0         # Checkbox
                #- 1         # ID
                - 2         # Name
                #- 3         # Status
                - 4         # Publisher
                - 5         # Hypervisor
                - 6         # Arch
                - 7         # Format
                #- 8         # Tags
                - 9         # Created
            actions:
                AppMarket.refresh: true
                AppMarket.import: true
                AppMarket.delete: false
                AppMarket.convert: false
                AppMarket.create_dialog: false

####And...

This does not work 100% right now. Will finish documentation when it is ready

### rOCCI

Server guide: https://wiki.egi.eu/wiki/rOCCI:ROCCI-server_Admin_Guide

Depsues de crear usuario rocci, cambar la pass con  oneuser passwd <id> <password> --sha1 . Lo del sha1 es improtante, si no casca (error de "password is too short" en el log de one)

Passwd que hay que meter para CHAIN

"/C=IT/O=INFN/OU=Robot/L=Catania/CN=Robot:CataniaScienceGateway-RobertoBarbera/VO=eumed/Role=NULL/Capability=NULL"

####  CHAIN templates
Location:  /etc/rocci-server/backends/opennebula/fixtures/resource_tpl


#### Image contextualization

Objective is to include Open Nebula contextualization software on OS images, so they get network and so.

This process is valid for images that you can't access (because you don't have root access or whatever).

Note that this may not be the best alternative. Right now I am following the next step, DHCP server. 

mount image
```
losetup /dev/loop0 ttylinux.img #image name
kpartx -av /dev/loop0
mount /dev/mapper/loop0p1 /mnt    #replace /mnt where the folder you want
```

Download OpenNebula contextualization package. Information is on their web, http://docs.opennebula.org/4.12/user/virtual_machine_setup/bcont.html#bcont

Unpack RPM
```
rpm2cpio one-context_4.10.0.rpm  | cpio -idmv
```

Copy RPM content on virtual machine. In this case, 

```
(DO NOT COPY/PASTE THIS, IT IS JUST AN EXAMPLE)
 cp ./etc/init.d/vmcontext mounted_image/etc/init.d/
  cp -r etc/one-context.d/ mounted_image/etc/
 cp ./etc/udev/rules.d/*  mounted_image/etc/udev/rules.d/
```

and umount image
```
umount /mnt
kpartx -dv /dev/loop0
 losetup -d /dev/loop0
```


#### Problem mounting images
if
```
mount /dev/mapper/loop0p1 /mnt    #replace /mnt where the folder you want
```
returns 

```
mount: unknown filesystem type 'LVM2_member'
```

there is some stuff to do.

```
fdisk -l

Disk /dev/sda: 73.4 GB, 73407820800 bytes, 143374650 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Identificador del disco: 0x000b859e

Disposit. Inicio    Comienzo      Fin      Bloques  Id  Sistema
/dev/sda1   *        2048     1230847      614400   83  Linux
/dev/sda2         1230848    21710847    10240000   83  Linux
/dev/sda3        21710848    23807999     1048576   82  Linux swap / Solaris
/dev/sda4        23808000   143374649    59783325    5  Extended
/dev/sda5        23810048   143374335    59782144   83  Linux

Disk /dev/mapper/loop0p2: 10.2 GB, 10212081664 bytes, 19945472 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/loop0p3: 21.5 GB, 21472778240 bytes, 41939020 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/VolGroup-lv_root: 30.6 GB, 30605836288 bytes, 59777024 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/VolGroup-lv_swap: 1073 MB, 1073741824 bytes, 2097152 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/loop0p1: 524 MB, 524288000 bytes, 1024000 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

```
Here we see 
- /dev/mapper/loop0p2
- /dev/mapper/loop0p3


We do a disk scan
```
[root@vmpool018 1]# lvmdiskscan
  /dev/loop0            [      30,00 GiB] 
  /dev/mapper/loop0p1   [     500,00 MiB] 
  /dev/sda1             [     600,00 MiB] 
  /dev/mapper/loop0p2   [       9,51 GiB] LVM physical volume
  /dev/sda2             [       9,77 GiB] 
  /dev/mapper/loop0p3   [      20,00 GiB] LVM physical volume
  /dev/sda3             [       1,00 GiB] 
  /dev/VolGroup/lv_swap [       1,00 GiB] 
  /dev/VolGroup/lv_root [      28,50 GiB] 
  /dev/sda5             [      57,01 GiB] 
  2 disks
  6 partitions
  0 LVM physical volume whole disks
  2 LVM physical volumes
```

We examine the logical volumes

```
[root@vmpool018 1]# lvscan
  ACTIVE            '/dev/VolGroup/lv_root' [28,50 GiB] inherit
  ACTIVE            '/dev/VolGroup/lv_swap' [1,00 GiB] inherit
```

And we can then mount the one we want
```
 mount /dev/VolGroup/lv_root mounted_image/
```

I don't know exactly why this works and whether it makes any sense, but it does work, so I guess it is OK.


####DHCP server

This process installs a DHCP at the head node of the OpenNebula cluster. This way, nodes do not require to be contextualized, as they get the IP and so from DHCP.

Fisrt step is to create a network in Open Nebula that asigns the MAC and IP. In fact only the MAC will be employed (as the IP is assigned by the DHCP server) but we eant Open Nebula to know the IP.  In our configuration, MAC is 02:00:c0:65:a1:f0 and IP range starts at 192.101.161.240

Then, install dhcp server at the head node, one01. Just a package,

```
yum install dhcp
```

Then, configuration of DHCP server at /etc/dhcp/dhcpd.conf.

Basic idea is: 
- do not give an address to anybody except the hardcoded MACS.
- MC-IP asignment is the same that in one01 network. 

```
[root@one01 dhcp]# more dhcpd.conf
#
# DHCP Server Configuration file.
#   see /usr/share/doc/dhcp*/dhcpd.conf.example
#   see dhcpd.conf(5) man page
#

# create new
# specify domain name
option domain-name "ciemat-vms";

# specify name server's hostname or IP address
option domain-name-servers one01.ciemat.es;

# default lease time
default-lease-time 600;
# max lease time
max-lease-time 7200;

# this DHCP server to be declared valid
authoritative;

# specify network address and subnet mask
subnet 192.101.161.0 netmask 255.255.255.0 {
    # specify the range of lease IP address
#    range dynamic-bootp 192.101.161.240 192.101.161.249;
    
    # specify broadcast address
    option broadcast-address 192.101.161.255;
    
   # specify default gateway
    option routers 192.101.161.1;

    group {
	    host host0  { hardware ethernet 02:00:c0:65:a1:f0; fixed-address 192.101.161.240; } 
	    host host1  { hardware ethernet 02:00:c0:65:a1:f1; fixed-address 192.101.161.241; } 
	    host host2  { hardware ethernet 02:00:c0:65:a1:f2; fixed-address 192.101.161.242; } 
	    host host3  { hardware ethernet 02:00:c0:65:a1:f3; fixed-address 192.101.161.243; } 
	    host host4  { hardware ethernet 02:00:c0:65:a1:f4; fixed-address 192.101.161.244; } 
	    host host5  { hardware ethernet 02:00:c0:65:a1:f5; fixed-address 192.101.161.245; } 
	    host host6  { hardware ethernet 02:00:c0:65:a1:f6; fixed-address 192.101.161.246; } 
	    host host7  { hardware ethernet 02:00:c0:65:a1:f7; fixed-address 192.101.161.247; } 
	    host host8  { hardware ethernet 02:00:c0:65:a1:f8; fixed-address 192.101.161.248; } 
	    host host9  { hardware ethernet 02:00:c0:65:a1:f9; fixed-address 192.101.161.249; } 
    }
}

```

and this works. 
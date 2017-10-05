1.- install CentOS

2.-configure VirtualBox to provide fixed IPs.

We need 2 networks on each VM. one is for internet, one is for fixed IP.

VirtualBox congfiguration:
2.1- Create host-only network. Default values are OK.

![](http://www.coding4streetcred.com/blog/image.axd?picture=virtualbox%20networking_thumb.png)
 
2.2. Set the VM to use that network too

![](http://www.coding4streetcred.com/blog/image.axd?picture=vm%20host-only%20adapter_thumb.png)

3.- Configure fixed IPs in virtual machine

```
ifconfig -> see that fixed network name is "enp0s8"

# more /etc/sysconfig/network-scripts/ifcfg-enp0s8 
TYPE=Ethernet
BOOTPROTO="static"
NAME=enp0s8
DEVICE=enp0s8
ONBOOT=yes
IPADDR=192.168.56.110  <---------- this is the IP we want
NETMASK=255.255.255.0
NM_CONTROLLED=no
```

4.- configure VM hostname
```
#more /etc/hostname
slurm_master
```

5.- Install DMTCP following this instructions : https://github.com/ciemat-tic/codec/wiki/Slurm-DMTCP

important flag: --with-prefix=/shared/dmtcp

6.- Install Slurm following this instructions https://github.com/ciemat-tic/codec/wiki/Slurm-cluster 

Some things: 

Downloaded with: git clone https://github.com/supermanue/slurm.git

Libraries to avoid warnings on configure: 
```
yum install -y numactl-devel  libcurl-devel readline-devel man2html lua-devel rrdtool-devel freeipmi-devel pmix-devel hwloc-devel lz4-devel json-c-devel pam-devel 
```

bug in MariaDB (Oct.2017) obliges to do this hack:
```
[root@slurm_master lib64]# pwd
/usr/lib64

[root@slurm_master lib64]# ls *maria*
libmariadbclient.a

[root@slurm_master lib64]# pkg-config --libs mariadb
-lmariadb -lpthread -lz -ldl -lm -lssl -lcrypto  
###AS YOU CAN SEE, "lmariadb" IS MISSING. WE MANUALLY CREATE A LINK

[root@slurm_master lib64]# sudo ln -s /usr/lib64/libmariadbclient.a /usr/lib64/libmariadb.a
```

DMTCP branch: git checkout DMTCP

important flags on configure: --with-dmtcp=/shared/dmtcp --prefix=/shared/slurm

FALTA:
- SCRIPTS PROLOG/EPILOG
- DIRECTORIOS DE CHECKPOINT. PROBAR PERMISOS
- MVAPICH2
- SCRIPTS ARRANQUE SLURMCTLD, SLURMDBD. ARRANQUE AUTOMATICO AL REINCIAR
- EJECUTAR LODE MARIADB DE PERMISOS PARA BBDD DE SLURM
- CLONAR PARA SLAVE1
- ARRANQUE AUTOMATICO DE SLURMD EN SLAVE1
- FICHEROS DE CONFIGURACION EN /ETC DE LSURM. COPIARLOS DE LKA OTRA WIKI, ADAPTAR, PONER AQUI EL TEXTO COMPLETO

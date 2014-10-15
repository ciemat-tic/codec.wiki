##§lurm virtual machines

####Configuration

This is my experience on following https://computing.llnl.gov/linux/slurm/quickstart_admin.html


* Start with a clean machine. in this case, image called "CentOS-minimal"

* Install:
```bash 
#Install epel, gcc and some basic stuff
yum install epel gcc wget perl

```

* Install [MUNGE](https://code.google.com/p/munge/), employed for security. I followed guide here https://code.google.com/p/munge/wiki/InstallationGuide
```bash
#install
yum install munge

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
* Configure: 
*    Execute doc/html/configurator.html. My options are:
```bash
master: slurm-master
computing nodes: slurm-compute[1-9]
partition: debug
CPUs y tal: 1
Memory: 512
slurm user: slurm

and the rest, by default
```
*    copy resulting file to "/usr/local/etc/slurm.conf"


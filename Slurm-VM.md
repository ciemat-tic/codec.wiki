##§lurm virtual machines

####Configuration

This is my experience on following https://computing.llnl.gov/linux/slurm/quickstart_admin.html


* Start with a clean machine. in this case, image called "CentOS-minimal"

* Install:
```bash 
#Install epel for package availability
yum install epel

#install gcc, basic
yum install gcc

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
 
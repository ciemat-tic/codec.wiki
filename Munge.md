
#####Munge
[MUNGE](https://code.google.com/p/munge/), employed for security. I followed guide here https://code.google.com/p/munge/wiki/InstallationGuide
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
service munge start
chkconfig  munge on

```
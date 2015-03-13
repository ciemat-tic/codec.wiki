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

This may not be neccesary, but it was a problem in my installation
```
(as oneadmin)

oneuser list 

(see ID of user "serveradmin", likely to be 1)
oneuser passwd 1 myPassword --sha1
echo serveradmin:myPassword >  /var/lib/one/.one/sunstone_auth
```

##Install AppMarket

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

Accesss at 

http://192.101.161.227:6242/

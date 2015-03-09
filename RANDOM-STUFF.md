#Mount a SAMBA folder in system

This is useful to mount CIEMAT shared folder on init.
```
more /etc/hosts
(..)
172.17.112.14 cendat

more /etc/fstab
(...)
//cendat/u5682 /mnt/samba cifs  username=xxx,password=xxx  0  0


```
It probably requires some software to be installed. I have 
```
sudo apt-get install samba samba-client smbclient
```

although I suspect most of them are useless
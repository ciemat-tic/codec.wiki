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



#Make a Spanish Mac keyboard work in Linux

The problem is that two keys are changed.

In CentOS 7 it is solved by modifying

```
#/usr/share/X11/xkb/symbols/es
xkb_symbols "basic" {
(....)

#comment this line (original one) 
//    key <TLDE>        { [ masculine, ordfeminine,    backslash,   backslash ] };

#and add these two (replace functionality of previous one, and modify default behaviour of another
    key <LSGT>  { [ masculine, ordfeminine,    backslash,   backslash ] }; //esta es la de arriba a la izda, debe ir abajo izda
    key <TLDE> {[       less, greater, guillemotleft, guillemotright    ]};

```



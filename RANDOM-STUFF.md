#Path config

When installing things on non default locations, you have to make sure that they are detected by all users. That is made by

- adding new paths to default one
```bash
#/etc/profile
PATH:new_stuff:$PATH
```

-load it on start, including ssh commands
```
#.bashrc

if [ -f /etc/profile ]; then
        . /etc/profile
fi
```

#Slurm adjustments for minimal migration time


##SOME ARE MISSING, THIS IS NOT COMPLETE
Some parameters can be tweaked. It increases overhead so it is not useful for production environments, only for development purposes.

```
#slurmctld/slurmctld.h
#define PURGE_JOB_INTERVAL 300   <--- set to 10 or so. 
```

This next one can be adjusted in slurm.conf (MinJobAge)or in the source code. 
```
#common/read_config.h
#define DEFAULT_MIN_JOB_AGE         300  <-- Set to 10 or so, too. 
```
Doc says "The minimum age of a completed job before its record is purged from SLURM's active database. Set the values of MaxJobCount and MinJobAge to insure the slurmctld daemon does not exhaust its memory or other resources. The default value is 300 seconds. A value of zero prevents any job record purging. May not exceed 65533"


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

#Google Data

[Google data](http://googleresearch.blogspot.com.es/2011/11/more-google-cluster-data.html)
* Recently, we released a larger dataset. It covers a longer period of time (29 days) for a larger cell (about 11k machines) and includes significantly more information, including:

* The original resource requests, to permit scheduling experiments
    * request constraints and machine attriibutes
    * machine availability and failure events
    * some of the reasons for task exits
    * (obfuscated) job and job-submitter names, to help identify repeated or related jobs
    * more types of usage information
    * CPI (cycles per instruction) and memory traffic for some of the machines

#Service to start and stop slurm stuff
 
Make sure that path indicated in ExecStart is correct.

Then, slurmd/slurmctl/slurmdbd can be started/stopped/restarted with
```
service slurmd stop
service slurmd start
service slurmd restart
```


slurmctld
```
#systemd/system/slurmctld.service
[Unit]
Description=slurmd Service
After=home.mount

[Service]
Type=simple
User=slurm
ExecStart=/home/localsoft/slurm/sbin/slurmctld -cD
Restart=on-abort

[Install]
WantedBy=multi-user.target
```

slurmd
```
#systemd/system/slurmctld.service
[Unit]
Description=slurmd Service
After=home.mount

[Service]
Type=simple
User=slurm
ExecStart=/home/localsoft/slurm/sbin/slurmd -cD
Restart=on-abort

[Install]
WantedBy=multi-user.target
```

slurmdbd
```

slurmd
```
#systemd/system/slurmdbd.service
[Unit]
Description=slurmd Service
After=home.mount

[Service]
Type=simple
User=slurm
ExecStart=/home/localsoft/slurm/sbin/slurmdbd -cD
Restart=on-abort

[Install]
WantedBy=multi-user.target
```
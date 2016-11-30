There are different checkpoint libraries that can be used. Here, the functionality of each one is described



#BLCR 


This is easy to use an has directly integration with Slurm, BUT it does not checkpoint parallel apps.

##Installation and configuration of checkpoint library
```

#required lib
yum install kernel-devel

#download last version
wget https://upc-bugs.lbl.gov/blcr-dist/blcr-0.8.6_b2-1.src.rpm
#unpack
rpm2cpio blcr-0.8.6_b2-1.src.rpm | cpio -idmv

#install 
 cd blcr-0.8.6_b2/
./configure
make
make install

#test
make insmod check
```
And make them available for all users on init

```
#Load modules at boot time for every user
vi  /etc/sysconfig/modules/blcr.modules
#!/bin/sh
/sbin/insmod /usr/local/lib/blcr/3.10.0-123.20.1.el7.x86_64/blcr_imports.ko
/sbin/insmod /usr/local/lib/blcr/3.10.0-123.20.1.el7.x86_64/blcr.ko
chmod 755  /etc/sysconfig/modules/blcr.modules


#and indicate library path on boot
vi /etc/profile
export LD_LIBRARY_PATH=/usr/local/lib:/usr/local/lib64
```


##integration with slurm

Compile slurm with BLCR support
```
./configure <rest of options> --with-blcr
#if blcr is not on a standard folder, --with-blcr=<blcr path
```
Note that someting like this should appear. Be aware of warnings

```
checking for blcr installation
result: /soft/blcr
```

rest of compilation, as usual
```
make 
make install
```


Create the folder where checkpoint images will be stored
```
mkdir  <my slurm dir>/checkpoint
```

Add BLCR support to slurm and configure the image dir on slurm.conf

```
CheckpointType=checkpoint/blcr
JobCheckpointDir=/soft/slurm/checkpoint
```



##Testing

### Adding BLCR support to serial codes

Compile a code with BLCR support:

```
 gcc -o helloWorldBLCR helloWorld.c -L/soft/blcr/lib -lcr_run -u cr_run_link_me
```

### Without slurm

Execute application
```
 #compiled with BLCR support
./helloWorldBLCR

#not compiled with BLCR support
cr_run helloWorld
```

checkpoint
```
cr_checkpoint <job PID>
```

restart
```
cr_restart context.<job_PID>
```


### With slurm

#### srun 
- Execute application:
```
#srun_cr <my_app>
srun_cr sh long_task.sh
```

- Checkpoint:

- first test is accessing to the computing element, checkpointing it there knowing its PID.
```
ssh computing-element
cr_checkpoint <PID>
```

- Second test is to checkpoint from Master node (the proper way)
```
scontrol checkpoint create <slurm id>
```

- Restart:

- This restarts the process in the computing element.
```
cr_restart <context.id>
```

- this restarts sending to srun. It is a bit weird, should be polished

```
 srun --restart-dir=/home/slurm/slurm_jobs/2512.0/ random_command
```
where "2512.0" is the folde automatically created in the previous step, and "random_command" is anything, as it is not read. If the context file is not found, the returned error is 
`scontrol_checkpoint error: No such file or directory`


####sbatch

This is the best way to do it. 

First, this is an example script to be executed. Note that if the code (helloWorld) has not been compiled with BLCR support, it must be executed with "srun_cr". If it HAS been compiled with BLCR support, it can be directly executed.

```
#!/bin/bash

echo "hi this is hello worldBLCR"

#choose one
srun_cr ./helloWorld  #if NOT compiled with BLCR support
./helloWorldBLCR   # if compiled with BLCR support

echo "now exit"
```

Execute the application
```
sbatch myScript.sh
```

Checkpoint and kill it
```
scontrol checkpoint vacate <app id>
```

restart
```
scontrol checkpoint restart <app id>
```





#DMTCP

##installation & configuration

Required libraries
```
yum install svn patch

```

Obtain code from official repository 
```
https://github.com/dmtcp/dmtcp
```


Straightforward installation
```
./configure CFLAGS='-g -O0' CXXFLAGS='-g -O0' 
make
```


##testing

###without slurm
Test on a single machine.

- run coordinator in a shell with  "dmtcp_coordinator "
- Execute an app to checkpoint in another shell with "dmtcp_launch  my_application" 
- checkpoint from coordinator entering "c"
    - this creates a .dmtcp file where "dmtcp_launch" was executed an a dmtcp_restart_script.sh where "dmtcp_coordinator" was executed. This is a pointer to dmtcp_restart_script_XXXX.sh, also in the same folder.
    - execute this "dmtcp_restart_script.sh" to continue with the execution.
- Note that the file permissions belong to the user runnning dmtcp_launch . It does not work when executed with root, security issues or something 

##With slurm

missing


#CRIU

##Installation and configuration of checkpoint library

Available here:
https://github.com/ciemat-tic/codec/wiki/CRIU---DOCKER---SLURM

In particular, remember adding CRIU path to allowed sudo path: 
```
#/etc/sudoers
Defaults    secure_path = /sbin:/bin:/usr/sbin:/usr/bin:/soft/criu/sbin:/soft/criu/bin
```

make sure that it is reachable:
```
#/etc/profile
PATH=$PATH:/soft/criu/bin:/soft/criu/sbin #CRIU
```

and allow passwordless sudo for slurm user:
```
#/etc/sudoers
%users  ALL=/soft/criu/bin/crit, /soft/criu/sbin/criu
supermanue ALL = NOPASSWD: /soft/criu/bin/crit, /soft/criu/sbin/criu
```
##Integration with slurm

Nothing special :)

##Testing

###Without slurm

start application in a shell.
```
./helloWorld
```
in another one, get its PID and checkpoint it:
```
ps aux | grep helloWorld -> get PID
sudo criu dump -vvvv -o checkpoint_create.log --shell-job -D .  --leave-running -t <PID>
```

Now restart it:
(note that only a app image can exist on the dir, as its name is not specified)
```
$ sudo criu restore -vvvv -o checkpoint_restart.log  --shell-job -D .
```


###With Slurm

TODO
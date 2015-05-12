####BLCR - new version

this is the one being used right now. 

Easy to install, direct integration with slurm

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

####DMTCP

Another checkpointing library

Required libraries
```
yum install svn patch

```

Obtain code from official repository with
```
 svn co svn://svn.code.sf.net/p/dmtcp/code/trunk dmtcp-trunk 
```


Straightforward installation
```
./configure
make
make install
```

Test on a single machine.

- run coordinator in a shell with  "dmtcp_coordinator "
- Execute an app to checkpoint in another shell with "dmtcp_launch  my_application" 
- checkpoint from coordinator entering "c"
    - this creates a .dmtcp file where "dmtcp_launch" was executed an a dmtcp_restart_script.sh where "dmtcp_coordinator" was executed. This is a pointer to dmtcp_restart_script_XXXX.sh, also in the same folder.
    - execute this "dmtcp_restart_script.sh" to continue with the execution.
- Note that the file permissions belong to the user runnning dmtcp_launch . It does not work when executed with root, security issues or something 

It requires to compile batch plugin (to checkpoint Slurm apps) after installation. To do so, 
```bash
cd plugin/batch-queue
make install
```

And then execute applications with "dmtcp_launch **--rm** my_application"

Please regard that you need to have slurm+MPICH installed to run and checkpoint MPI applications and checkpoint them (OK, pretty obvious...)


#####BLCR

This is the checkpointing library.

IMPORTANT: at this moment, you have to apply the patch explained later. if not, it kind of works but sometimes crashes

Download from official repo. At this moment it is located [here](http://crd.lbl.gov/departments/computer-science/CLaSS/research/BLCR/berkeley-lab-checkpoint-restart-for-linux-blcr-downloads/)
Required libraries
```
yum install kernel-devel
```

REQUIRED PATCH
This is necessary at the moment of writing this, but probably won't be in the future. Lord knows...
```bash
--- cr_module/cr_rstrt_req.c    25 Dec 2012 03:27:28 -0000      1.393.4.16
+++ cr_module/cr_rstrt_req.c    8 Sep 2014 23:40:48 -0000
@@ -399,6 +399,7 @@
            spin_lock_irq(&pidmap_lock);
            upid = &pid->numbers[0];
            hlist_add_head_rcu(&upid->pid_chain,
&pid_hash[pid_hashfn(upid->nr, upid->ns)]);
+           upid->ns->nr_hashed++;
            spin_unlock_irq(&pidmap_lock);
        #endif
        }
```

Install
```bash
tar zxf blcr-<VERSION>.tar.gz
cd blcr-<VERSION>
../configure [ options ]
make
make install
```


Configure
```
#Load modules at boot time for every user
vi  /etc/sysconfig/modules/blcr.modules
#!/bin/sh
/sbin/insmod /usr/local/lib/blcr/2.6.32-431.29.2.el6.x86_64/blcr_imports.ko 
/sbin/insmod /usr/local/lib/blcr/2.6.32-431.29.2.el6.x86_64/blcr.ko 

chmod 755  /etc/sysconfig/modules/blcr.modules


#and indicate library path on boot
vi /etc/profile
export LD_LIBRARY_PATH=/usr/local/lib:/usr/local/lib64
```

Command-line based test in single machines (there are some more in [the official user guide](https://upc-bugs.lbl.gov/blcr/doc/html/BLCR_Users_Guide.html):
```bash
#path and so
cr_checkpoint --help

#run with checkpointing 
cr_run /bin/sleep 100

#save status
cr_checkpoint <pid of the app run in the previous line>

#restore
 cr_restart <file created in the previous path> 

```

There is a regression test suite. To execute it, 
```bash
#From blcr folder
make insmod check
```


#####SLURM integration

######BLCR
https://computing.llnl.gov/linux/slurm/checkpoint_blcr.html

Execute application:

```
#srun_cr <my_app>
srun_cr sh long_task.sh
```

Checkpoint:

-one test is accessing to the computing element, checkpointing it there knowing its PID.
```
ssh computing-element
cr_checkpoint <PID>
```

To checkpoint from Master node (the proper way)
```
scontrol checkpoint create <slurm id>
```

Restart:

-This restarts the process in the computing element. 
```
cr_restart <context.id>
```
- this restarts sending to srun. It is a bit weird, should be polished

```
 srun --restart-dir=/home/slurm/slurm_jobs/2512.0/ random_command
```
where "2512.0" is the folde automatically created in the previous step, and "random_command" is anything, as it is not read. 


Regard that this looks for context file in a certain location. if not found, the returned error is 
`scontrol_checkpoint error: No such file or directory`







######DMTCP
TO DO
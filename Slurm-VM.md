##§lurm virtual machines

####Configuration

This is my experience on following https://computing.llnl.gov/linux/slurm/quickstart_admin.html

Note that there are two users. In the master machine everythign is executed as root. In the computing elements, slurm daemons and stuff is executed as "slurm". This is different that in the configuration manuals, and explains the manual creation of several folders.

This starts with a clean machine. in this case, image called "CentOS-minimal" (user= root, password = admin). Unless explicitely stated, these steps must be perfomred both in Slurm Master and Compute.

DANGER
MPI employes a shared key mechanism, so you can access passwordless from the master to the computing nodes. However, OpenNebula contextualization overwrites it. So, in the computing template (not neccesarily in the master one) you have to disable "context-> add ssh contextualization"

##### Users

Create user slurm, which will manage everything. it is important that it has the same ID in all machines

```
#Create slurm user
useradd -p slurm  -u 500 -m slurm
```

Create slurm folder, where everythign related to slurm (logs, config...) wil be stored
```bash
mkdir /var/spool/slurm/
chown slurm /var/spool/slurm/

mkdir /var/spool/slurm/slurmState
chown slurm /var/spool/slurm/slurmState

mkdir /var/spool/slurm/slurmd
chown slurm /var/spool/slurm/slurmd

mkdir /var/spool/slurm/checkpoint
chown slurm /var/spool/slurm/checkpoint

```

Allow passwordless ssh from master to computing elements. NOTE: Here it is configured for user root, but possible must be done with someone else too.
```bash
#on master, as the user you want to configure
#create key
ssh-keygen -t rsa 

#copy key to relevant folder on computing element. Change "root" for the user you want
ssh root@slurm-compute1 mkdir -p .ssh
cat .ssh/id_rsa.pub | ssh root@slurm-compute1 'cat >> .ssh/authorized_keys'

#and test
ssh slurm-compute1
```

#####Network
Network configuration:
* we want that the machine obtains its name via DNS. To do so, 
* remove any /etc/hostname
* remove name (if any) from /etc/sysconfig/network
* add the following /etc/hosts. The idea is that to obtain its name, the machine first look at the previous file (that don't provide any information) and then employ its /etc/hosts to determine its own name based on its IP. 
```bash
127.0.0.1   localhost.localdomain
::1         localhost localhost.localdomain

192.168.122.2 slurm-master
192.168.122.11 slurm-master

192.168.122.121 slurm-compute1
192.168.122.122 slurm-compute2
192.168.122.123 slurm-compute3
192.168.122.124 slurm-compute4
192.168.122.125 slurm-compute5
192.168.122.126 slurm-compute6
192.168.122.127 slurm-compute7
192.168.122.128 slurm-compute8
192.168.122.129 slurm-compute9
```

Configure IPtables. 
* On Master: TODO
* On Computing: TODO
* in the meanwhile, disable
```bash
chkconfig iptables off
```

Configure NTP server so all the machines have the same time
```bash
yum install ntp
/etc/init.d/ntpd restart

#make it start on boot by adding same line on 
chkconfig ntpd on

```

####Required Software

####NFS
NFS server to share disk. In this case, they share "/home"

```
#SERVER
#install packages
yum install nfs-utils nfs-utils-lib

#start services
chkconfig nfs on #with this one, it will start on boot
service rpcbind start
service nfs start

#export home directory
vi /etc/exports
/home 192.168.122.0/24(rw,sync,no_root_squash,no_subtree_check)

#start exporting
 exportfs -a

#CLIENTS
#install
yum install nfs-utils nfs-utils-lib

#create folders
mkdir /home

#and mount!
mount slurm-master:/home /home

#add it to /etc/fstab, so it starts at init time
slurm-master:/home  /home   nfs      auto,noatime,nolock,bg,nfsvers=3,intr,tcp,actimeo=1800 0 0
```

Make sure that users and groups have consistent PIDs. In my case, 
```bash
#/etc/group
munge:x:499:
slurm:x:500:

#/etc/passwd
slurm:x:500:500::/home/slurm:/bin/bash

```

#####Random stuff

Install additional software:
```bash 
#Install gcc and some basic stuff
yum install gcc wget perl

#This can be "epel" or "epel-release" depending on something (not totally sure of this, anyway)
 yum install epel-release

```

#####MySQL
Mysql configuration
* Installation
```bash
sudo yum install mysql mysql-dev mysql-server mysql-devel
/usr/bin/mysql_install_db  # create tables and so
```

* Start on boot
```bash
vi /etc/rc.local
add mysqld_safe&
```

* Configuration
```bash
#login
mysql

#Grant access to user slurm (or whoever executes slurmdbd)
grant all on slurm_acct_db.* TO 'slurm'@'localhost';
grant all on slurm_acct_db.* TO 'slurm'@'slurm-master';
```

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

#####BLCR

This is the checkpointing library.

IMPORTANT: there is a testsuite for this library, but it fails and hangs my virtual machine when running it. I have not tested it with this mechanism (just with the following instructions) and works fine, but who knows...

Download from official repo. At this moment it is located [here](http://crd.lbl.gov/groups-depts/ftg/projects/current-projects/BLCR/berkeley-lab-checkpoint-restart-for-linux-blcr-downloads/)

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

Command-line based test (there are some more in [the official user guide](https://upc-bugs.lbl.gov/blcr/doc/html/BLCR_Users_Guide.html):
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

Full test
```bash
#From blcr folder
make insmod check
```

#####MPICH

This is the checkpointing library.

What I have found easier is to install everything in a shared disk, so only one installation is required.

NOTE: MPICH2 is present in yum for CentOS. It is however an older version, so I prefer to download the source code and install it from scratch

Required software
```bash 
yum install gcc-gfortran  gcc-c++
```

Download from [MPICH HOME PAGE](http://www.mpich.org/downloads/)

Install. As said, this is only required in the master, as will be exported via NFS to the rest
```bash
 tar -xzvf mpich-*

#create folder where everything will be installed, plus a tmp folder
mkdir /home/mpich3
mkdir /tmp/mpich3
cd /tmp/mpich3

#install
(source code)/mpich-3.1.3/configure --prefix=/home/mpich3/
make
make install

#update PATH so it can be used
export PATH=/home/mpich3/bin:$PATH
vi /etc/profile
(copy the same export here)

```


####SLURM 

Install slurm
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
```

Create folder for Slurm sequrity copies
```bash
mkdir /var/spool/slurm/slurmState
chown slurm /var/spool/slurm/slurmState/
```
Slurm configuration can be done in two ways. The easiest one is to execute doc/html/configurator.html. My options are:
```bash
master: slurm-master
computing nodes: slurm-compute[1-9]
partition: debug
CPUs y tal: 1
Memory: 1 # this is a minnimum, so no problem
slurm user: slurm
SlurmdUser: slurm (who will run slurm daemon and thus execute stuff on the clusters)
StateSaveLocation=/var/spool/slurm/slurmState

JobCheckpointDir=/var/spool/slurm/checkpoint

CheckpointType=checkpoint/blcr    

SlurmctldPidFile=/var/spool/slurm/slurmctld.pid 
SlurmdPidFile=/var/spool/slurm/slurmd.pid
SlurmdSpoolDir=/var/spool/slurm/slurmd

MpiDefault=pmi2 #no idea why this one, but works with mpich2


and the rest, by default
```
Copy resulting file to "/usr/local/etc/slurm.conf"


Configure accounting. To do so, create config file in "/usr/local/etc/slurmdbd.conf" . IN my case, contents are:
```bash
ArchiveEvents=yes
ArchiveJobs=yes
ArchiveSteps=no
ArchiveSuspend=no
#ArchiveScript=/usr/sbin/slurm.dbd.archive
AuthInfo=/var/run/munge/munge.socket.2
AuthType=auth/munge
DbdHost=slurm-master
DebugLevel=4
PurgeEventAfter=1month
PurgeJobAfter=12month
PurgeStepAfter=1month
PurgeSuspendAfter=1month
LogFile=/var/spool/slurm/slurmdbd.log
PidFile=/var/spool/slurm/slurmdbd.pid
SlurmUser=slurm
StoragePass=""
StorageType=accounting_storage/mysql
StorageUser=slurm
```
Start it!
* Master (as slurm): ``` slurmctl```
    * IMPORTANT: in the case of problem, restart forgetting past state (submitted jobs, node status and that) with "-c"
* Master-accounting (as slurm) : ``` slurmcdbd```
* worker nodes (as root): ```slurmd```
* (add -Dvvv for debug)


Make it start on init. Add these lines in /etc/rc.local

```bash
#Master
su slurm -c  '/usr/local/sbin/slurmctld start'

mysqld_safe&
sleep 10
su slurm -c  '/usr/local/sbin/slurmdbd start'

#computing elements
/usr/local/sbin/slurmd start
```

####Testing

#####Manual tests
This is not intensive, just some stuff to check configuration

Basic slurm  Functions
```bash
#script
#!/bin/sh 
hostname

sbatch <script> #sends to queue
sinfo  #infrastructure status
squeue #queue status
scancel <id> #cancel job 
srun <script> #like sbatch but does not send to queue and returns promt. Instead, it waits until ready, executes and returns answer
```


MPI
```c
/* C Example */
#include <stdio.h>
#include <mpi.h>

int main (argc, argv)
     int argc;
     char *argv[];
{
  int rank, size;

  MPI_Init (&argc, &argv);	/* starts MPI */
  MPI_Comm_rank (MPI_COMM_WORLD, &rank);	/* get current process id */
  MPI_Comm_size (MPI_COMM_WORLD, &size);	/* get number of processes */
  printf( "Hello world from process %d of %d\n", rank, size );
  sleep(30 * (rank + 1) );
  printf( "Goodbye world from process %d of %d\n", rank, size );

  MPI_Finalize();
  return 0;
}
```

Test:
```
#SCRIPT
#!/bin/sh
mpirun ./helloWorldMPI


mpicc helloWorldMPI.c -o helloWorldMPI #Compile
srun -n 3 helloWorldMPI #submission with srun, as before. Note that we employ application name here
sbatch -N 3 mpi_script.sh  #here we employ the previous script. This is because sbatch does not support direct commands, just scripts
```




BLCR test

```bash
#script
#!/bin/sh 
hostname
sleep (100)
echo "now exiting"

#first, local tests
cr_run <scrip> #execute script with checkpoint support
cr_checkpoint <script_pid> #checkpoints task
cr_restart context.<pid> #restart execution, where context.<pid> is the name of the context file

#Then, slurm tests for serial tasks
srun_cr <script> #identical to srun, but allows to stop / checkpoint (like cr_run)
sbatch <script> this can be used only if checkpointing library has been specified in configuration (I think, not toatlly sure of this)
scancel <id> #cancel job (so you can test the restart)
scontrol checkpoint create <id> #creates a checkpoint of task Id of slurm
scontrol checkpoint restart <id> #restarts a checkpoint of task Id of slurm

#Last, slurm tests for parallel tasks
sbatch <script> 
```

#####Automatic

BLCR

There is a regression test suite. To execute it, 
```bash
make clean
make insmod check
```


SLURM
There is an automatic regression testing suite. It is located in the downloaded folder with the source code and so, "/testsuite/expect". It must be accessible both from master and computing nodes. 

Install: it requires a package. 
```bash
yum install expect 
```
Configuration file: say where are the slurm executables.
```bash
 whereis scontrol # now you know  where they are
vi globals.local
   set slurm_dir     "/usr/local"  #where this is the location obtained with the whereis command
```

Execute:
```bash
./regression
```

####Development tools

If you are going to use one of this machines (master makes sense) for development, you have to follow the next steps.

First, download Sublime Text

It requires some configuration.

```bash
#enable x11 forwarding
sudo vi /etc/ssh/sshd_config
X11Forwarding yes
X11UseLocalhost no

#restart server
sudo /etc/init.d/sshd reload

#install stuff
yum install xauth
```

you can then login with
ssh -X mymachine



####Slurm - single machine

This is an advanced guide. it described how to install a full Slurm cluster (master + computing elements) in a single node.

It is in fact very easy. 

First, follow the instructions of a standard slurm installation. Obvioulsy, both the instructions for master and computing element.

EXCEPT

compiliation (./configure) with flag: --enable-multiple-slurmd

Then, in the slurm.conf file, 
```bash
SlurmdPidFile=/var/spool/slurm/slurmd.%n.pid   #this %n allows multiple instances in a single machine
SlurmdLogFile=/var/spool/slurm/slurmd.%n.log

# COMPUTE NODES: two "Nodename" for a single "NodeHostname". Different Port number!!!
NodeName=slurm-master1 NodeHostname=slurm-master Port=17001 CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOWN 
NodeName=slurm-master2 NodeHostname=slurm-master Port=17002 CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOWN

PartitionName=debug Nodes=slurm-master[1-2], .....
```

For example, with jenkins nodes, resulting file is
```
ControlMachine=jenkins-master
AuthType=auth/munge
CacheGroups=0
CheckpointType=checkpoint/blcr
CryptoType=crypto/munge
JobCheckpointDir=/var/spool/slurm/checkpoint 
MpiDefault=pmi2
ProctrackType=proctrack/pgid
ReturnToService=1
SlurmctldPidFile=/var/spool/slurm/slurmctld.pid
SlurmctldPort=6817
SlurmdPidFile=/var/spool/slurm/slurmd.%n.pid
SlurmdPort=6818
SlurmdSpoolDir=/var/spool/slurm/slurmd
SlurmUser=slurm
SlurmdUser=root 
StateSaveLocation=/var/spool/slurm/slurmState
SwitchType=switch/none
TaskPlugin=task/none
InactiveLimit=0
KillWait=30
MinJobAge=300
SlurmctldTimeout=120
SlurmdTimeout=300
Waittime=0
FastSchedule=1
SchedulerType=sched/backfill
SchedulerPort=7321
SelectType=select/linear
AccountingStorageType=accounting_storage/mysql
AccountingStoreJobComment=YES
ClusterName=cluster
JobCompType=jobcomp/none
JobAcctGatherFrequency=30
JobAcctGatherType=jobacct_gather/none
SlurmctldDebug=3
SlurmdDebug=3
SlurmdLogFile=/var/spool/slurm/slurmd.%n.log
NodeName=jenkins-master1 NodeHostname=jenkins-master Port=17001 CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOW
N 
NodeName=jenkins-master2 NodeHostname=jenkins-master Port=17002 CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOW
N

NodeName=jenkins-compute[1-9] CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOWN 
PartitionName=debug Nodes=jenkins-master[1-2],jenkins-compute[1-9] Default=YES MaxTime=INFINITE State=UP
```


Now, start them indicating the node name, like
```bash
slurmd -N slurm-master1
slurmd -N slurm-master2
```

And that's pretty much everything


####Troubleshooting:

######Error:
```
slurmctld: error: Munge decode failed: Invalid credential
slurmctld: error: authentication: Invalid credential 
slurmctld: error: slurm_receive_msg: Protocol authentication error
```
solution: munge key must be identical both in master and computing nodes. For some reason, sometimes is different (I think other times it is not present on computing nodes, or something). Anyway, error is solved by copying it from /etc/munge/something.key on the master to the computing nodes. 


######Error:
MPICH does not work when employing a single physical node with several slurmd running. it requires a "standard" cluster (vitualized or whatever)



####DMTCP

Another checkpointing library

Required libraries
```
yumm install svn patch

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
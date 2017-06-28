##Slurm cluster

This page explains how to build a Slurm-based cluster with MPI capabilities and checkpointing mechanism. It includes an explanation on the required software and how to install and configure it.

It is based on https://computing.llnl.gov/linux/slurm/quickstart_admin.html , tailored to this project needs

This guide starts with a clean machine. In this case, image called "CentOS-minimal" (user= root, password = admin). Unless explicitly stated, these steps must be performed both in Slurm Master and Compute.


##### DANGER. Known bugs/incompatibilities

MPI employs a shared key mechanism, so you can access passwordless from the master to the computing nodes. However, OpenNebula contextualization overwrites it. So, in the computing template (not necessarily in the master one) you have to disable "context-> add ssh contextualization"


##### Graphical display
So users can try to avoid vi...

```
/etc/ssh/sshd_config
X11Forwarding yes
X11UseLocalhost no
```
```
yum install xauth
service sshd restart
```

and then login with "ssh -X" or "ssh -Y"


##### Users

Note that there are two users. In the master machine everything is executed as root. In the computing elements, slurm daemons and stuff is executed as "slurm". This is different that in the configuration manuals, and explains the manual creation of several folders.


Create user slurm, which will manage everything. it is important that it has the same ID in all machines

```
#Create slurm user
useradd -p slurm  -u 500 -m slurm
```

Create slurm folder, where everything related to slurm (logs, config...) will be stored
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

Do not ask for confirmation when accesing new nodes.
```bash

#on /etc/ssh/ssh_config
StrictHostKeyChecking no
```

Allow passwordless ssh from master to computing elements.

NOTE: repeat this with user slurm, so it can ssh root@slurm-compute1
```bash
#on master, as the user you want to configure
#create key
ssh-keygen -t rsa 

#copy key to relevant folder on computing element. Change "root" for the user you want
ssh root@slurm-compute1 mkdir -p .ssh
cat .ssh/id_rsa.pub | ssh root@slurm-compute1 'cat >> .ssh/authorized_keys'

#and test
ssh slurm-compute1

#if it does not work, set permissions on authorized_keys
chmod 500 .ssh/authorized_keys ##on slurm-compute1

```

NOTE: if you are configuring a single node, then the ssh config is 
```
cat .ssh/id_rsa.pub >> .ssh/authorized_keys
chmod 500 .ssh/authorized_keys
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

Disable IPtables. (DON'T do it on publicly accessible machines)
```bash
chkconfig iptables off
systemctl disable iptables
systemctl disable firewalld
systemctl stop firewalld
```

Configure NTP server so all the machines have the same time
```bash
yum install ntp
/etc/init.d/ntpd restart
#Or if it fails, use instead
service ntpd restart

#make it start on boot by adding same line on 
chkconfig ntpd on

```

####Required Software


Required libraries
```bash 
#Install gcc and some basic stuff
yum install gcc wget perl

yum install openssl-libs openssl-devel

#Aditional repository. This can be "epel" or "epel-release" depending on something
yum install epel-release
```

Required software. The installation of every one is detailed on an independent page

- [Munge](Munge) for user identification 

- [NFS](NFS) for disk sharing

- [Checkpointing library](Checkpointing-Libraries) to for task checkpoint/restart

- [MPICH](MPICH) MPI library


#####MySQL

I have installed MariabDB, according to this

https://mariadb.com/blog/installing-mariadb-10-centos-7-rhel-7

Install MariaDB repo
```bash
cat << EOT > /etc/yum.repos.d/MariaDB.repo
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.0/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
EOT
```
It is also required to install the dev package and the server, all together
(MariaDB-common and MariaDB-shared are included as part of the next installation)

```bash
yum install MariaDB-client MariaDB-devel MariaDB-server
```
* Start on boot
```bash
chkconfig mysql on
#or if it fails, try
service mysql start
```

* Configuration
```bash
#login
mysql

#Grant access to user slurm (or whoever executes slurmdbd)
grant all on slurm_acct_db.* TO 'slurm'@'localhost';
grant all on slurm_acct_db.* TO 'slurm'@'slurm-master';
```

Root should be able to access without password.
```
(login with user root, and current password)

mysql> use mysql;
mysql> update user set password=PASSWORD("") where User='root';
mysql> flush privileges;
mysql> quit
Step # 5: Stop MySQL Server:

/etc/init.d/mysql restart
```



####Slurm Installation

Depending on the things to be done with slurm (recompiling and so) this may be required, so it's better to install them just now

```
yum install libtool gtk2-devel glib2-devel automake autoconf gcc-c++
```

```bash
# Download SLURM from http://www.schedmd.com/#repos . I used
wget http://www.schedmd.com/download/latest/slurm-14.03.8.tar.bz2

#Check if bzip2 is installed, if not 
yum install bzip2

#untar
tar --bzip -x -f slurm*tar.bz2
#or
tar --bzip2 -x -f slurm*tar.bz2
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
Slurm configuration can be done in two ways. There is an automatic configurator doc/html/configurator.html. Since there is no browser in the virtual machine installation, maybe it is a good idea to set the configuration files in the local machine and to copy them to the virtual machine. I prefer to do it manually. Currently, my configuration file ( /usr/local/etc/slurm.conf ) is:


```
# /usr/local/etc/slurm.conf 

# slurm.conf file generated by configurator.html.
# Put this file on all nodes of your cluster.
# See the slurm.conf man page for more information.
#
ControlMachine=slurm-master
#ControlAddr=
#BackupController=
#BackupAddr=
# 
AuthType=auth/munge
CacheGroups=0
#CheckpointType=checkpoint/dmtcp 
#CheckpointPort=7979
CryptoType=crypto/munge
#DisableRootJobs=NO 
#EnforcePartLimits=NO 
#Epilog=
#EpilogSlurmctld= 
#FirstJobId=1 
#MaxJobId=999999 
#GresTypes= 
#GroupUpdateForce=0 
#GroupUpdateTime=600 
JobCheckpointDir=/home/slurm/checkpoint 
#JobCredentialPrivateKey=
#JobCredentialPublicCertificate=
#JobFileAppend=0 
#JobRequeue=1 
#JobSubmitPlugins=1 
#KillOnBadExit=0 
#LaunchType=launch/slurm 
#Licenses=foo*4,bar 
#MailProg=/bin/mail 
#MaxJobCount=5000 
#MaxStepCount=40000 
#MaxTasksPerNode=128 
MpiDefault=pmi2
#MpiParams=ports=#-# 
#PluginDir= 
#PlugStackConfig= 
#PrivateData=jobs 
ProctrackType=proctrack/pgid
#Prolog=
#PrologFlags= 
#PrologSlurmctld= 
#PropagatePrioProcess=0 
#PropagateResourceLimits= 
#PropagateResourceLimitsExcept= 
#RebootProgram= 
ReturnToService=1
#SallocDefaultCommand= 
SlurmctldPidFile=/var/spool/slurm/slurmctld.pid
SlurmctldPort=6817
SlurmdPidFile=var/spool/slurm/slurmd.pid
SlurmdPort=6818
SlurmdSpoolDir=/var/spool/slurm/slurmd
SlurmUser=slurm
#SlurmdUser=root 
#SrunEpilog=
#SrunProlog=
StateSaveLocation=/var/spool/slurm/slurmState/
SwitchType=switch/none
#TaskEpilog=
TaskPlugin=task/none
#TaskPluginParam=
#TaskProlog=
#TopologyPlugin=topology/tree 
#TmpFS=/tmp 
#TrackWCKey=no 
#TreeWidth= 
#UnkillableStepProgram= 
#UsePAM=0 
# 
# 
# TIMERS 
#BatchStartTimeout=10 
#CompleteWait=0 
#EpilogMsgTime=2000 
#GetEnvTimeout=2 
#HealthCheckInterval=0 
#HealthCheckProgram= 
InactiveLimit=0
KillWait=30
#MessageTimeout=10 
#ResvOverRun=0 
MinJobAge=300
#OverTimeLimit=0 
SlurmctldTimeout=120
SlurmdTimeout=300
#UnkillableStepTimeout=60 
#VSizeFactor=0 
Waittime=0
# 
# 
# SCHEDULING 
#DefMemPerCPU=0 
FastSchedule=1
#MaxMemPerCPU=0 
#SchedulerRootFilter=1 
#SchedulerTimeSlice=30 
SchedulerType=sched/backfill
SchedulerPort=7321
SelectType=select/linear
#SelectTypeParameters=
# 
# 
# JOB PRIORITY 
#PriorityFlags= 
#PriorityType=priority/basic 
#PriorityDecayHalfLife= 
#PriorityCalcPeriod= 
#PriorityFavorSmall= 
#PriorityMaxAge= 
#PriorityUsageResetPeriod= 
#PriorityWeightAge= 
#PriorityWeightFairshare= 
#PriorityWeightJobSize= 
#PriorityWeightPartition= 
#PriorityWeightQOS= 
# 
# 
# LOGGING AND ACCOUNTING 
#AccountingStorageEnforce=0 
#AccountingStorageHost=
#AccountingStorageLoc=
#AccountingStoragePass=
#AccountingStoragePort=
AccountingStorageType=accounting_storage/none
#AccountingStorageUser=
AccountingStoreJobComment=YES
ClusterName=cluster
#DebugFlags= 
#JobCompHost=
#JobCompLoc=
#JobCompPass=
#JobCompPort=
JobCompType=jobcomp/none
#JobCompUser=
#JobContainerType=job_container/none 
JobAcctGatherFrequency=30
JobAcctGatherType=jobacct_gather/none
SlurmctldDebug=3
#SlurmctldLogFile=
SlurmdDebug=3
#SlurmdLogFile=
#SlurmSchedLogFile= 
#SlurmSchedLogLevel= 
# 
# 
# POWER SAVE SUPPORT FOR IDLE NODES (optional) 
#SuspendProgram= 
#ResumeProgram= 
#SuspendTimeout= 
#ResumeTimeout= 
#ResumeRate= 
#SuspendExcNodes= 
#SuspendExcParts= 
#SuspendRate= 
#SuspendTime= 
# 
# 
# COMPUTE NODES 
NodeName=slurm-compute[1-9] CPUs=1 State=UNKNOWN 
PartitionName=debug Nodes=slurm-compute[1-9] Default=YES MaxTime=INFINITE State=UP

```

NOTE: if slurm folders are shared, with this configuration some files (SlurmctldPidFile=/var/spool/slurm/slurmctld.pid) are shared by all worker nodes. This is obviolsy wrong. IN this case it is possible to employ a wildcard, (SlurmctldPidFile=/var/spool/slurm/slurmctld.%n.pid), where %n is the host node name. This way every node creates a different one in the same folder. 




Configure accounting. To do so, create config file in "/usr/local/etc/slurmdbd.conf" . In my case, contents are:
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

You may check the basic commands, type:  sinfo, squeue,...


##### Services

System services can be created to manage slurm daemons. 

slurmctld:
```bash
#/etc/systemd/system/slurmctld.service 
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
```bash
#/etc/systemd/system/slurmd.service
[Unit]
Description=slurmd Service
After=home.mount

[Service]
Type=simple
User=root
ExecStart=/home/localsoft/slurm/sbin/slurmd -cD
Restart=on-abort

[Install]
WantedBy=multi-user.target
```


Then, service commands can be employed as root
```bash
#start slurmctd/slurmd
service slurmctld start
service slurmd start

#check status
systemctl status slurmctld.service
systemctl status slurmd.service

#make them start on init
chkconfig slurmctld on
chkconfig slurmd on
```

#####Testing and troubleshooting

They are on sepparate pages
- [Slurm-testing](Slurm-testing)
- [Slurm-troubleshooting](Slurm-troubleshooting)

#####Configure the ssh
To avoid the security question about connecting to a new remote machine, edit the /etc/ssh/ssh_config file and add:

```bash
#vi /etc/ssh/ssh_config
Host 192.168.1.*
        StrictHostKeyChecking no 
```

####Slurm - installation on a single machine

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


####Slurm - topology 

Slurm allows to specify different topologies. This is an example. 

We want a tree topology. Then, what we need is:

Compile the topology plugin on the master node. 
```bash
cd src/plugins/topology/tree/
make install
```

Tell slurmctld to employ this plugin
```bash
vi /usr/local/etc/slurm.conf
TopologyPlugin=topology/tree
```

Specify the topology. It must be in a file called topology.conf, located in the same folder that slurm.conf.
```
vi /usr/local/etc/topology.conf
# Switch Configuration
# imaginary topology:
#a switch for the working nodes in master
#a switch for the rest of working nodes
#a switch connecting everything
SwitchName=masterSwitch Nodes=slurm-master[1-3]
SwitchName=workingSwitch Nodes=slurm-compute[1-9]
SwitchName=bigFatSwitch Switches=masterSwitch,workingSwitch
```


# CURRENT ACME CONFIGURATION

Distribution of nodes:
- Production cluster
  - master: acme31
  - dabatase: acme31
  - workers: acme11, acme13, acme21-24  . acme11 is devoted to short jobs, all the others to any kind of job
  - partitions (queues)
   - - normal: all nodes EXCEPT acme11. 
   - - express: all nodes, including acme11. Jobs shorter than 20 minutes. 


- development
  - master: acme32
  - workers: acme12, acme32





## PRODUCTION NODE
Compiled with
```
./configure --prefix=/home/localsoft/slurm
```

slurm.conf
```
# /usr/local/etc/slurm.conf

# slurm.conf file generated by configurator.html.
# Put this file on all nodes of your cluster.
# See the slurm.conf man page for more information.
#
ControlMachine=acme31
#ControlAddr=
#BackupController=
#BackupAddr=
#
AuthType=auth/munge
CacheGroups=0
#CheckpointType=checkpoint/dmtcp
CryptoType=crypto/munge
#DisableRootJobs=NO
#EnforcePartLimits=NO
#Epilog=
#EpilogSlurmctld=
#FirstJobId=1
#MaxJobId=999999
#GresTypes=
#GroupUpdateForce=0
#GroupUpdateTime=600
JobCheckpointDir=/CHECKPOINTING_NFS/
#JobCredentialPrivateKey=
#JobCredentialPublicCertificate=
#JobFileAppend=0
#JobRequeue=1
#JobSubmitPlugins=1

#KillOnBadExit=0
#LaunchType=launch/slurm
#Licenses=foo*4,bar
#MailProg=/bin/mail
#MaxJobCount=5000
#MaxStepCount=40000
#MaxTasksPerNode=128
MpiDefault=pmi2
#MpiDefault=none
#MpiParams=ports=#-#
#PluginDir=
#PlugStackConfig=
#PrivateData=jobs
#Prolog=
#PrologFlags=
#PrologSlurmctld=
#PropagatePrioProcess=0
#PropagateResourceLimits=
#PropagateResourceLimitsExcept=
#RebootProgram=
ReturnToService=1
#SallocDefaultCommand=
SlurmctldPidFile=/var/slurm/slurmctld.%n.pid
SlurmctldPort=6817
SlurmdPidFile=/var/slurm/slurmd.%n.pid
SlurmdPort=6818
SlurmdSpoolDir=/var/slurm/
SlurmUser=slurm
#SlurmdUser=root
#SrunEpilog=
#SrunProlog=
StateSaveLocation=/var/slurm/
SwitchType=switch/none
#TaskEpilog=
#TaskProlog=
#TopologyPlugin=topology/tree
#TmpFS=/tmp
#TrackWCKey=no
#TreeWidth=
#UnkillableStepProgram=
#UsePAM=0
#
#
# TIMERS
#BatchStartTimeout=10
#CompleteWait=0
#EpilogMsgTime=2000
#GetEnvTimeout=2
#HealthCheckInterval=0
#HealthCheckProgram=
InactiveLimit=0
KillWait=30
#MessageTimeout=10
#ResvOverRun=0
MinJobAge=10
OverTimeLimit=UNLIMITED
SlurmctldTimeout=120
SlurmdTimeout=300
#UnkillableStepTimeout=60
#VSizeFactor=0
Waittime=0
#
#
# SCHEDULING
#DefMemPerCPU=0
FastSchedule=1
#MaxMemPerCPU=0
#SchedulerRootFilter=1
#SchedulerTimeSlice=30
SchedulerType=sched/backfill
#SchedulerType=sched/builtin
SchedulerPort=7321
#SelectType=select/linear  #DEDICATED NODES
SelectType=select/cons_res #DEDICATED SOCKETS Y DEDICATED CORES
#SelectTypeParameters=CR_Socket #DEDICATED SOCKETS
SelectTypeParameters=CR_CPU  #DEDICATED CORES



#SelectTypeParameters=
#
#
# JOB PRIORITY
#PriorityFlags=
PriorityType=priority/multifactor
#PriorityDecayHalfLife=
#PriorityCalcPeriod=
#PriorityFavorSmall=
#PriorityMaxAge=
#PriorityUsageResetPeriod=
#PriorityWeightAge=
#PriorityWeightFairshare=
#PriorityWeightJobSize=
#PriorityWeightPartition=
#PriorityWeightQOS=
#
#
# LOGGING AND ACCOUNTING
#AccountingStorageEnforce=0
#AccountingStorageHost=
#AccountingStorageLoc=
#AccountingStoragePass=
#AccountingStoragePort=
AccountingStorageType=accounting_storage/slurmdbd
#AccountingStorageType=accounting_storage/none
#AccountingStorageUser=
AccountingStoreJobComment=YES
ClusterName=acme
#DebugFlags=
#JobCompHost=
#JobCompLoc=
#JobCompPass=
#JobCompPort=
JobCompType=jobcomp/none
#JobCompUser=
#JobContainerType=job_container/none
JobAcctGatherFrequency=30
JobAcctGatherType=jobacct_gather/none
SlurmctldDebug=3
#SlurmctldLogFile=
SlurmdDebug=3
#SlurmdLogFile=
#SlurmSchedLogFile=
#SlurmSchedLogLevel=
#
#
# POWER SAVE SUPPORT FOR IDLE NODES (optional)
#SuspendProgram=
#ResumeProgram=
#SuspendTimeout=
#ResumeTimeout=
#ResumeRate=
#SuspendExcNodes=
#SuspendExcParts=
#SuspendRate=
#SuspendTime=
#
#
# COMPUTE NODES

#nodes
#NodeName=acme[11-14,21-24] CPUs=16 State=UNKNOWN
NodeName=acme[11-14,21-24] CPUs=16 Sockets=2 CoresPerSocket=8 ThreadsPerCore=1 State=UNKNOWN


#express partititon, only for short jobs
PartitionName=express Nodes=acme[11-14,21-24] MaxTime=00:20:00 State=UP

#default partition
PartitionName=normal Nodes=acme[13-14,21-24] default=YES MaxTime=23:59:00 State=UP
```

slurmdbd.conf
```
ArchiveEvents=yes
ArchiveJobs=yes
ArchiveSteps=no
ArchiveSuspend=no
#ArchiveScript=/usr/sbin/slurm.dbd.archive
AuthInfo=/var/run/munge/munge.socket.2
AuthType=auth/munge
DbdHost=acme31
DebugLevel=4
PurgeEventAfter=1month
PurgeJobAfter=12month
PurgeStepAfter=1month
PurgeSuspendAfter=1month
LogFile=/home/localsoft/slurm/spool/slurmdbd.log
PidFile=/home/localsoft/slurm/spool/slurmdbd.pid
SlurmUser=slurm
StoragePass=""
StorageType=accounting_storage/mysql
StorageUser=slurm
PrivateData=jobs
```

## Devel cluster
compiled with
```
./configure --with-dmtcp=/home/localsoft/dmtcp/bin --prefix=/home/localsoft/slurm_devel
```

slurm.conf
```
# /usr/local/etc/slurm.conf

# slurm.conf file generated by configurator.html.
# Put this file on all nodes of your cluster.
# See the slurm.conf man page for more information.
#
ControlMachine=acme32
#ControlAddr=
#BackupController=
#BackupAddr=
#
AuthType=auth/munge
CacheGroups=0
CheckpointType=checkpoint/dmtcp
CryptoType=crypto/munge
#DisableRootJobs=NO
#EnforcePartLimits=NO
#Epilog=
#EpilogSlurmctld=
#FirstJobId=1
#MaxJobId=999999
#GresTypes=
#GroupUpdateForce=0
#GroupUpdateTime=600
JobCheckpointDir=/CHECKPOINTING_NFS/
#JobCredentialPrivateKey=
#JobCredentialPublicCertificate=
#JobFileAppend=0
#JobRequeue=1
#JobSubmitPlugins=1

#KillOnBadExit=0
#LaunchType=launch/slurm
#Licenses=foo*4,bar
#MailProg=/bin/mail
#MaxJobCount=5000
#MaxStepCount=40000
#MaxTasksPerNode=128
MpiDefault=pmi2
#MpiDefault=none
#MpiParams=ports=#-#
#PluginDir=
#PlugStackConfig=
#PrivateData=jobs
#Prolog=
#PrologFlags=
#PrologSlurmctld=
#PropagatePrioProcess=0
#PropagateResourceLimits=
#PropagateResourceLimitsExcept=
#RebootProgram=
ReturnToService=1
#SallocDefaultCommand=
SlurmctldPidFile=/var/slurm/slurmctld.%n.pid
SlurmctldPort=6817
SlurmdPidFile=/var/slurm/slurmd.%n.pid
SlurmdPort=6818
SlurmdSpoolDir=/var/slurm/
SlurmUser=slurm
#SlurmdUser=root
#SrunEpilog=
#SrunProlog=
StateSaveLocation=/var/slurm/
SwitchType=switch/none
#TaskEpilog=
#TaskProlog=
#TopologyPlugin=topology/tree
#TmpFS=/tmp
#TrackWCKey=no
#TreeWidth=
#UnkillableStepProgram=
#UsePAM=0
#
#
# TIMERS
#BatchStartTimeout=10
#CompleteWait=0
#EpilogMsgTime=2000
#GetEnvTimeout=2
#HealthCheckInterval=0
#HealthCheckProgram=
InactiveLimit=0
KillWait=30
#MessageTimeout=10
#ResvOverRun=0
MinJobAge=10
OverTimeLimit=UNLIMITED
SlurmctldTimeout=120
SlurmdTimeout=300
#UnkillableStepTimeout=60
#VSizeFactor=0
Waittime=0
#
#
# SCHEDULING
#DefMemPerCPU=0
FastSchedule=1
#MaxMemPerCPU=0
#SchedulerRootFilter=1
#SchedulerTimeSlice=30
SchedulerType=sched/backfill
#SchedulerType=sched/builtin
SchedulerPort=7321
#SelectType=select/linear  #DEDICATED NODES
SelectType=select/cons_res #DEDICATED SOCKETS Y DEDICATED CORES
#SelectTypeParameters=CR_Socket #DEDICATED SOCKETS
SelectTypeParameters=CR_CPU  #DEDICATED CORES
PreemptMode=REQUEUE
PreemptType=preempt/partition_prio

#SelectTypeParameters=
#
#
# JOB PRIORITY
#PriorityFlags=
PriorityType=priority/multifactor
#PriorityDecayHalfLife=
#PriorityCalcPeriod=
#PriorityFavorSmall=
#PriorityMaxAge=
#PriorityUsageResetPeriod=
#PriorityWeightAge=
#PriorityWeightFairshare=
#PriorityWeightJobSize=
#PriorityWeightPartition=
#PriorityWeightQOS=
#
#
# LOGGING AND ACCOUNTING
#AccountingStorageEnforce=0
#AccountingStorageHost=
#AccountingStorageLoc=
#AccountingStoragePass=
#AccountingStoragePort=
#AccountingStorageType=accounting_storage/slurmdbd
AccountingStorageType=accounting_storage/none
#AccountingStorageUser=
AccountingStoreJobComment=YES
ClusterName=acme-devel
#DebugFlags=
#JobCompHost=
#JobCompLoc=
#JobCompPass=
#JobCompPort=
JobCompType=jobcomp/none
#JobCompUser=
#JobContainerType=job_container/none
JobAcctGatherFrequency=30
JobAcctGatherType=jobacct_gather/none
SlurmctldDebug=3
#SlurmctldLogFile=
SlurmdDebug=3
#SlurmdLogFile=
#SlurmSchedLogFile=
#SlurmSchedLogLevel=
#
#
# POWER SAVE SUPPORT FOR IDLE NODES (optional)
#SuspendProgram=
#ResumeProgram=
#SuspendTimeout=
#ResumeTimeout=
#ResumeRate=
#SuspendExcNodes=
#SuspendExcParts=
#SuspendRate=
#SuspendTime=
#
#
# COMPUTE NODES

#nodes
NodeName=acme[12,32] CPUs=16 Sockets=2 CoresPerSocket=8 ThreadsPerCore=1 State=UNKNOWN

#default partition
PartitionName=short Nodes=acme[12,32] MaxTime=01:00:00 State=UP  PriorityTier=10 PreemptMode=REQUEUE
PartitionName=normal Nodes=acme[32] default=YES MaxTime=23:59:00 State=UP  PriorityTier=10 PreemptMode=REQUEUE
PartitionName=highPriority  Nodes=acme[12,32] default=no MaxTime=23:59:00 State=UP PriorityTier=100
```


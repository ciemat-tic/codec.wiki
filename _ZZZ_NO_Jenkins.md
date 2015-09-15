##Jenkins 

This is the installation process to the Jenkins machine.

Note that this instructions aim to configure both Slurm master and computing elements in the same phisical node, where Jenkins is running. For independent machines some stuff will possibly be somehow different


#####installation and Configuration

As a first step, the guide to SLURM must be followed, installing everything BUT Slurm. This way, Jenkins can install Slurm from our repository and test the development process.

It requires a cluster, just as described in slurm. in this case, they are called jenkins-master and jenkins-compute. IPs are 12/13 for the master and 131/141 for the computing nodes. 

Required library
```bash
yum install java-1.7.0-openjdk java-1.7.0-openjdk-devel
```

And version control stuff
```bash
yum install git
```

Install with 
```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
sudo yum install jenkins
```

Configuration file is 
```bash
more /etc/sysconfig/jenkins
```

Start with
```bash
sudo service jenkins start/stop/restart

#start at boot
 chkconfig jenkins on
```

And you can access Jenkins at <IP>:8080

Now, as Slurm will require to have the same users in all machines, 
```bash
more /etc/passwd
# see jenkins user ID
ssh jenkins-compute1
useradd  -u 498 -m jenkins
```

Plugins:
* GIThub, so it can download the code automatically
* "Test in progress" , so it displays unity tests
* "Config file management", which allows to store configuration files and copy them to new installations of the software

Allow Jenkins to execute commands as any user. Required for daemons start/stop
```
visudo
#Comment these ones

#
#Defaults    requiretty
#Defaults   !visiblepw

#add this
jenkins ALL=(ALL) NOPASSWD: ALL
```

####Projects

Now, this are tests:

I want to automatize existing SLURM tests with Jenkins. To do so,

Configure project:

-Source: https://github.com/ciemat-tic/slurm.git

- Accion despues de ejecutar: ejecutar linea de comandos (shell)
```bash
mkdir -p /var/spool/slurm/
mkdir -p /var/spool/slurm/slurmState
mkdir -p /var/spool/slurm/slurmd
mkdir -p /var/spool/slurm/checkpoint

```

- Otra accion
```
#Compilation
sudo -u root ./configure --enable-multiple-slurmd
sudo -u root make
sudo -u root make install
```

- conifiguration file path: 
    - /usr/local/etc/slurmdbd.conf (database)
    - /usr/local/etc/slurm.conf (slurm config file) 

- accion
```bash
#manager 
sudo -u slurm /usr/local/sbin/slurmctld start
sleep 10

#database 
sudo -u slurm /usr/local/sbin/slurmdbd start
sleep 5

#working nodes
sudo -u root /usr/local/sbin/slurmd -N jenkins-master1
sudo -u root /usr/local/sbin/slurmd -N jenkins-master2


#Execution of regression tests
cd $WORKSPACE/testsuite/expect/
sudo -s 
echo "set slurm_dir     \"/usr/local\"" > globals.local
export LD_LIBRARY_PATH=/usr/local/lib:/usr/local/lib64
./regression

#cleaning
sudo -u root killall slurmctld
sudo -u root killall slurmd
sudo -u root killall slurmdbd
```

- Acciones para ejecutar despues- publicar resultado de jUnit. Fichero xml: "testsuite/expect/*.xml"

#####Fichero de configuración necesario en el paso anterior. 

Jenkins- Administrar Jenkins- Config files.


```bash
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
NodeName=jenkins-master1 NodeHostname=jenkins-master Port=17001 CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOWN 
NodeName=jenkins-master2 NodeHostname=jenkins-master Port=17002 CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOWN

NodeName=jenkins-compute[1-9] CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOWN 
PartitionName=debug Nodes=jenkins-master[1-2],jenkins-compute[1-9] Default=YES MaxTime=INFINITE State=UP
```


DATABASE
/usr/local/etc/slurmdbd.conf
```
ArchiveEvents=yes
ArchiveJobs=yes
ArchiveSteps=no
ArchiveSuspend=no
#ArchiveScript=/usr/sbin/slurm.dbd.archive
AuthInfo=/var/run/munge/munge.socket.2
AuthType=auth/munge
DbdHost=jenkins-master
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


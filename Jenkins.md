##Jenkins 

This is the installation process to the Jenkins machine.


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

Create a test directory where Jenkins has file permissions
```bash
mkdir /home/tests
chmod 777 /home/tests/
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
#cleaning
rm -rf /tmp/slurm
mkdir /tmp/slurm
chmod 777 /tmp/slurm
mkdir /tmp/slurm/slurmState
chmod 777 /tmp/slurm/slurmState/
```

- Otra accion
```

#Compilation
./configure  --prefix=/tmp/slurm/ --exec-prefix=/tmp/slurm
make
make install

#configuration
export PATH=/tmp/slurm/bin/:/tmp/slurm/sbin:$PATH
export LD_LIBRARY_PATH=/tmp/slurm/lib:$LD_LIBRARY_PATH 
```

- conifiguration file path: /tmp/slurm/etc/slurm.conf

- accion
```bash
#slurm execution
sudo -u slurm whoami
sudo -u slurm /tmp/slurm/sbin/slurmctld start

#testing
sleep 10
#ajustar path cuando lo integre con GIT
cd $WORKSPACE/testsuite/expect
echo "set slurm_dir /tmp/slurm" > globals.local
./regression
 sudo -u slurm /tmp/slurm/sbin/slurmctld stop
```

- Acciones para ejecutar despues- publicar resultado de jUnit. Fichero xml: "testsuite/expect/*.xml"

#####Fichero de configuración necesario en el paso anterior. 

Jenkins- Administrar Jenkins- Config files

```bash

ControlMachine=jenkins-master
AuthType=auth/munge
CacheGroups=0
CheckpointType=checkpoint/blcr
CryptoType=crypto/munge
JobCheckpointDir=/tmp/slurm/checkpoint 
MpiDefault=pmi2
ProctrackType=proctrack/pgid
ReturnToService=1
SlurmctldPidFile=/tmp/slurm/slurmctld.pid
SlurmctldPort=6817
SlurmdPidFile=/tmp/slurm/slurmd.pid
SlurmdPort=6818
SlurmdSpoolDir=/tmp/slurm/slurmd
SlurmUser=slurm
SlurmdUser=root 
StateSaveLocation=/tmp/slurm/slurmState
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
NodeName=jenkins-compute[1-9] CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOWN 
PartitionName=debug Nodes=jenkins-compute[1-9] Default=YES MaxTime=INFINITE State=UP

```



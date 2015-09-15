IMPORTANT NOTE: This information is extracted from  Slurm documentation but IT DOES NOT WORK.  Left here for future usage


### Download the project with Git 
First of all, update yum:
```
# yum update
```
Then, clone the project with <b>git</b> and get the correct branch
```
# git clone https://github.com/SchedMD/slurm.git
# cd slurm
# git checkout simulator
# git branch
  master
* simulator
```
### Required Software:
Required libraries
```
# yum install gcc wget perl
# yum install openssl-libs openssl-devel
# yum install epel-release
```
Required Software:
- [Munge](Munge) for user identification (everything but copying the key to every computing element) 
- MariaDB. Install the last repository throught https://downloads.mariadb.org/mariadb/repositories <br/>
Once you have the repository:
```
 # sudo yum install MariaDB-server MariaDB-common MariaDB-devel MariaDB-shared
```
Configuration:
```
# service mysql start
# chkconfig mysql on
# mysql
```
Grant access to user slurm (or whoever executes slurmdbd):
```
> create user 'slurm'@'localhost' identified by 'ihatelsf';
> grant all privileges on *.* to 'slurm'@'localhost';
> exit
```
Restart the Database:
```
# /etc/init.d/mysql restart
```
### Create the users
Create slurm user:
```
# useradd -p slurm  -u 500 -m slurm
```
Aditional user, required for some tests:
```
# useradd -p testuser  -u 502 -m testuser
```
####Network
Network configuration:
* we want that the machine obtains its name via DNS. To do so, 
* remove any /etc/hostname
* remove name (if any) from /etc/sysconfig/network
* add the following /etc/hosts. The idea is that to obtain its name, the machine first look at the previous file (that don't provide any information) and then employ its /etc/hosts to determine its own name based on its IP. 
**Important!!** The IP of slurm-master must be your IP
```bash
127.0.0.1   localhost.localdomain
::1         localhost localhost.localdomain

192.168.1.10 slurm-master #your IP

192.168.1.12 slurm-compute1
192.168.1.13 slurm-compute2
192.168.1.14 slurm-compute3
192.168.1.15 slurm-compute4
192.168.1.16 slurm-compute5
192.168.1.17 slurm-compute6
192.168.1.18 slurm-compute7
192.168.1.19 slurm-compute8
192.168.1.20 slurm-compute

```
Reboot the system:
```
# reboot
```
### Install the simulator
```
# cd /root/slurm
# ./configure --enable-simulator --prefix=/home/SLURM_SIM
# make -j install
# cd contribs/simulator
# make -j install
```
Create a subdirectory "tmp" for logs, which can be used by both the Slurm daemons and the simulator.
```
# mkdir /home/SLURM_SIM/tmp
# chown slurm:slurm /home/SLURM_SIM/tmp -R
```
### Build config files
Create the directory etc in /home/SLURM_SIM.
```
# mkdir /home/SLURM_SIM/etc
```
Upload the files (check first slurm.conf and slurmdbd.conf) to /home/SLURM_SIM/etc. The files are in https://github.com/ciemat-tic/codec/tree/master/software/slurm-simulator 
- slurm.conf  
- slurmdbd.conf  
- users.sim

### Start the service:
As slurm user, start the **slurmdbd** program, which creates your database. This command line will start the daemon in the foreground and send output to your terminal.As slurm again
```
 # su - slurm
 $ /home/SLURM_SIM/sbin/slurmdbd -Dvv
```
### Populate the database
(As root) In a new shell: Download the file mysql_perfdevel_slurm (you can get it from https://github.com/ciemat-tic/codec/tree/master/software/slurm-simulator) and copy it:
```
# wget https://raw.githubusercontent.com/ciemat-tic/codec/master/software/slurm-simulator/mysql_perfdevel_slurm
# mysql slurm_acct_db < mysql_perfdevel_slurm
# /home/SLURM_SIM/bin/sacctmgr show qos
# /home/SLURM_SIM/bin/sacctmgr show qos
# /home/SLURM_SIM/bin/sacctmgr show assoc
```
## Start the services as **slurm** (every service in a different shell):
```
  # su - slurm
  $ /home/SLURM_SIM/sbin/slurmctld -Dcv
  $ /home/SLURM_SIM/sbin/slurmd -Dcv
  $ /home/SLURM_SIM/bin/sinfo
```
## Use the simulator

Stop the slurmctld and slurmd processes.<br/>
As root, create the symbolic link:
```
# ln -s /usr/lib64/ /lib/x86_64-linux-gnu
``` 

As **slurm**, start the daemons under the simulator:
```
   # su - slurm
   $ cd /home/SLURM_SIM/sbin
   $ ./exec_sim.pl /home/SLURM_SIM/ 100
```
This scripts calls the sim_mgr program, which starts slurmctld and slurmd.<br/>
If you run:
```
   ps axl | grep sim_mgr
```
You get the something, then it is executing.<br/>

Check exec_sim.log, sim_mgr.log, slurmctld.log files in /home/SLURM_SIM/tmp.
<br/>
If the simulator runs fine, see a log of completed jobs in the file /home/SLURM_SIM/tmp/exec_sim.log
<br/>
Use the program /home/SLURM_SIM/sbin/list_trace to get a list of launched jobs. If it doesn't work, you need to download **test.trace** from https://github.com/ciemat-tic/codec/blob/master/software/slurm-simulator/test.trace and copy it in /home/SLURM_SIM/sbin
```
$ cd /home/SLURM_SIM/sbin
$ wget https://github.com/ciemat-tic/codec/blob/master/software/slurm-simulator/test.trace?raw=true
$ mv test.trace\?raw\=true test.trace
$ ./list_trace
```
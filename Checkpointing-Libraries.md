
####DMTCP

We are using this one now. 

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


Testsuite: NOTE: it does not workin in my computer right now :(
```
cd test
autotest.py
```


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


#####DMTCP testing

######Serial app, local machine
- start coordinator as user slurm with 
```
dmtcp_coordinator
```

- execute serial application with
```
dmtcp_launch /home/slurm/checkpoint_tester 10 20
```

- checkpoint pressing "c" in coordinator

- kill it

- restore executing 
```
sh dmtcp_restart_script.sh #find this file, it is created in the same folder where dmtcp_coordinator was executed. 
```


######Parallel app, local machine
- start coordinator as user slurm with 
```
dmtcp_coordinator
```

- execute parallel application with
```
dmtcp_launch mpirun -n 3 /home/slurm/helloWorldMPI
```

- checkpoint pressing "c" in coordinator

- kill it. You can kill it with CTRL+C or pressing "k" in coordinator. 

- you can check that it has been killed pressing "l" in coordinator, and seing whether there is any connected thread. 

- restore executing 
```
sh dmtcp_restart_script.sh 
```

######Serial app, remote machine

This includes connection with slurm.

-Compile 
```
cd plugin/batch-queue
make
```

- Adapt the slurm submission script, located in plugin/batch-queue/job_examples/slurm_launch.job, to your details. It  must again be placed on your home directory

- execute it
```
sbatch myscript
```

-  (there is probably a better way to do this). Take a look at slurm output dir, and get the remote hostname and port. Then, 

```
dmtcp_command c --host slurm-compute2 --port 58552  #checkpoint
dmtcp_command k --host slurm-compute2 --port 58552 #kill 
```

- restart with plugin/batch-queue/job_examples/slurm_rstr.job, that must again be placed on your home directory


######Parallel app, remote machine

This is juts as the previous one, and surprisingly works! Just sumbit the script with 
```
sbatch -N numJobs myScript
```

and restore with 
```
sbatch -N numJobs slurm_rstr.job
```


#Files 

##Serial Code

```
#more counter.c 
/* C Example */
#include <stdio.h>

int main (argc, argv)
     int argc;
     char *argv[];
{
  printf( "Hello world\n");

  int i = 0;

  for (i = 0; i < 50; i++) {
	printf("this is iteration %d\n", i);
	sleep(1);
  }

  printf( "Goodbye world\n");

  return 0;
}

```

```
# counter_script.sh 
#!/bin/sh 
/home/slurm/counter

```


##MPI Code

```
#more helloWorldMPI.c 
/* C Example */
#include <stdio.h>
#include <mpi.h>

int main (argc, argv)
     int argc;
     char *argv[];
{
  int rank, size, namelen;

  MPI_Init (&argc, &argv);  /* starts MPI */
  MPI_Comm_rank (MPI_COMM_WORLD, &rank);    /* get current process id */
  MPI_Comm_size (MPI_COMM_WORLD, &size);    /* get number of processes */

  char   processor_name[MPI_MAX_PROCESSOR_NAME];
  MPI_Get_processor_name(processor_name,&namelen);

  fprintf(stdout,"Process %d of %d is on %s\n",
      rank, size, processor_name);


  printf( "Hello world from process %d of %d\n", rank, size );

  int i = 0;
  for (i = 0; i < 50; i++) {
	MPI_Get_processor_name(processor_name,&namelen);
  	MPI_Comm_rank (MPI_COMM_WORLD, &rank);    /* get current process id */
  	MPI_Comm_size (MPI_COMM_WORLD, &size);    /* get number of processes */

	MPI_Get_processor_name(processor_name,&namelen);
	printf("this is iteration %d on process %d of host %s\n", i, rank, processor_name);
	sleep(1);
  }

  printf( "Goodbye world from process %d of %d\n", rank, size );

  MPI_Finalize();
  return 0;
}



```
Compiled with
```
mpicc helloWorldMPI.c -o helloWorldMPI
```

```
# more helloWorldMPI.sh 
#!/bin/sh
mpirun ./helloWorldMPI
```


#Preliminary tests

##MPICH 

```
mpiexec -n 2 -f machinefile ./helloWorldMPI
```

##DMTCP in local machine

###Serial app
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

###Parallel app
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


##SRUN 
###Serial APP 
Command
```
srun ./counter
```

Output text
```
Hello world
this is iteration 0
(...)
this is iteration 49
Goodbye world
```

Output files:

None

Errors:

none

###MPI app

Command
```
srun -n 2 ./helloWorldMPI
```


#Srun + Checkpoint for serial APPs

##Execute 

###Local coordinator at Slurm Master
Command
```
#run
srun dmtcp_launch -h slurm-master -p 7779  --ckptdir /home/slurm/slurmFiles  /home/slurm/counter
```

###Coordinator on remote host
Command: same, but no "-h slurm-master" flag

```
#run
srun dmtcp_launch -p 7779  --ckptdir /home/slurm/slurmFiles  /home/slurm/counter
```

##Checkpoint & Kill
Note that this has to be made on the host where the coordinator is running 


Output text:

Nothing

Output files:

```
#where dmtcp_lauch was executed
dmtcp_restart_script_5e6cf1fdf038fb26-43000-55d5e547.sh # or similar, ID changes
dmtcp_restart_script.sh

#in the specified path
slurmFiles/

```

Errors:

none


###Local coordinator at Slurm Master
Command
```
#checkpoint
press "c" at the coordinator

#kill
press "k" at the coordinator

```
###Coordinator on remote host
Command
```
#checkpoint
dmtcp_command c  #Checkpoint all nodes

#kill
dmtcp_command k  #kill all nodes

```

## Restart

### Without slurm
Just execute the script. it DOES NOT appear on Slurm. LOCAL EXECUTION

Command:
```
sh ./dmtcp_restart_script.sh
```

Files, error, output:

None

### With slurm
Execute with Slurm. Just like any other srun. It DOES appear in squeue commands and so. 

Command:
```
srun sh ./dmtcp_restart_script.sh
```

Files, error, output:

None



#Srun + Checkpoint for MPI APPs


##Execute 

###Local coordinator at Slurm Master

Command
```
#run
 srun -N 2 dmtcp_launch -h slurm-master -p 7779   --ckptdir /home/slurm/slurmFiles  /home/slurm/helloWorldMPI
```

###Coordinator on remote host

Here we employ a Mutex. The first task starts the coordinator while the rest wait, and then they all join the coordinator. 

Command
```
 srun -n 2 sh /home/slurm/semaphore.sh /home/slurm/helloWorldMPI
```


##Checkpoint & Kill

Identical than Serial files, previous version

##Restart
THIS IS UNDER DEVELOPMENT

###Without slurm
Just execute the script. it DOES NOT appear on Slurm. REMOTE EXECUTION

- It doesn't care about Slurm. Does not check that the node is empty. Does not reallocale in different nodes. 

Command:
```
 sh dmtcp_restart_script.sh
```

error, output:

```
dmtcp_restart_script.sh: line 30: nslookup: command not found
which: no ifconfig in (/home/mpich3/bin:/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/home/slurm/.local/bin:/home/slurm/bin)
dmtcp_restart_script.sh: line 43: /sbin/ifconfig: No such file or directory
dmtcp_restart_script.sh: line 30: nslookup: command not found
which: no ifconfig in (/home/mpich3/bin:/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/home/slurm/.local/bin:/home/slurm/bin)
dmtcp_restart_script.sh: line 43: /sbin/ifconfig: No such file or directory
this is iteration 3 on process 0 of host slurm-compute3
this is iteration 3 on process 1 of host slurm-compute4
(...)
this is iteration 9 on process 1 of host slurm-compute4
this is iteration 9 on process 0 of host slurm-compute3
Goodbye world from process 0 of 2
[cli_0]: write_line error; fd=10 buf=:cmd=finalize
:
system msg for write_line failure : Bad file descriptor
Fatal error in MPI_Finalize: Other MPI error, error stack:
MPI_Finalize(313).....: MPI_Finalize failed
MPI_Finalize(237).....: 
MPID_Finalize(131)....: 
MPIDI_PG_Finalize(106): PMI_Finalize failed, error -1
Goodbye world from process 1 of 2
[cli_1]: write_line error; fd=10 buf=:cmd=finalize
:
system msg for write_line failure : Bad file descriptor
Fatal error in MPI_Finalize: Other MPI error, error stack:
MPI_Finalize(313).....: MPI_Finalize failed
MPI_Finalize(237).....: 
MPID_Finalize(131)....: 
MPIDI_PG_Finalize(106): PMI_Finalize failed, error -1
```

###With Slurm

I don't know :((((

---
---
---
---

#OLD STUfF, MAYBE USEFUL


##Current status on restart parallel threads

Restart:
```
srun -n 2   dmtcp_restart_script.sh 
```

Result:

- It is neccesary to modify the script and add "source coordinator_file". If not, nothing happens

-If coordinator IS running on the expected node:
    - connect to coordinator
    - start 2 tasks per node. 
    - MPI crashes at the end of execution

-If coordinator IS NOT running
    - It does not start, connect or anything, just crashes with no error



##Serial app, remote machine. DMTCP scripts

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
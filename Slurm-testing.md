This is the page for Slurm testing

###Manual tests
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


#####MPI
```c
/* C Example */
#include <stdio.h>
#include <mpi.h>

int main (argc, argv)
     int argc;
     char *argv[];
{
  int rank, size, namelen;

  MPI_Init (&argc, &argv);	/* starts MPI */
  MPI_Comm_rank (MPI_COMM_WORLD, &rank);	/* get current process id */
  MPI_Comm_size (MPI_COMM_WORLD, &size);	/* get number of processes */

  char   processor_name[MPI_MAX_PROCESSOR_NAME];
  MPI_Get_processor_name(processor_name,&namelen);

  fprintf(stdout,"Process %d of %d is on %s\n",
      rank, size, processor_name);


  printf( "Hello world from process %d of %d\n", rank, size );
  sleep(30 * (rank + 1) );
  printf( "Goodbye world from process %d of %d\n", rank, size );

  MPI_Finalize();
  return 0;
}
```

Test script:
```
#SCRIPT
#!/bin/sh
mpirun ./helloWorldMPI
```

Machinefile (file that indicates MPI the names of computing nodes to employ. Not requred when executing MPI tasks with slurm)
```
$more machinefile 
slurm-compute1
slurm-compute2
slurm-compute3
```


Tests:
```
#compilation
mpicc helloWorldMPI.c -o helloWorldMPI 

#MPI on a single machine. Helps to check for configurations and so
 mpiexec -n 3 ./helloWorldMPI


#MPI on multiple machines. Their names and priority are as stabished in "machinefile" file
 mpiexec -n 3 -f machinefile ./helloWorldMPI


#submission with slurm trhough srun for an inmediate execution. Note that we employ application name here
srun -n 3 helloWorldMPI 

# Submission with slurm through queue system. Note that we employ the script here. This is because sbatch does not support direct commands, just scripts
sbatch -N 3 mpi_script.sh 
```




#####BLCR test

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

###Automatic



#####SLURM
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

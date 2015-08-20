#Files I'm using:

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
  for (i = 0; i < 100; i++) {
	MPI_Get_processor_name(processor_name,&namelen);
	printf("this is iteration %d on process %d of host %s\n", i, rank, processor_name);
	sleep(1);
  }

  printf( "Goodbye world from process %d of %d\n", rank, size );

  MPI_Finalize();
  return 0;
}


```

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



#Tests

##Srun Serial files


### No checkpoint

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


### With checkpoint

#### Single coordinator at slurm-master

####Execute 

Command
```
#run
srun dmtcp_launch -h slurm-master -p 7779  --ckptdir /home/slurm/slurmFiles  /home/slurm/counter
```

####Checkpoint & Kill

Command
```
#checkpoint, option 1
press "c" at the coordinator

#checkpoint, option 2
dmtcp_command c  #Checkpoint all nodes

#kill, option 1
press "k" at the coordinator

#kill, option 2
dmtcp_command k  #kill all nodes

#kill, option 3
Just cancel job
```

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

#### Restart

#####Option 1: with slurm
Execute with Slurm. Just like any other srun. It DOES appear in squeue commands and so. 

Command:
```
srun sh ./dmtcp_restart_script.sh
```

Files, error, output:

None

#####Option 2: without slurm
Just execute the script. it DOES NOT appear on Slurm. LOCAL EXECUTION

Command:
```
sh ./dmtcp_restart_script.sh
```

Files, error, output:

None

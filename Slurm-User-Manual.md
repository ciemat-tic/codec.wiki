This is the basic documentation on how to use Slurm. This is not an official documentation or anything serious, just some quick notes to get you started.

Note that you submit scripts to Slurm, not executables.


# FILES

Files employed for this test. This includes the script to execute it on Slurm and instructions on compilation. 

## serial

File
```
-bash-4.2$ more helloWorld.c
/* C Example */
#include <stdio.h>

int main (argc, argv)
     int argc;
     char *argv[];
{

  printf( "Hello world\n");

  int i = 0;
  for (i = 0; i < 10; i++){
	sleep(1);
	printf("%d\n",i);
	}

  printf( "Goodbye world\n");

  return 0;
}

```

submission script
```
-bash-4.2$ more helloWorld.sh
#!/bin/sh

echo "INITDATE=`date +%s`"

./helloWorld

echo "ENDDATE=`date +%s`"
```


submission script LONG
```
-bash-4.2$ more helloWorldLong.sh
#!/bin/sh
echo "INITDATE=`date +%s`"

sleep 300
echo "ENDDATE=`date +%s`"
```

## MPI

File
```
/* C Example */
#include <stdio.h>
#include <mpi.h>
#include <stdlib.h>

#include <time.h>

int get_time_ms (void)
{
    struct timeval te;
    gettimeofday(&te, NULL); // get current time
    long long milliseconds = te.tv_sec*1000LL + te.tv_usec/1000; // caculate milliseconds
    return milliseconds;
}

int main (argc, argv)
     int argc;
     char *argv[];
{
  int rank, size, namelen, i;

  long long initTime, endTime, exectime;

  initTime = get_time_ms();

  MPI_Init (&argc, &argv);  /* starts MPI */
  MPI_Comm_rank (MPI_COMM_WORLD, &rank);    /* get current process id */
  MPI_Comm_size (MPI_COMM_WORLD, &size);    /* get number of processes */

  char   processor_name[MPI_MAX_PROCESSOR_NAME];
  MPI_Get_processor_name(processor_name,&namelen);

  printf( "Hello world from process %d of %d on \n", rank, size, processor_name );
  printf( "In process %d, SLURM_LOCALID=%s\n", rank, getenv("SLURM_LOCALID") );

  for (i = 0; i < 20; i++){
	sleep(1);
	printf("%d on process  %d of %d\n",i,  rank, size );
	}

  printf( "In process %d END , SLURM_LOCALID=%s\n", rank, getenv("SLURM_LOCALID") );
  printf( "Goodbye world from process %d of %d\n", rank, size );

  endTime =  get_time_ms();
  exectime= endTime - initTime;
  printf("exectime:  %lld\n", exectime);

  MPI_Finalize();

}
```
submission script
```

#!/bin/sh

echo "INITDATE=`date +%s`"

srun ./helloWorldMPI

echo "ENDDATE=`date +%s`"
```

## OpenMP

File 
```
int main (int argc, char *argv[]) {
int rank, size;

//compiled with gcc -fopenmp  helloWorldOpenMP.c -o
#pragma omp parallel private(rank, size)
 {
 rank = omp_get_thread_num();
 printf("Hello World from thread = %d\n", rank);

 if (rank == 0) 
 {
  size = omp_get_num_threads();
 printf("Number of threads = %d\n", size);
 }
 
  int i = 0;
  for (i = 0; i < 20; i++){
	sleep(1);
	printf("%d on thread %d of %d\n",i, rank, size);
	}
  printf( "Goodbye world from process %d of %d\n", rank, size );
 } 
}

```

Submission script
```
#!/bin/sh
export OMP_NUM_THREADS=2

srun ./helloWorldOpenMP
```


## Hybrid MPI+OpenMP

File 
```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sched.h>
#include <mpi.h>
#include <omp.h>

int main (int argc, char** argv){
    int rank, size;
    MPI_Init (&argc, &argv);
    MPI_Comm_rank (MPI_COMM_WORLD, &rank);
    MPI_Comm_size (MPI_COMM_WORLD, &size);
    int nthreads, tid;
    #pragma omp parallel private(tid)
    {
        tid = omp_get_thread_num();
        nthreads = omp_get_num_threads();
        printf("Hello world from OpenMP thread %d/%d on MPI process %d/%d. I am running on core %d of node %s.\n", tid,nthreads,rank,size,sched_getcpu(),getenv("SLURM_NODEID"));

        int i = 0;
        for (i = 0; i < 20; i++){
      	   sleep(1);
      	    printf("%d thread %d/%d on MPI process %d/%d \n",i, tid,nthreads,rank,size);
      	   }
        printf("Goodbye world from OpenMP thread %d/%d on MPI process %d/%d. \n", tid,nthreads,rank,size);


    }
    MPI_Finalize();
    return 0;
}


```

Submission script
```
#!/bin/sh
export OMP_NUM_THREADS=2

srun ./helloWorldMPIOpenMP

```

# BATCH Vs. INTERACTIVE SESSIONS
You can submit "interactive" jobs under SLURM, which allows you to actually log in to a compute node. You can then test commands interactively, watch your code compile or run programs that require user input while the command is running, for example.

```
srun --pty -t <max time> /bin/bash
```
You can then run your commands, and logout when you're done. The interactive queue has a limit of 12 hours. 
You can request extra memory or multiple cores (up to 20) in an interactive session srun.

Note: It is not recommended to submit srun commands from within an interactive job. These commands will be executed on the same resource allocation as the interactive job. If you want to submit other jobs from within an interactive job, use sbatch commands instead. 

# Tests

- Serial 

```
sbatch helloWorld.sh
```

- MPI 
2 MPI tasks (-n flag)
```
sbatch -n 2 helloWorldMPI.sh
```
- OpenMP
number of OpenMP thread is on the script
```
sbatch helloWorldOpenMP.sh
```

- Hybrid MPI + OpenMP 
2 MPI tasks (-n flag). number of OpenMP thread is on the script

```
sbatch -n 2 helloWorldMPIOpenMP.sh
```
- Interactive

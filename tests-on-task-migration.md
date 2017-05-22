# Infrastructure

## Hardware

Right now DMTCP does NOT support Omnipath. It will probably be supported by the end of the year though. All these experiments were performed on a Infiniband cluster. 

## OS
I have successfully performed these experiments with CentOS 7. Probably many other work correctly, anyway

DMTCP does not support checkpoint/restart on heterogeneous systems. Make sure that the libraries are the same (including version) all around your cluster. In particular, double check the infiniband drivers
```
ls -l /usr/lib64/libmlx*
ls -l /usr/lib64/libibverbs.so*

```

## Software stack

This is the list of software known to support task migration. Note that it contains specific branches of each application. It will be updated, so the content here is (hopefully) always correct. 

DMTCP: https://github.com/jiajuncao/dmtcp/tree/ib-id-full-virtualization . Compiled with 
```
./configure --prefix=/home/localsoft/dmtcp --enable-infiniband-support
```


Slurm:  https://github.com/supermanue/slurm/tree/DMTCP . Compiled with 

```
sh autogen.sh
```

configure with "--with-dmtcp" flag, plus any other flag you want to use. If dmtcp executables are not in your path, then compile with "--with-dmtcp=path".
```
./configure --with-dmtcp (rest of your flags)
```

You should see something like: “checking for dmtcp installation... /dmtcp/bin” . If you see something like this, it is WRONG “configure: WARNING: unable to locate dmtcp installation”


MPI: mvapich2-2.2. Compiled manually with
```
MVAPICH2 configure:   	--prefix=/home/localsoft/mvapich2 --disable-mcast --with-slurm=/home/localsoft/slurm --with-pmi=slurm --with-pm=none -enable-fortran=all --enable-cxx --enable-timing=none --enable-debuginfo --enable-mpit-pvars=all --enable-check-compiler-flags --enable-threads=multiple --enable-weak-symbols --enable-fast-install --enable-g=dbg --enable-error-messages=all --enable-error-checking=all
```


## Slurm Configuration

in slurm.conf
```
CheckpointType=checkpoint/dmtcp   <— this is the only different thing with any other checkpoint plugin
JobCheckpointDir=/home/localsoft/slurm/checkpoint  (or wherever you want)
```

This is required with any checkpoint lib. But just to remember it…
```
mkdir /home/localsoft/slurm/checkpoint/
chmod 777  /home/localsoft/slurm/checkpoint/
```

# FILES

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

# Tests

## Serial 
1.- No DMTCP 

```
sbatch helloWorld.sh
```

2.- DMTCP. Just init
```
sbatch --with-dmtcp helloWorld.sh
```


3.- DMTCP. Checkpoint+Resume
```
sbatch --with-dmtcp helloWorld.sh
control checkpoint create 41
```

4.- DMTCP. Checkpoint + Restart. Same node. 
```
sbatch --with-dmtcp helloWorld.sh
scontrol checkpoint vacate 42
scontrol checkpoint restart  42
```

5.- DMTCP. Checkpoint + Restart. Different  node. 
```
sbatch --with-dmtcp helloWorld.sh
scontrol checkpoint vacate 43
sbatch --exclusive helloWorldLong.sh
scontrol checkpoint restart  43
```

## MPI 
1.- No DMTCP. Same node

```
sbatch -n 2 --tasks-per-node=2 helloWorldMPI.sh
```

2.- No DMTCP. Multiple nodes

```
sbatch -n 2 --tasks-per-node=1 helloWorldMPI.sh
```

3.- DMTCP. Just init. Same node
```
sbatch --with-dmtcp -n 2 --tasks-per-node=2 helloWorldMPI.sh
```

4.- DMTCP. Just init. Multiple nodes
```
sbatch --with-dmtcp -n 2 --tasks-per-node=1 helloWorldMPI.sh
```

5.- DMTCP. Checkpoint+Resume. Single node. 
```
sbatch --with-dmtcp -n 2 --tasks-per-node=2 helloWorldMPI.sh
scontrol checkpoint create 49
```

6.- DMTCP. Checkpoint+Resume. Multiple nodes. 

```
sbatch --with-dmtcp -n 2 --tasks-per-node=1 helloWorldMPI.sh
scontrol checkpoint create 50
```


7.- DMTCP. Checkpoint + Restart. Single node. Restart on the same node
```
sbatch --with-dmtcp -n 2 --tasks-per-node=2 helloWorldMPI.sh
scontrol checkpoint vacate 51
scontrol checkpoint restart  51
```

8.- DMTCP. Checkpoint + Restart. Multiple nodes. Restart on the same nodes
```
sbatch --with-dmtcp -n 2 --tasks-per-node=1 helloWorldMPI.sh
scontrol checkpoint vacate 51
scontrol checkpoint restart  51
```

9.- DMTCP. Checkpoint + Restart. Single node. Restart on a different node. 

```
sbatch --with-dmtcp -n 2 --tasks-per-node=2 helloWorldMPI.sh
scontrol checkpoint vacate 53
sbatch --exclusive helloWorldLong.sh
scontrol checkpoint restart  53

```

_**TODO**_ 10.- DMTCP. Checkpoint + Restart. Multiple nodes. Restart on a different node.

This should work but right now I do not have a cluster with enough nodes to test it...



## Preemption 

1.- Slurm Preemption mechanism.

Detailed information on preemption can be found here https://slurm.schedmd.com/preempt.html  . The following is just some notes on our tests. 

Slurm configuration to support preemption 
```
PreemptMode=REQUEUE # requeue means "checkpoint and put it back into the queue to restart whenever"
PreemptType=preempt/partition_prio

PartitionName=normal Nodes=acme[12,32] default=YES MaxTime=23:59:00 State=UP  PriorityTier=10
PartitionName=highPriority  Nodes=acme[12,32] default=no MaxTime=23:59:00 State=UP PriorityTier=100
```

Test:
```
sbatch --with-dmtcp -n 2 --tasks-per-node=1 --exclusive helloWorldMPI.sh  #The important thing here is to include "--with-dmtcp" and make it big enough to fill the whole cluster, so there are no free nodes where the job with higher priority could run

sbatch -p highPriority helloWorldLong.sh
```

important: read the section on "about preemption"



# People

- Slurm is developed by SchedMD. The best way of solving any issue with Slurm is probably the developers mailing list, which right now acts as the meeting point of the user community. 

- DMTCP is developed by the  High Performance Computing Lab of Northeastern University. The head of the group is Dr. Gene Cooperman (mail: gene "at" ccs dot neu dot edu ). The infiniband driver and most of the development required for this project has been carried out by Jiajun Cao (mail: jiajun "at" ccs dot neu dot edu ). Please contact both of them in the case of an issue with DMTCP. 

- the integration of both tools and the developments for this project have been carried out by Manuel Rodríguez Pascual (mail: manuel dot rodriguez dot pascual "at" gmail dot com). Contact him for anything related to this. 

# About preemption

Preemption on Slurm is an open discussion, and any feedback is welcome. 

Main problems:

- when preemption is configured, it is applied whenever needed. This means that all the jobs will be checkpointed if Slurm requires so. The problem is that, if the job is executed WITHOUT "--with-dmtcp", it just gets cancelled and will not restart. 

- DMTCP cannot checkpoint every job. In particular, 
  - those using GPUs cannot be saved/restored. 
  - the ones run with "srun" should not be preempted
  - same with "salloc"

- Behavior of sbatch flag "--no-requeue" is not what I expected. What happens if that the job is just cancelled, instead of checkpoint/restarted. 

- Altogether, there should be a way of specifying which jobs can and cannot be checkpointed. 

Related to this, there is a more general question. Should all jobs be checkpointed by default? When DMTCP is configured on the system, Should we...
- include the flag "--with-dmtcp" to enable checkpoint in the the jobs we want to checkpoint
- or "--without-dmtcp" to disable checkpoint in the jobs we do NOT want to checkpoint? 
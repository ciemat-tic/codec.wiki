# Software

## OS

DMTCP does not support checkpoint/restart on heterogeneous systems. Make sure that the libraries are the same (including version) all around your cluster. In particular, double check the infiniband drivers
```
ls -l /usr/lib64/libmlx*
ls -l /usr/lib64/libibverbs.so*

```

## Software stack

This is the list of software known to support task migration. Note that it contains specific branches of each software stack.

It will be updated, so the content here is (hopefully) always correct. 

Slurm:  https://github.com/supermanue/slurm/tree/DMTCP

mvapich: mvapich2-2.2. Compiled manually with
```
MVAPICH2 configure:   	--prefix=/home/localsoft/mvapich2 --disable-mcast --with-slurm=/home/localsoft/slurm --with-pmi=slurm --with-pm=none -enable-fortran=all --enable-cxx --enable-timing=none --enable-debuginfo --enable-mpit-pvars=all --enable-check-compiler-flags --enable-threads=multiple --enable-weak-symbols --enable-fast-install --enable-g=dbg --enable-error-messages=all --enable-error-checking=all
```

DMTCP: https://github.com/jiajuncao/dmtcp/tree/ib-id-full-virtualization . Compiled with 
```
./configure --prefix=/home/localsoft/dmtcp --enable-infiniband-support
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


_**FAILS**_ 9.- DMTCP. Checkpoint + Restart. Single node. Restart on a different node. 

Error: execution does not restart.   Full error output in next section


```
sbatch --with-dmtcp -n 2 --tasks-per-node=2 helloWorldMPI.sh
scontrol checkpoint vacate 53
sbatch --exclusive helloWorldLong.sh
scontrol checkpoint restart  53

```


_**TO-DO**_ 10.- DMTCP. Checkpoint + Restart. Multiple nodes. Restart on a different node.


# ERRORS

Error from experiment 9


```
srun: spank: option "with-dmtcp" provided by both checkpoint_dmtcp.so and checkpoint_dmtcp.so
libibverbs: Warning: couldn't load driver 'mlx4': /usr/lib64/libmlx4-rdmav2.so: symbol ibv_cmd_dealloc_mw, version IBVERBS_1.1 not defined in file libibverbs.so.1 with link time reference
libibverbs: Warning: couldn't load driver 'mlx5': /usr/lib64/libmlx5-rdmav2.so: symbol ibv_cmd_dealloc_mw, version IBVERBS_1.1 not defined in file libibverbs.so.1 with link time reference
libibverbs: Warning: couldn't load driver 'mlx4': /usr/lib64/libmlx4-rdmav2.so: symbol ibv_cmd_dealloc_mw, version IBVERBS_1.1 not defined in file libibverbs.so.1 with link time reference
[40000] ibvctx.c:522 post_restart:
ibv_get_device_list() returned 0 devices.
libibverbs: Warning: couldn't load driver 'mlx5': /usr/lib64/libmlx5-rdmav2.so: symbol ibv_cmd_dealloc_mw, version IBVERBS_1.1 not defined in file libibverbs.so.1 with link time reference
Hello world from process 0 of 2 on
In process 0, SLURM_LOCALID=0
0 on process  0 of 2
1 on process  0 of 2
(output from BEFORE checkpoint)
[41000] ibvctx.c:522 post_restart:
ibv_get_device_list() returned 0 devices.
```
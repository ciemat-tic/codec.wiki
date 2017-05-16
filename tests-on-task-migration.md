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

_**FAILS**_  6.- DMTCP. Checkpoint+Resume. Multiple nodes. 

Error: crashes at the end of execution, on the finish step. Full error output in next section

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

Error from experiment 6
```
helloWorldMPI: ibvctx.c:2685: translate_qp_num: Assertion `size == sizeof(rslt)' failed.
[acme12.ciemat.es:mpi_rank_0][error_sighandler] Caught error: Aborted (signal 6)
helloWorldMPI: ibvctx.c:2685: translate_qp_num: Assertion `size == sizeof(rslt)' failed.
[acme32.ciemat.es:mpi_rank_1][error_sighandler] Caught error: Aborted (signal 6)
[acme12.ciemat.es:mpi_rank_0][print_backtrace]   0: /home/localsoft/mvapich2/lib/libmpi.so.12(print_backtrace+0x1c) [0x2abebc35029c]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]   1: /home/localsoft/mvapich2/lib/libmpi.so.12(error_sighandler+0x59) [0x2abebc350399]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]   2: /usr/lib64/libc.so.6(+0x35250) [0x2abebc6c4250]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]   3: /usr/lib64/libc.so.6(gsignal+0x37) [0x2abebc6c41d7]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]   4: /usr/lib64/libc.so.6(abort+0x148) [0x2abebc6c58c8]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]   5: /usr/lib64/libc.so.6(+0x2e146) [0x2abebc6bd146]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]   6: /usr/lib64/libc.so.6(+0x2e1f2) [0x2abebc6bd1f2]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]   7: /home/localsoft/dmtcp/lib/dmtcp/libdmtcp_infiniband.so(translate_qp_num+0x131) [0x2abebaa914c1]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]   8: /home/localsoft/dmtcp/lib/dmtcp/libdmtcp_infiniband.so(update_ud_send+0x1c) [0x2abebaa9153c]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]   9: /home/localsoft/dmtcp/lib/dmtcp/libdmtcp_infiniband.so(_post_send+0x8a) [0x2abebaa915ea]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  10: /home/localsoft/mvapich2/lib/libmpi.so.12(+0x350793) [0x2abebc343793]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  11: /home/localsoft/mvapich2/lib/libmpi.so.12(+0x350eda) [0x2abebc343eda]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  12: /home/localsoft/mvapich2/lib/libmpi.so.12(+0x351459) [0x2abebc344459]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]   0: /home/localsoft/mvapich2/lib/libmpi.so.12(print_backtrace+0x1c) [0x2aec0526629c]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]   1: /home/localsoft/mvapich2/lib/libmpi.so.12(error_sighandler+0x59) [0x2aec05266399]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]   2: /usr/lib64/libc.so.6(+0x35670) [0x2aec055da670]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]   3: /usr/lib64/libc.so.6(gsignal+0x37) [0x2aec055da5f7]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]   4: /usr/lib64/libc.so.6(abort+0x148) [0x2aec055dbce8]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]   5: /usr/lib64/libc.so.6(+0x2e566) [0x2aec055d3566]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]   6: /usr/lib64/libc.so.6(+0x2e612) [0x2aec055d3612]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]   7: /home/localsoft/dmtcp/lib/dmtcp/libdmtcp_infiniband.so(translate_qp_num+0x131) [0x2aec039a74c1]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]   8: /home/localsoft/dmtcp/lib/dmtcp/libdmtcp_infiniban[acme12.ciemat.es:mpi_rank_0][print_backtrace]  13: /home/localsoft/mvapich2/lib/libmpi.so.12(MPIDI_CH3I_CM_Connect+0x16c) [0x2abebc346dcc]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  14: /home/localsoft/mvapich2/lib/libmpi.so.12(MPIDI_CH3_iSend+0x193) [0x2abebc30a143]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  15: /home/localsoft/mvapich2/lib/libmpi.so.12(MPID_Isend+0x481) [0x2abebc300601]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  16: /home/localsoft/mvapich2/lib/libmpi.so.12(MPIC_Sendrecv+0x127) [0x2abebc2b55f7]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  17: /home/localsoft/mvapich2/lib/libmpi.so.12(+0xc365c) [0x2abebc0b665c]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  18: /home/localsoft/mvapich2/lib/libmpi.so.12(MPIR_Barrier_intra_MV2+0x41) [0x2abebc0b67a1]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  19: /home/localsoft/mvapich2/lib/libmpi.so.12(MPIR_Barrier_MV2+0x9) [0x2abebc0b6969]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  20: /home/localsoft/mvapich2/lib/libmpi.so.12(Md.so(update_ud_send+0x1c) [0x2aec039a753c]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]   9: /home/localsoft/dmtcp/lib/dmtcp/libdmtcp_infiniband.so(_post_send+0x8a) [0x2aec039a75ea]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  10: /home/localsoft/mvapich2/lib/libmpi.so.12(+0x350793) [0x2aec05259793]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  11: /home/localsoft/mvapich2/lib/libmpi.so.12(+0x350eda) [0x2aec05259eda]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  12: /home/localsoft/mvapich2/lib/libmpi.so.12(+0x351459) [0x2aec0525a459]
PIR_Barrier_impl+0x1f) [0x2abebc05e56f]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  21: /home/localsoft/mvapich2/lib/libmpi.so.12(PMPI_Finalize+0x13c) [0x2abebc27ecfc]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  22: ./helloWorldMPI() [0x400ae7]
[acme12.ciemat.es:mpi_rank_0][print_backtrace]  23: /usr/lib64/libc.so.6(__libc_start_main+0xf5) [0x2abebc6b0b35]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  13: /home/localsoft/mvapich2/lib/libmpi.so.12(MPIDI_CH3I_CM_Connect+0x16c) [0x2aec0525cdcc]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  14: /home/localsoft/mvapich2/lib/libmpi.so.12(MPIDI_CH3_iSend+0x193) [0x2aec05220143]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  15: /home/localsoft/mvapich2/lib/libmpi.so.12(MPID_Isend+0x481) [0x2aec05216601]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  16: /home/localsoft/mvapich2/lib/libmpi.so.12(MPIC_Sendrecv+0x127) [0x2aec051cb5f7]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  17: /home/localsoft/mvapich2/lib/libmpi.so.12(+0xc365c) [0x2aec04fcc65c]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  18: /home/localsoft/mvapich2/lib/libmpi.so.12(MPIR_Barrier_intra_MV2+0x41) [0x2aec04fcc7a1]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  19: /home/localsoft/mvapich2/lib/libmpi.so.12(MPIR_Barrier_MV2+0x9) [0x2aec04fcc969]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  20: /home/localsoft/mvapich2/lib/libmpi.so.12(M[acme12.ciemat.es:mpi_rank_0][print_backtrace]  24: ./helloWorldMPI() [0x400869]
PIR_Barrier_impl+0x1f) [0x2aec04f7456f]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  21: /home/localsoft/mvapich2/lib/libmpi.so.12(PMPI_Finalize+0x13c) [0x2aec05194cfc]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  22: ./helloWorldMPI() [0x400ae7]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  23: /usr/lib64/libc.so.6(__libc_start_main+0xf5) [0x2aec055c6b15]
[acme32.ciemat.es:mpi_rank_1][print_backtrace]  24: ./helloWorldMPI() [0x400869]
```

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
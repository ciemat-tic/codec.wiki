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


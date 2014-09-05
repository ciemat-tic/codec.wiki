**TODO** list of future objectives


#Stuff that will be required at some moment

###Introdudction to openMPI

**TODO**

There are some recommended videos, watch them


###Compiling openMPI

- Obtain source. Read the GIT section for reference.

- Needed dependences
    official info: http://www.open-mpi.org/svn/building.php
    in my case: sudo yum install m4 autoconf automake libtool flex libtool-ltdl-devel libtool-ltdl

- Compile
```bash
./autogen.pl
./configure –prefix=$HOME/openmpi-install
make
make install
```

###Testing your code

There is a great package called **MTT-MPI TESTING TOOL** devoted to perform automatic tests, so you can check that you didn't break anything. It is straightforward to use.

- Install
```bash
git clone http://github.com/open-mpi/mtt
```

**TO DO**
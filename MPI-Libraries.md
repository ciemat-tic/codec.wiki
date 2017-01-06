NOTE: We are currently using MVAPICH2.2

#MVPICH
It's quite tricky!

we want to have it integrated with slurm. This means that commands like "mpiexec" do NOT exist. Instead, mvapich uses slurm internal engine to execute mpi tasks. They have to be executed like "srun -n 2 myTask". But all this is documented here.

##Compilation

You need to have $LID_LIBRARY_PATH with slurm libs.
```
echo $LD_LIBRARY_PATH
/mvapich2/lib:/mvapich2/libexec:/mvapich2/include:/dmtcp/lib:/slurm/lib:/slurm/include:
```

A couple of required libs:
```
yum install libibverbs-devel gcc-gfortran byacc

```

Command is:
```
 $ ./configure --prefix=/mvapich2 --disable-mcast --with-slurm=/slurm --with-pmi=slurm --with-pm=none -enable-fortran=all --enable-cxx --enable-timing=none --enable-debuginfo --enable-mpit-pvars=all --enable-check-compiler-flags --enable-threads=multiple --enable-weak-symbols --enable-fast-install --enable-g=dbg --enable-error-messages=all --enable-error-checking=all

make 

make install
```

##testing
#MPICH

This is the MPI library.

The easier solution is to install the library on a shared disk that can be read by all the cluster nodes. This way only one installation is required and version/config issues dissapear.

NOTE: MPICH2 is present in yum for CentOS. It is however an older version, so I prefer to download the source code and install it from scratch

Required software
```bash 
yum install gcc-gfortran  gcc-c++
```

Download from [MPICH HOME PAGE](http://www.mpich.org/downloads/)

Installation. Remember that this is only required in the master node of the cluster, as will be exported via NFS to the working nodes. 

```bash
 tar -xzvf mpich-*

#create folder where everything will be installed, plus a tmp folder
mkdir /home/mpich3
mkdir /tmp/mpich3
cd /tmp/mpich3

#install
(source code)/mpich-3.1.3/configure --prefix=/home/mpich3/
make
make install

#update PATH so it can be used
export PATH=/home/mpich3/bin:$PATH
vi /etc/profile
(copy the same export here)
(repeat these last steps in the computing nodes, so they can access the library too)
```

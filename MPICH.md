NOTE: This has been replaced by mvapich 2.2. This page is not useful anymore

#####MPICH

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

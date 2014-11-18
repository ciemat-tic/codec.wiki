
#####MPICH

This is the checkpointing library.

What I have found easier is to install everything in a shared disk, so only one installation is required.

NOTE: MPICH2 is present in yum for CentOS. It is however an older version, so I prefer to download the source code and install it from scratch

Required software
```bash 
yum install gcc-gfortran  gcc-c++
```

Download from [MPICH HOME PAGE](http://www.mpich.org/downloads/)

Install. As said, this is only required in the master, as will be exported via NFS to the rest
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

```
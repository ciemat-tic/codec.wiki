Here the first objective is described

The goal of this objective is to build the testbed for the development of the project.


##Tools employed

[KVM]() Virtualization.

[OpenNebula](http://opennebula.org/) Virtual Machine orchestrator

[Slurm](http://slurm.schedmd.com/) workload manager

[MPICH] (http://www.mpich.org/) MPI library

A checkpointing library. The election of the most suitable one has not been performed yet.


###Installation and configuration of the default environment

#### CentOS

* Install it (no big deal)

* Install [EPEL](https://fedoraproject.org/wiki/EPEL/es) repository, a set of useful resources out of the official repo
```bash
#this should work
 yum install epel-release
```

#### KVM Virtual Machines

Apparently easier to install and employ that Xen. Great integration with CentOS


* Install KVM
```bash
yum install kvm kmod-kvm
```


##### Configuration
Configure network to grant internet access to VMs.
(this is how it is done with CentOS + KVM, probably similar with different platforms)

* obtain host IP with ipconfig -> virbr0
* Set this ip in the VMs
```bash 
# more /etc/resolv.conf 
search ciemat.es
nameserver 192.168.122.1 
```

Disable SElinux
```bash
vi /etc/sysconfig/selinux
SELINUX=disabled
```

##### Test

This is not necessary if things work correctly. Documentation will remain here just in case that manually creating and managing VMs is required for debugging purposes.

* Install QEMU, a set of commands for an easy management
```bash
yum install  qemu
```

* Create VM
```bash
#Create virtual hard disk disk. Up to 10 GB
qemu-img create -f qcow2 vdisk.img 10G 

#Install "Descargas/CentOS-7.0-1406-x86_64-Minimal.iso" in that hard disk, assigning 512 MB RAM. 
qemu-system-x86_64 -hda vdisk.img -cdrom Descargas/CentOS-7.0-1406-x86_64-Minimal.iso -m 512 -boot d
```

* Start VM
```bash
qemu-system-x86_64 vdisk.img 
```

####OpenNebula

This is on an independent page, [OpenNebula](Open-Nebula)

####Slurm cluster

#####Installation & Configuration:

This installation guide includes installation and configuration on all the required software (e.g. MPI, checkpointing)

This is on an independent page, [Slurm-cluster](Slurm-cluster)

######Links: 
* Official web: http://slurm.schedmd.com/
* Documentation: https://computing.llnl.gov/linux/slurm/documentation.html
* Pretty useless presentation, *Overview of a virtual cluster using OpenNebula and SLURM* . May be of interest though: https://portal.futuregrid.org/sites/default/files/one-slurm.pdf

### MPI

This is on an independent page, [MPICH](MPICH)

### Fault tolerance

This is on an independent page, [Checkpointing-Libraries] (Checkpointing-Libraries), although there is still no decision taken on the library to be employed on the project.

(this is not needed, just some interesting info I found some time ago)

[Google data](http://googleresearch.blogspot.com.es/2011/11/more-google-cluster-data.html)
* Recently, we released a larger dataset. It covers a longer period of time (29 days) for a larger cell (about 11k machines) and includes significantly more information, including:

* The original resource requests, to permit scheduling experiments
    * request constraints and machine attriibutes
    * machine availability and failure events
    * some of the reasons for task exits
    * (obfuscated) job and job-submitter names, to help identify repeated or related jobs
    * more types of usage information
    * CPI (cycles per instruction) and memory traffic for some of the machines

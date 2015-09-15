Here, the installation and configuration of the required software stack for CODEC project is described.

IMPORTANT: In order to correctly configure evrything, it must be followed in strict order. This wiki assumes that you are configuring everything in a particular order, and altering it will make documentation unusable. 


##Tools employed

These are the required tools. Installation and configuration is described further in this wiki. 

[KVM]() Virtualization.

[OpenNebula](http://opennebula.org/) Virtual Machine orchestrator

[Slurm](http://slurm.schedmd.com/) workload manager

[MPICH] (http://www.mpich.org/) MPI library

[DMTCP] (http://dmtcp.sourceforge.net/) checkpoint library


##Installation and configuration of the default environment

### CentOS

* Install it. Steps depends on your system. Look for information elsewhere. 

* Install [EPEL](https://fedoraproject.org/wiki/EPEL/es) repository, a set of useful resources out of the official repo
```bash
 yum install epel-release
```

### KVM Virtual Machines


* Install KVM
```bash
yum install kvm 
```

* Disable SElinux
```bash
vi /etc/sysconfig/selinux
SELINUX=disabled
```

Rest of configuration is described in OpenNebula wiki page, as it must be performed later on

###OpenNebula

This is on an independent page, [OpenNebula](Open-Nebula)

###Slurm cluster

the objective is to have a complete Slurm cluster running over virtual machines on your local workstation. 

This installation guide includes installation and configuration on all the required software (e.g. MPI, checkpointing). It is on an independent page, [Slurm-cluster](Slurm-cluster)


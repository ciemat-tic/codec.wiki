####Slurm - single machine

This is an advanced guide. it described how to install a full Slurm cluster (master + computing elements) in a single node.

It is in fact very easy. 

First, follow the instructions of a standard slurm installation. Obvioulsy, both the instructions for master and computing element.

EXCEPT

compiliation (./configure) with flag: --enable-multiple-slurmd

Then, in the slurm.conf file, 
```bash
SlurmdPidFile=/var/spool/slurm/slurmd.%n.pid   #this %n allows multiple instances in a single machine
SlurmdLogFile=/var/spool/slurm/slurmd.%n.log

# COMPUTE NODES: two "Nodename" for a single "NodeHostname". Different Port number!!!
NodeName=slurm-master1 NodeHostname=slurm-master Port=17001 CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOWN 
NodeName=slurm-master2 NodeHostname=slurm-master Port=17002 CPUs=1 RealMemory=1 Sockets=1 CoresPerSocket=1 ThreadsPerCore=1 State=UNKNOWN

PartitionName=debug Nodes=slurm-master[1-2], .....

```

Now, start them indicating the node name, like
```bash
slurmd -N slurm-master1
slurmd -N slurm-master2
```

And that's pretty much everything
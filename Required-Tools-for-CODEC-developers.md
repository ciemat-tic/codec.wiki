in this page there is a list of the tools and common guidelines for CODEC development. 

###Tools

Right now, the recommended tools are

1. [GitHub](https://github.com/ciemat-tic/CODEC) for source repository

2. [Atom] (https://atom.io/) as text editor & GIT GUI

###GitHub

First, register! Don't forget to choose a photo avatar.  This will be your identification all around the project.

Then, ask to join "ciemat-tic" organization, and you'll be able to collaborate on this project.

Aaaand that's pretty much everything.

###Atom

A simple way to edit and develop code for the virtual cluster is to work in the userspace, mounting the slurm folder path with FUSE. 

* First install [Fuse sshfs] (http://fuse.sourceforge.net/sshfs.html) locally
```bash
yum install sshfs
```
To edit files at the slum-master node, mount its slurm-[version] folder 

* Create a local mount point
```bash
mkdir /mnt/tmpMount
```
* Proceed to assign the mount-point path to the slurm-master (192.168.1.15) folder
```bash 
sshfs root@192.168.1.15/slurm-[version]  /mnt/tmpMount
```
After an Atom editing session, don't forget to unmount it
```bash 
umount /mnt/tmpMount
```

  
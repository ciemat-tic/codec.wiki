##Jenkins 

This is the installation process to the Jenkins machine.


#####installation and Configuration

As a first step, the guide to SLURM must be followed, installing everything BUT Slurm. This way, Jenkins can install Slurm from our repository and test the development process.

It requires a cluster, just as described in slurm. in this case, they are called jenkins-master and jenkins-compute. IPs are 12/13 for the master and 131/141 for the computing nodes. 

Required library
```bash
yum install java-1.7.0-openjdk java-1.7.0-openjdk-devel
```

And version control stuff
```bash
yum install git
```

Install with 
```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
sudo yum install jenkins
```

Configuration file is 
```bash
more /etc/sysconfig/jenkins
```

Start with
```bash
sudo service jenkins start/stop/restart
```

And you can access Jenkins at <IP>:8080

Now, as Slurm will require to have the same users in all machines, 
```bash
more /etc/passwd
# see jenkins user ID
ssh jenkins-compute1
useradd  -u 498 -m jenkins
```

Create a test directory where Jenkins has file permissions
```bash
mkdir /home/tests
chmod 777 /home/tests/
```

Plugins:
* GIThub plugin for Jenkins, so it can download the code automatically
* "Test in progress" plugin, so it displays unity tests


####Projects

Now, this are tests:

I want to automatize existing SLURM tests with Jenkins. To do so,

Configure project:

-Source: https://github.com/ciemat-tic/slurm.git

- Accion despues de ejecutar: ejecutar linea de comandos (shell)
```bash



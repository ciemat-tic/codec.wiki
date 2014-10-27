##Jenkins 

Add some introduction here

#####installation and Configuration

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

Now, this are tests:

I want to automatize existing SLURM tests with Jenkins. To do so,

* Check for source code in SLURM web. I see that source is in a GIT repository, http://www.schedmd.com/#repos --> git clone git://github.com/SchedMD/slurm.git

* Install GIT plugin for Jenkins, so it can download the code automatically


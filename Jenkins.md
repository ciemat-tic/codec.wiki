##Jenkins 

Add some introduction here

#####installation and Configuration

#requred library
```bash
yum install java-1.7.0-openjdk java-1.7.0-openjdk-devel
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



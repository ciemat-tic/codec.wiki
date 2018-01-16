## Vm configuration
- passwordless ssh

- network

- bla bla bla

## Gitlab

Fuente: https://about.gitlab.com/installation/#centos-7 

Esto en teoria es copiar y pegar

```
 yum install -y curl policycoreutils-python openssh-server
systemctl enable sshd
systemctl start sshd
 firewall-cmd --permanent --add-service=http
 systemctl reload firewalld
yum install postfix
systemctl enable postfix
systemctl start postfix
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.rpm.sh | sudo bash

##OJO, PONER EL NOMBRE QUE VA A TENER (aunque no se para que sirve)
EXTERNAL_URL="http://gitlab.example.com" yum install -y gitlab-ee
yum update -y
gitlab-ctl reconfigure
```

Info: 
- usuario: root
- pass: manuelroot (en mi maquina virtual

Start/stop:
- (starts automatically on init)
- gitlab-ctl start
- gitlab-ctl stop
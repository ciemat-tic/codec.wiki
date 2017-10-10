Modify config files
```
#vi /etc/ssh/sshd_config
X11Forwarding yes
X11UseLocalhost no
```

Install packages
```
yum install gedit
yum install xauth

service sshd reload
```

Random stuff
```
touch /root /.Xauthority #or any other user
```

Test
```
gedit Hi
```
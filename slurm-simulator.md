###AS ROOT

```
   16  yum install epel-release
    3  vi /etc/yum.repos.d/mariadb.repo  <--- meter la info del repo, esta x ahí (en esta wiki en la sección de slurm cluster x ejemplo)
    4  yum update
    1  yum install wget
    5  yum install MariaDB-client MariaDB-common MariaDB-devel MariaDB-server MariaDB-shared
    6  yum install gcc  gcc-c++
    7  chkconfig mysql on
    9  mysqld_safe
   12  yum install hwloc-devel
   14  yum install bzip2
   17  yum install glibc-devel
   18  yum install gtk3-devel
   19  yum install openssl-libs
   20  yum install openssl-devel
   21  visudo  <--- meter a tester como sudo
   26  passwd tester  <--- poner "tester" de password
   28  yum install gtk2-devel
   29  yum install ncurses
```

mysql: create slurm user, set password

```
mysql
	mysql> create user 'slurm'@'localhost' identified by 'ihatelsf'
	mysql> grant all privileges on *.* to 'slurm'@'localhost' with grant option

```


####As user tester


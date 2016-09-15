Proceso para instalar herramientas molonas de monitorización del cluster.

Documentación original:
http://giovannitorres.me/graphing-sdiag-with-graphite.html



1.- Instalar Vagrant

Vagrant es una cosa que incluye virtualización (VMWare) y configuración automática de las máquinas. O sea que te crea un entorno como quieres con con solo click. 

Me explico fatal pero ellos no, asín que mejor que leer mi explicación, leer su documentación

https://www.vagrantup.com/downloads.html
```
rpm -ivh https://releases.hashicorp.com/vagrant/1.8.4/vagrant_1.8.4_x86_64.rpm
```
2.- Instalar virtual box

He seguido la guía de https://wiki.centos.org/HowTos/Virtualization/VirtualBox

-instalar repositorio
```
cd /yum/repos.d
weg http://download.virtualbox.org/virtualbox/rpm/rhel/virtualbox.repo
```

-actualizar el sistema. Es importante xq virtualbox necesita la ultima versión de librerías
```
yum update -y
yum install gcc make patch  dkms qt libgomp
yum install kernel-headers kernel-devel fontforge binutils glibc-headers glibc-devel
```

-meterse en /usr/src, ver dónde está el kernel que estamos utilizando y exportarlo con esta variable. Esta info la usa virtualbox para configurarse

```
uname -r # (ver el kernel)
export KERN_DIR=/usr/src/kernels/2.6.32-504.3.3.el6.x86_64
```
-instalar virtualbox
```
yum install VirtualBox-5.0
```
-hacer que se instale
```
 /sbin/rcvboxdrv setup
```
y con esto debería rular, pero no hay nada seguro en esta vida


3.- Instalar Graphite
http://graphiteapp.org/

Graphite es la herramienta de monitorización que vamos a usar. 

Necesita una pila de software grande. Afortunadamente se pude instalar con Vagrant del tirón.
http://graphiteapp.org/quick-start-guides/synthesize.html

```
wget https://github.com/obfuscurity/synthesize/archive/master.zip
unzip master.zip
cd synthesize-master/
vagrant plugin install vagrant-vbguest
vagrant up
open https://127.0.0.1:8443/
```

Importante:

Para meterse en la maquina de vagrant, hay que ir  a la carpeta desde la que la has creado (en mi caso, /root/synthesize-master) y hacer "vagrant ssh"

4.- Instalar X en servidor
Sirve para poder abrir el firefox en acme31 y ver lo que acabamos de instalar

```
yum install xauth
yum install firefox
vi /etc/ssh/ssh_config  -> ForwardX11 yes
service slurmctld restart
```

Abrir firefox con "firefox". El servidor está en 127.0.0.1:8443

La alternativa es acceder desde fuera sabiendo la IP de la máquina: https://172.17.29.181:8443/


5.- Para conectar Slurm con el servidor necesitamos instalar un wrapper que convierte la salida de Slurm en un objeto python. Para eso,

Instalar cython y alguna cosilla mas
'yum install Cython python-devel'

Bajar e instalar pyslurm. Aquí es un poco raro porque había bugs y los he corregido. Ahora mismo la cosa está como 
'
#hack
cd usr/include/python2.7/
ln -s pyconfig-64.h pyconfig.h

#build pyslurm
cd $HOME
git clone https://github.com/PySlurm/pyslurm.git
python setup.py build --slurm=/home/localsoft/slurm/
`

download script that will convert sdiag out into a python object and install it
ẁget  https://gist.github.com/giovtorres/a26bcd754bf0eaa4b4e10b8e48bdfa22
mv <script> //usr/local/libexec/slurm_sched_stats.py

#change IP to the one in vagrant machine. You can see it by logging in, and then "ifconfig"
`

Install "supervisor" to automate the script execution
`yum install -y supervisor

#create init script
echo_supervisord_conf #see if it works
echo_supervisord_conf  > /etc/supervisord.conf #install it

#add following info to /etc/supervisord.conf 
[program:slurm-sched-stats]
command=/usr/bin/python /usr/local/libexec/slurm_sched_stats.py
directory=/usr/local/libexec/
stdout_logfile=/var/log/slurm-sched-stats.log
stdout_logfile_maxbytes=1MB
stdout_logfile_backups=3
redirect_stderr=true
loglevel=warn
user=root
`



6.-  Instalar Gafrana en la máquina de vagrant. he seguido la documentación de http://docs.grafana.org/installation/debian/

`
wget https://grafanarel.s3.amazonaws.com/builds/grafana_3.1.1-1470047149_amd64.deb
sudo apt-get install -y adduser libfontconfig
sudo dpkg -i grafana_3.1.1-1470047149_amd64.deb

#start
systemctl daemon-reload
systemctl start grafana-server
systemctl status grafana-server

#start at boot
sudo systemctl enable grafana-server.service
`

Proceso para instalar herramientas molonas de monitorización del cluster.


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


2.- Instalar Graphite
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


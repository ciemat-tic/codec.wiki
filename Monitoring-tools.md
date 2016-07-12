Proceso para instalar herramientas molonas de monitorización del cluster.


1.- Instalar Vagrant

Vagrant es una cosa que incluye virtualización (VMWare) y configuración automática de las máquinas. O sea que te crea un entorno como quieres con con solo click. 

Me explico fatal pero ellos no, asín que mejor que leer mi explicación, leer su documentación

https://www.vagrantup.com/downloads.html
```
rpm -ivh https://releases.hashicorp.com/vagrant/1.8.4/vagrant_1.8.4_x86_64.rpm
```

2.- Instalar Graphite
http://graphiteapp.org/

Graphite es la herramienta de monitorización que vamos a usar. 

Necesita una pila de software grande. Afortunadamente se pude instalar con Vagrant del tirón.
http://graphiteapp.org/quick-start-guides/synthesize.html




Here the first objective is described

The goal of this objective is to build the testbed for the development of the project.


##Tools employed

[KVM](http://www.linux-kvm.org/) Virtualization

[OpenNebula](http://opennebula.org/) Virtual Machine orchestrator

[Slurm](http://slurm.schedmd.com/) workload manager


###Installation and configuration of the default environment

####KVM

Check this
https://fedoraproject.org/wiki/Getting_started_with_virtualization/es


#### Xen
Installation:

```bash
yum install xen
```

* A couple of guides I didn't follow
    * Official [Begginers Guide](http://wiki.xenproject.org/wiki/Xen_Project_Beginners_Guide)
    * Official Xen on Fedora http://wiki.xen.org/wiki/Fedora_Host_Installation

Basic Guide:
* start Xend (the mother of the lamb):  

```bash
sudo service xend start
```
* Using libvirt and the Typical Fedora Virt-Tools
    * Installing the Packages

```bash
yum install libvirt-daemon-xen python-virtinst libvirt-daemon-config-network libvirt-daemon-driver-network virt-manager virt-viewer
```

    * Virt-install is part of the Virtual Machine Manager, a RedHat sponsored project to create, install and manage virtual machines such as, for instance Xen DomUs or KVM guests. http://wiki.xen.org/wiki/DomU_Install_with_Virt-Install

```bash
yum install libvirt python-virtinst virt-install
```
    * start libvirtd
```bash
service libvirtd restart
```

    * Start virt-manager, the graphical interface that  manages everything
```bash
virt-manager
```

   * Create a new image. I have found a reliable mirror in http://ftp.cica.es/fedora/linux/releases/19/Fedora/x86_64/os/ , although more tasks have to be done 


####OpenNebula

http://docs.opennebula.org/4.8/design_and_installation/quick_starts/qs_centos_xen.html

* descarga de paquetes desde http://opennebula.org/index.php/software/software
* eliminacion del paquete de kvm opennebula-node-kvm-4.8.0-1.x86_64.rpm
* desinstalar mySQLserver para evitar conflicto de paquetes
* instalación con 
```bash
yum localinstall *rpm
/usr/share/one/install_gems
```
* Arrancar con:
```bash
service opennebula start
service opennebula-sunstone start
```

* change passwords. Sunstone password is stored in /var/lib/one/.one/one_auth . 
    * Log in with that 
    * Change password in sunstone
    * put the same one in the file
    * (there probably is a better way to do this. This one works though) 


* configuracion
```bash
onehost create localhost -i xen -v xen -n dummy  # hace que localhost sea un host con Xen
onevnet create mynetwork.one # crea red para opennebula (fichero presente en /opennebula/ de este repo )

oneimage create --name "CentOS-6.5_x86_64" \
    --path "http://appliances.c12g.com/CentOS-6.5/centos6.5.qcow2.gz" \
    --driver qcow2 \
    --datastore default #crea una imagen

onetemplate create --name "CentOS-6.5" --cpu 1 --vcpu 1 --memory 512 \
    --arch x86_64 --disk "CentOS-6.5_x86_64" --nic "private" --vnc \
    --ssh  #crea una template para esa imagen, con su memoria, CPUs y tal

EDITOR=vi onetemplate update CentOS-6.5   #edita la template, diciendo que el editor sea vi
    add  BOOTLOADER = "pygrub", to the "CPU" section

EDITOR=vi oneuser update oneadmin
   add SSH_PUBLIC_KEY="(content of cat ~/.ssh/id_dsa.pub)"

```
* Configure ssh server, so passwordless connections can be stablished between "oneadmin" and "root" at localhost.
```bash
sudo service sshd start : start ssh

#(as oneadmin) configuración passwordless ssh
cat << EOT > ~/.ssh/config
Host *
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
EOT    
chmod 600 ~/.ssh/config

```

* start VM with
```bash
 onetemplate instantiate "CentOS-6.5" --name "My Scratch VM"  
```

####Slurm

Links: 
* Official web: http://slurm.schedmd.com/
* Documentation: https://computing.llnl.gov/linux/slurm/documentation.html
* Pretty useless presentation, *Overview of a virtual cluster using OpenNebula and SLURM* . May be of interest though: https://portal.futuregrid.org/sites/default/files/one-slurm.pdf



####Checkpoint libraries to test and explore

##### Berkley Lab Checpoint Restar (BLCR) for Linux

Links:
* Official web: http://crd.lbl.gov/groups-depts/ftg/projects/current-projects/BLCR
* Integration between Xen and BLCR looks to work OK  http://i.cs.hku.hk/~clwang/papers/2013-SC13-DiSheng-Opt-task-processing-with-CR-FNL.pdf


C&P from the [Admin Guide](https://upc-bugs.lbl.gov/blcr/doc/html/BLCR_Admin_Guide.html):

BLCR has been engineered to work with a wide range of Linux kernels:
* Many major vendor distributions of Linux. Those tested historically have included SuSE, RHEL (and clones such as CentOS and Scientific Linux), Fedora, Debian and Ubuntu (and this list is NOT exhaustive).
Many "vanilla" Linux 2.6.x and 3.x.y kernels (from kernel.org) have also been tested with many glibc versions (2.2 and up).
* We believe vanilla versions 2.6.0 through 3.7.1 all work.
* BLCR uses a set of autoconf-based feature tests to probe the kernels it builds against. It is thus likely that a custom kernel based on one of the above kernel sources will work with BLCR, provided that patches applied to the kernel don't invalidate assumptions BLCR has made.
* BLCR uses assembly code to save some program state (most notably the CPU registers). This means that the BLCR kernel modules are not portable across CPU architectures "out of the box". (...)  Currently x86 and x86_64 systems are the most fully tested with BLCR.


##### DMTCP: Distributed MultiThreaded CheckPointing

Linx: http://dmtcp.sourceforge.net/

INtegration with OpenMPI?


### Fault tolerance

[Google data](http://googleresearch.blogspot.com.es/2011/11/more-google-cluster-data.html)
* Recently, we released a larger dataset. It covers a longer period of time (29 days) for a larger cell (about 11k machines) and includes significantly more information, including:

* The original resource requests, to permit scheduling experiments
    * request constraints and machine attriibutes
    * machine availability and failure events
    * some of the reasons for task exits
    * (obfuscated) job and job-submitter names, to help identify repeated or related jobs
    * more types of usage information
    * CPI (cycles per instruction) and memory traffic for some of the machines
Cosas hechas:;

bajar source de la versión 1.2.2

-Crear descripcion de la BBDD. Estando en la carpeta del source
```

ovsdb-tool create /etc/openvswitch/conf.db vswitchd/vswitch.ovsschema
```

-Arrancar servidor de BBDD
```

 ovsdb-server --remote=punix:/var/run/openvswitch/db.sock  --remote=db:Open_vSwitch,manager_options  --pidfile --detach /etc/openvswitch/conf.db
```

-Iniciar BBDD
```

ovs-vsctl --no-wait init
```


-Arrancar demonio de Open VSwitch
```

ovs-vswitchd --pidfile --detach
```


-Cargar modulos del kernel
```

 modprobe openvswitch

 lsmod | grep openvswitch
```


-Crear scripts para noseque
```
[root@vmpool016 openvswitch-1.2.2]# more /etc/ovs-ifup 
#!/bin/sh

switch='openVN-br0'
/sbin/ifconfig $1 0.0.0.0 up
ovs-vsctl add-port ${switch} $1

[root@vmpool016 openvswitch-1.2.2]# more /etc/ovs-ifdown
#!/bin/sh

switch='openVN-br0'
/sbin/ifconfig $1 0.0.0.0 down
ovs-vsctl del-port ${switch} $1

```

-Crear el bridge y asignarlo a eth0
```
ovs-vsctl add-br openVS-br0
ovs-vsctl add-port openVS-br0 eth0

```

Listar bridges segun la BBDD de OVS
```
  ovs-vsctl show
5510fc2b-8f79-4ccb-b204-baf70246ae68
    Bridge "openVS-br0"
        Port "eth0"
            Interface "eth0"
        Port "openVS-br0"
            Interface "openVS-br0"
                type: internal
    Bridge "br0"
        Port "br0"
            Interface "br0"
                type: internal
```


Listar bridges que ve el sistema
``` 
brctl show
```

Hay un error con un modulo del kernel. Es un cambio de nombre. Entonces, hay que hacerlo en un fichero de open VSwitch que carga los modulos, o da error. 
```
/usr/share/openvswitch/scripts/ovs-ctl
#reemplazar openvswitch_mod por openvswitch
```





PROBLEMA

Arrancar el open VSwitch
```
service openvswitch start
```

dice que OK, pero....

```
 ovs-dpctl show
Feb 22 21:48:55|00001|dpif_linux|ERR|Generic Netlink family 'odp_datapath' does not exist. The Open vSwitch kernel module is probably not loaded.
Feb 22 21:48:55|00002|dpif|WARN|failed to enumerate system datapaths: No such file or directory
```

Y si miramos los logs


```
more /var/log/openvswitch/ovs-vswitchd.log


Feb 22 21:48:39|00002|daemon|INFO|pid 4016 died, killed (Terminated), exiting
Feb 22 21:48:39|00001|vlog|INFO|opened log file /var/log/openvswitch/ovs-vswitchd.log
Feb 22 21:48:39|00002|reconnect|INFO|unix:/var/run/openvswitch/db.sock: connecting...
Feb 22 21:48:39|00003|reconnect|INFO|unix:/var/run/openvswitch/db.sock: connected
Feb 22 21:48:39|00004|bridge|INFO|created port br0 on bridge br0
Feb 22 21:48:39|00005|bridge|INFO|created port eth0 on bridge openVS-br0
Feb 22 21:48:39|00006|bridge|INFO|created port openVS-br0 on bridge openVS-br0
Feb 22 21:48:39|00007|dpif_linux|ERR|Generic Netlink family 'odp_datapath' does not exist. The Open vSwitch kernel module is probably 
not loaded.
Feb 22 21:48:39|00008|dpif|WARN|failed to enumerate system datapaths: No such file or directory
Feb 22 21:48:39|00009|dpif|WARN|failed to create datapath br0: No such file or directory
Feb 22 21:48:39|00010|ofproto_dpif|ERR|failed to open datapath br0: No such file or directory
Feb 22 21:48:39|00011|ofproto|ERR|failed to open datapath br0: No such file or directory
Feb 22 21:48:39|00012|bridge|ERR|failed to create bridge br0: No such file or directory
Feb 22 21:48:39|00013|bridge|INFO|destroyed port br0 on bridge br0
Feb 22 21:48:39|00014|dpif|WARN|failed to create datapath openVS-br0: No such file or directory
Feb 22 21:48:39|00015|ofproto_dpif|ERR|failed to open datapath openVS-br0: No such file or directory
Feb 22 21:48:39|00016|ofproto|ERR|failed to open datapath openVS-br0: No such file or directory
Feb 22 21:48:39|00017|bridge|ERR|failed to create bridge openVS-br0: No such file or directory
Feb 22 21:48:39|00018|bridge|INFO|destroyed port eth0 on bridge openVS-br0
Feb 22 21:48:39|00019|bridge|INFO|destroyed port openVS-br0 on bridge openVS-br0
```


Pero el módulo está cargado, como hemos visto antes con 
```
[root@vmpool016 openvswitch-1.2.2]# lsmod | grep openvswitch
openvswitch            61951  0 
vxlan                  25117  1 openvswitch
libcrc32c               1246  1 openvswitch
```

aunque el 0 ese quiere decir que no hay nada usándolo, lo cual parece un problema. Posiblemente sea por el rollo ese del nombre diferente...
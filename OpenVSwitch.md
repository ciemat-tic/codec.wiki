Cosas hechas:;

bajar source de la versión 1.2.2

-Crear descripcion de la BBDD. Estando en la carpeta del source

ovsdb-tool create /etc/openvswitch/conf.db vswitchd/vswitch.ovsschema

-Arrancar servidor de BBDD

 ovsdb-server --remote=punix:/var/run/openvswitch/db.sock  --remote=db:Open_vSwitch,manager_options  --pidfile --detach /etc/openvswitch/conf.db

-Iniciar BBDD

ovs-vsctl --no-wait init


-Arrancar demonio de Open VSwitch

ovs-vswitchd --pidfile --detach


-Cargar modulos del kernel

 modprobe openvswitch

 lsmod | grep openvswitch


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

Arrancar el open VSwitch
```
service openvswitch start
```
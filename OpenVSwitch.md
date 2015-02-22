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
ovs-vsctl add-br openVN-br0
ovs-vsctl add-port openVN-br0 eth0
```


APARENTE BUG
```
/etc/init.d/openvswitch start
Inserting openvswitch module FATAL: Module openvswitch_mod not found.
                                                           [FAILED]
```
pero el modulo se llama solo $openvswitch$
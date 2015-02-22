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


-




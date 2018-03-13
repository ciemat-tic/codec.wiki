- Guia detallada de prioridades: https://slurm.schedmd.com/priority_multifactor.html
- Guia detallada de creacion de cuentas (y un monton de cosas mas): https://slurm.schedmd.com/sacctmgr.html  

## GRUPOS: CREACION  Y PRIORIDADES
- electronica: prioridad 1000
- desarrollo: prioridad 10000

nota: la prioridad es un valor aleatorio. Se recomienda utilizar numeros altos: Slurm la multiplica luego por factores de entre 0 y 1, y así se evita problemas de comparación de números muy bajos parecidos. 

Cómo se hace esto?
```sacctmgr create account name=desarrollo fairshare=10000```

Cómo se cambia?

```sacctmgr modify account where name=desarrollo set fairshare=500```

Cómo se lista?

```sacctmgr show assoc format=cluster,account,user,qos,fairshare```

## USUARIOS: CREACION Y PRIORIDADES
- slurm: prioridad 1000
- prioridad por defecto: 1 

Cómo se hace?

```
sacctmgr create user name=slurm cluster=acme account=desarrollo fairshare=100   <- poner una prioridad
sacctmgr create user name=slurm cluster=acme account=desarrollo    <- prioridad por defecto
```

Cómo se cambia la prioridad?

```
sacctmgr  modify user where name=arce set fairshare=1
```

Cómo se cambia el grupo?

```
sacctmgr add user arce account=zh
sacctmgr modify user where user=arce set defaultaccount=zh
sacctmgr remove user arce account=electronica
```

Cómo se lista?

```
sacctmgr show assoc format=cluster,account,user,qos,fairshare
```


##  COMANDOS DE ADMINISTRACION 

- cargar una nueva configuración despues de modificar ajustes en slurm.conf

```scontrol reconfigure```

- Si el "scontrol reconfigure" te pide reinciciar el controller (según lo que hayas tocado). Esto NO mata las cosas que esten corriendo

```slurmctld```

- reiniciar todos los demonios de todo el cluster. ESTO MATA TODOS LOS TRABAJOS CORRIENDO

```sh /root/restart_slurm_everywhere.sh```


##  COMANDOS DE MONITORIZACION
Unos cuantos comandos para ver cómo va el cluster
```
sacctmgr show assoc format=cluster,account,user,qos,fairshare
sreport cluster utilization
sreport cluster AccountUtilizationByUser
sreport job sizesbyaccount
sreport user topusage Start=2017-01-01  -t percent
```

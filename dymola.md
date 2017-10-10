local installation. RPM and aux libs are in acme31.

- install app
```
yum  localinstall  dymola-2017.2-1.x86_64.rpm
```


- shared libraries. This is an ugly hack and should be avoided. 
```
mkdir /home/localsoft/dymola_aux_libs
#copy libs 
```


- app hacking to use Slurm instead of SGE
```
# more  /opt/dymola-2017FD01-x86_64/Modelica/Library/Optimization\ 2.2.2/Resources/Bin/StartSimulationWorker.sh 
#!/bin/sh
# $1: Current working directory
# $2: Number of mpi parallel processes
# $3: Full path to SimulationWorker executable
# $4: Host name of calling maschine (this is a cmd line input to SimulationWorker)
# $5: Port for socket communication (this is a cmd line input to SimulationWorker)

#cd "$1" ; qsub -pe openmpi $2 -cwd -b yes mpiexec \"$3\" $4 $5

myPath="${0%/*}"
sbatch --nodelist=acme31 -n $2 "$myPath/submissionScript.sh" "$1" "$3" $4 $5
```


```
# more  /opt/dymola-2017FD01-x86_64/Modelica/Library/Optimization\ 2.2.2/Resources/Bin/submissionScript.sh 
#!/bin/sh
set -x
# $1: Current working directory
# $2: Full path to SimulationWorker executable
# $3: Host name of calling maschine (this is a cmd line input to SimulationWorker)
# $4: Port for socket communication (this is a cmd line input to SimulationWorker)

srun --nodelist=acme31 "$2" $3 $4
```

- add config in /etc/profile
```
#DYMOLA
export OSTYPE=LINUX
export QT_XKB_CONFIG_ROOT=/usr/lib/kbd/keymaps/xkb
export LD_LIBRARY_PATH=/home/localsoft/dymola_aux_libs:$LD_LIBRARY_PATH
```
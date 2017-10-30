# Resumen

Slurm proporciona las herramientas necesarias para realizar una planificación de tareas teniendo en cuenta la memoria de manera análoga al sólo el número de cores

El presente documento explica cómo configurar y emplear Slurm de manera que:
- los nodos puedan ser compartidos entre diferentes trabajos de diferentes usuarios
- Los usuarios puedan especificar una cantidad de memoria requerida para su trabajo
- Slurm sea consciente de todo esto y haga un scheduling que minimice el número de cores sin usar de los nodos

Nota: todo esto es teórico, no lo he probado en ACME. Creo que es bastante acertado pero posiblemente haya unos cuantos pequeños errores. Es una primera toma de contacto, no una guía de instalación y configuración. 

Nota2: Lo que nosotros solemos llamar “core” Slurm lo llama CPU. Esto se aplica en los comandos escritos debajo

# Configuración
Aquí se indica cómo configurar Slurm para que tenga en consideración la memoria de los nodos y los trabajos enviados a la hora de planificar. 

## Configuración nodos:
Unos cuantos parámetros empleados a la hora de definir las características de cada nodo relacionadas con la memoria
DefMemPerCPU / DefMemPerNode
Default real memory size available per allocated CPU/Node  in megabytes

MaxMemPerCPU / MaxMemPerNode
Maximum real memory size available per allocated CPU /Node in megabytes. 

MemSpecLimit
Amount of memory, in megabytes, reserved for system use and not available for user allocations. 
Configuración scheduler

Algunos parámetros que se pueden emplear para que Slurm considere la memoria solicitada por el trabajo y la disponible a la hora de planificar/ejecutar

MemLimitEnforce
If set to "no" then Slurm will not terminate the job or the job step if they exceeds the value requested using the --mem-per-cpu option of salloc/sbatch/srun

SelectTypeParameters

The following options are supported for SelectType=select/cons_res:

(...)

CR_CPU_Memory

CPUs and memory are consumable resources. Configure the number of CPUs on each node, which may be equal to the count of cores or hyper-threads on the node depending upon the desired minimum resource allocation. The node's Boards, Sockets, CoresPerSocket and ThreadsPerCore may optionally be configured and result in job allocations which have improved locality; however doing so will prevent more than one job being from being allocated on each core.


#Envío de trabajos

Flags relacionados con la memoria  a emplear en sbatch / srun para el envío de trabajos

--mem=<size>
Specify the real memory required per node. Default value is DefMemPerNode and the maximum value is MaxMemPerNode.

--mem-per-cpu=<size[units]>
Minimum memory required per allocated CPU. Default value is DefMemPerCPU and the maximum value is MaxMemPerCPU 

--hint=<type>
Este sirve para indicar a Slurm qué debería tener en cuenta a la hora de planificar el trabajo. No es usado siempre, es sólo un “consejo”.

Bind tasks according to application hints.

(...)

memory_bound

Select settings for memory bound applications: use only one core in each socket, one thread per core.

#Siguiente nivel de complejidad  (que yo evitaría en EULER2)

Slurm tiene flags para que el mapeo de los trabajos a determinados cores considerando la memoria se haga de manera muy concreta según lo que defina el usuario. En concreto se trata de tener en cuenta el diferente tiempo de acceso con la memoria tipo NUMA (la que tendremos nosotros). Lo dejo por aquí apuntado para saber que existe

--mem_bind=[{quiet,verbose},]type

Bind tasks to memory. Used only when the task/affinity plugin is enabled and the NUMA memory functions are available.Note that the resolution of CPU and memory binding may differ on some architectures. For example, CPU binding may be performed at the level of the cores within a processor while memory binding will be performed at the level of nodes, where the definition of "nodes" may differ from system to system. By default no memory binding is performed; any task using any CPU can use any memory. This option is typically used to insure that each task is bound to the memory closest to it's assigned CPU. The use of any type other than "none" or "local" is not recommended. If you want greater control, try running a simple test code with the options "--cpu_bind=verbose,none --mem_bind=verbose,none" to determine the specific configuration.

NOTE: To have Slurm always report on the selected memory binding for all commands executed in a shell, you can enable verbose mode by setting the SLURM_MEM_BIND environment variable value to "verbose".

type=

map_mem:<list>

Bind by setting memory masks on tasks (or ranks) as specified where <list> is <numa_id_for_task_0>,<numa_id_for_task_1>,... The mapping is specified for a node and identical mapping is applied to the tasks on every node (i.e. the lowest task ID on each node is mapped to the first ID specified in the list, etc.). NUMA IDs are interpreted as decimal values unless they are preceded with '0x' in which case they interpreted as hexadecimal values. If the number of tasks (or ranks) exceeds the number of elements in this list, elements in the list will be reused as needed starting from the beginning of the list. To simplify support for large task counts, the lists may follow a map with an asterisk and repetition count For example "map_mem:0x0f*4,0xf0*4". Not supported unless the entire node is allocated to the job.

mask_mem:<list>

Bind by setting memory masks on tasks (or ranks) as specified where <list> is <numa_mask_for_task_0>,<numa_mask_for_task_1>,... The mapping is specified for a node and identical mapping is applied to the tasks on every node (i.e. the lowest task ID on each node is mapped to the first mask specified in the list, etc.). NUMA masks are always interpreted as hexadecimal values. Note that masks must be preceded with a '0x' if they don't begin with [0-9] so they are seen as numerical values. If the number of tasks (or ranks) exceeds the number of elements in this list, elements in the list will be reused as needed starting from the beginning of the list. To simplify support for large task counts, the lists may follow a mask with an asterisk and repetition count For example "mask_mem:0*4,1*4". Not supported unless the entire node is allocated to the job.

no[ne]

don't bind tasks to memory (default)

p[refer]

Prefer use of first specified NUMA node, but permit  use of other available NUMA nodes.

q[uiet]

quietly bind before task runs (default)

rank

bind by task rank (not recommended)

sort

sort free cache pages (run zonesort on Intel KNL nodes)

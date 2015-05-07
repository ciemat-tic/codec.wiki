This is a list of work to be done at some moment.

It is more or less grouped by related things. Probably each one would serve for a good article. 

- Creation of a job migration call in Slurm API
    - kind of jobs:
        - serial
        - MPI
        - Individual tasks inside MPI jobs. 
            - this is quite difficult, so probably we will have to determine when to do it in order to get support form someone (MPI implementators, for example)
    - Software stack: Slurm + MPI + Checkpoint
        - Choose MPI and checkpoint implementation
            - MPICH3 + blcr? test it
        - if Slurm + MPI + checkpoint is not working, implement it
            - talk to Slurm people to do it and get some support

- Analysis of a real supercomuputer in production: Euler 
    - Information to analyze
        - execution log
        - Error log
    - Creation of a database with the information
    - analize results & publish them
    - present the database to the scientific community

- Scheduling algorithms that employ task migration.
    - probably the best option is to modify existing ones to include this. 
    - Simulator
        - Creation of a simulator to test these scheduling algorithm
        - test BSC one http://www.bsc.es/marenostrum-support-services/services/slurm-simulator
        - Decide whether FT-sync (Elena's) is finally suitable for error simulation
            - If so, is it possible to couple it with the Slurm one, so we can simulate failures + execution?
            - If not, is it possible to create a tool to provide a similar functionality inside the Slurm simulator?
        - Data:
            - Original data from the existing simulators
            - Euler data



- Virtualization for task migration
    - most of this is already studied. 
    - virtualization of Slurm nodes
    - technologies
        - Virtual machines
        - Docker container
    - Performance losss VS flexibility 
        - This might be useful http://domino.research.ibm.com/library/cyberdig.nsf/papers/0929052195DD819C85257D2300681E7B/$File/rc25482.pdf
    - Scalability of MPI (network performance loss of VMs)
        -This might be useful http://marceloneves.org/papers/pdp2013-containers.pdf
    - Integration with MPI?
    - Checkpoint /restart. This is probably new. 
        - Probably easy for serial jobs
        - Probably difficult for MPI jobs
        - Probably very difficult for tasks inside MPI jobs
    - (random thoughts) There are two different approaches: 
        - have virtual machines (or containers) configured as slurm worker nodes. When they start, they connect to slurm frontend and start executing tasks.
        - have virtual machines configured to execute jobs. Slurm sends them to the nodes, and they start the job execution. This is kind of a pilot job approach, but on clusters. 
        - Probably the first one makes more sense for this work, but we cannot forget about the second

- Application profiling
    - Basic idea: create tools to determine best places to checkpoint, based on CPU + Memory consumption, so we minimize checkpoint time while increasing fault tolerance. 
    - Allinea tools are great
        - Open source version of those? 
    - Valgrid probably does 99% of what we want
        - https://en.wikipedia.org/wiki/Valgrind
        - Test it!
    - Our original idea was a modification of gProf to include memory.
        - We have to check the feasibility of that. 
        - Ideal output would be something like this, including not only CPU but also memory. https://sourceware.org/binutils/docs/gprof/Annotated-Source.html#Annotated-Source
    - According to Juan Carlos Saez (UCM, https://artecs.dacya.ucm.es/user/jcsaez ) this makes no sense on current HPC, as applications get all the neccesary memory at the beggining of the execution. 
        - Stated in some article that we should find
        - Probably not 100% accurate, so maybe it does make sense. 
 
- Find the relation of ALL the previous work with Xeon Phi & GPUs. In particular, 
    - Checkpoint? 
    - Job scheduling? 
    - Virtualization? 


####Collaborations / Work to explore

- UCM
    - Ellos hacen cosas de scheduling de tareas en los procesadores (creo, no se a qué nivel ) así que lo nuestro parece complementario.
    - Tienen hecho algo para medir la energía que se consume en un core (CPU y memoria, no sé si algo más) y utilizar esa información en la planificación de tareas


- Enabling Adaptive, Fault-tolerant MPI Applications with Dynamic Resource Allocation (paper presented at EASC2015)
    - http://easychair.org/smart-program/EASC2015/2015-04-23.html#talk:4863
    - author: http://www.researchgate.net/profile/Maciej_Szpindler
    - Group: http://www.icm.edu.pl/
    - This work is about dynamically varying the number of tasks on a MPI job.  Strong relationship with our work
    - They were using Slurm + MPICH3 as software stack.

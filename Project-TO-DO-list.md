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
        - if SLurm + MPI + checkpoint is not woarking, implement it
            - talk to slutm people to do it and get some support

- Scheduling algorithms that employ task migation.
    - probably the best option is to modify existing ones to include this. 
    - Simulator
        - Creation of a simulator to test these scheduling algorithm
        - test BSC one http://www.bsc.es/marenostrum-support-services/services/slurm-simulator
            - existing database
            - Euler execution log. Include:
                - job execution database
                - failures
                - Scheduled stops
- Euler execution log
    - process logs and include them in a database
    - analize results
    - Create a simulator, or use previous one, analyzing how different scheduling policies would affect the execution in terms of time and resource usage.

- Virtualization for task migration
   - virtualization of Slurm nodes
    - technologies
        - Virtual machines
        - Docker container
    - Integration with MPI?
    - Chekpointint /restart.
        - Probably easy for serial jobs
        - What happens with MPI?
    - Performance losss VS flexibility 
        - This might be useful http://domino.research.ibm.com/library/cyberdig.nsf/papers/0929052195DD819C85257D2300681E7B/$File/rc25482.pdf
        - Scalability 
#####SlurmBase
- Elements
    - Master: master node of  cluster
    - Computing: computing elements

- Software stack
 - Slurm 14.11.3
 - Mpich 3

- Others
    - Non persistent- avoid being altered by errors or tests

#####pysLurmDev

-Based on SlurmBase

- Elements
    - Master: master node of  cluster
    - Computing: computing elements

- Software stack
 - slurm 15.08.0-0pre1
 - Mpich 3
 - bclr 0.85

- Others
    - master is persistent (for development)
    - computing are not persistent, so more than one can be instantiated
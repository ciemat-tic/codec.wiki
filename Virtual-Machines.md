#####SlurmBase
- Elements
    - Master: master node of  cluster
    - Computing: computing elements

- Software stack
 - Slurm 14.11.3
 - Mpich 3

- Others
    - Non persistent- avoid being altered by errors or tests

#####SlurmBase

-Based on SlurmBase

- Elements
    - Master: master node of  cluster
    - Computing: computing elements

- Software stack
 - Slurm 14.11.3
 - Mpich 3

- Others
    - master is persistent (for development)
    - computing are not persistent, so more than one can be instantiated
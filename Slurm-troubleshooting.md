
####Troubleshooting:

######Error:
```
slurmctld: error: Munge decode failed: Invalid credential
slurmctld: error: authentication: Invalid credential 
slurmctld: error: slurm_receive_msg: Protocol authentication error
```
solution: munge key must be identical both in master and computing nodes. For some reason, sometimes is different (I think other times it is not present on computing nodes, or something). Anyway, error is solved by copying it from /etc/munge/something.key on the master to the computing nodes. 


######Error:
MPICH does not work when employing a single physical node with several slurmd running. it requires a "standard" cluster (vitualized or whatever)

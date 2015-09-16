# Slurm Troubleshooting:

##Error:
```
slurmctld: error: Munge decode failed: Invalid credential
slurmctld: error: authentication: Invalid credential 
slurmctld: error: slurm_receive_msg: Protocol authentication error
```
solution: munge key must be identical both in master and computing nodes. For some reason, sometimes is different (I think other times it is not present on computing nodes, or something). Anyway, error is solved by copying it from /etc/munge/something.key on the master to the computing nodes. 


##Error:
MPICH does not work when employing a single physical node with several slurmd running. it requires a "standard" cluster (vitualized or whatever)


##Error: 
Compute element not appearing on slurm. 

Slurmctld shows
```
slurmctld: error: Munge decode failed: Expired credential
slurmctld: ENCODED: Fri Sep 11 09:53:10 2015
slurmctld: DECODED: Wed Sep 16 04:40:32 2015
```
showing the date is wrong. This somethimes happens after hibernating the machines.The problem is that NTP does not update the date if the difference is over 1000 seconds, so we have to remove that limit.

Solution:
```
 service ntpd stop #stop ntpd.
 ntpd -g #Allow the first adjustment to be Big
service ntpd start #and start ntp again
```
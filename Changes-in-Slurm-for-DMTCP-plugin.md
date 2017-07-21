# Changes in Slurm for DMTCP plugin

DMTCP plugin for Slurm is here:
https://github.com/supermanue/slurm/tree/DMTCP

A list of the modified files with a DIFF can be seen here:
https://github.com/SchedMD/slurm/compare/master...supermanue:DMTCP#diff-f975708de195ec5807764c09fe769e06

This is a full integration, so changes are required in some different places to make the compilation automatic. There is probably some easier way to do it in case that you want to compile it manually... 

Following there is a list of the modified files and the reason of this modification: 
- auxdir/x_ac_dmtcp.m4  : in charge of detecting location of DMTCP library on compilation time. 
- configure.ac : copy compiled files do definitive location
- doc/man/man8/spank.8 : documentation of the changes made to Spank 
- slurm/spank.h : definition of new functionalities in Spank
- src/common/checkpoint.h : include support for new checkpoint library
- src/common/plugstack.c : implementation of the new functionalities in Spank
- src/plugins/checkpoint/Makefile.am : automatic compilation of DMTCP plugin
- src/plugins/checkpoint/dmtcp : plugin folder. 
- src/slurmctld/node_scheduler.c : solution (well, more like a dirty hack) of a bug in Slurm affecting job preemption


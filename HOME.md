# Slurm usage and administration

[Slurm user manual](Slurm-User-Manual). Basic info on using Slurm. Useful for users. 

[Slurm para administradores](Slurm-for-sysadmins) basic commands for Slurm administration in ACME. 

[Accounting and user priorities](SLURM-ACCOUNTING-AND-PRIORITIES) configuration of Slurm accounting and user priorities. Includes how to add a new user to Slurm accounting. 

[Memory managenent in Slurm](Memory-management-in-Slurm): How to make Slurm deal with memory just as it deals with CPU cores


# Slurm installation

Info on Slurm and on our Slurm plugins

[Slurm installation on ACME](Slurm-cluster) How to install a Slurm-based cluster. Information is relative to ACME. Quite complete documentation. Includes links to some of the pages below.

[Munge](Munge) Installation and testing of Munge, an authentication service for creating and validating credentials. It is required for Slurm


[Slurm troubleshooting](Slurm-troubleshooting) Some common errors that we found during installation and how to solve it

[Changes in Slurm for DMTCP plugin](Changes-in-Slurm-for-DMTCP-plugin). What is necessary to change in Slurm to include this plugin? 

[Keeping our plugins updated](keeping-our-plugins-updated). Process on keeping our plugins updated with the newest version of official Slurm. 

## Testing of different tools with Slurm
[DMTCP + Slurm](Slurm-DMTCP). How to install, configure and test DMTCP+Slurm. This is the official documentation of the plugin presented here. 

[BLCR + Slurm Testing](BLCR---Slurm-testing) . How to install, configure and test BLCR for Slurm

[CRIU + Docker + Slurm](CRIU---DOCKER---SLURM). How to install, configure and test CRIU and Docker in Slurm. it includes migration of containers. 


# System administration

[Configuración Repositorios](configuración-repositorios): How Linux repositories in ACME are organised, so a local copy is created in local storage ensuring homogeneity and a tested environment. 

[MPI Configuration](MPI-Libraries): How the different MPI libraries are installed and configured in ACME

[NFS](NFS) NFS configuration

[dymola](dymola): How dymola is installed. 


# Other
[Random Stuff](RANDOM-STUFF): Quick notes on different things (configuration and so)

[SLURM On Vitual Machines](Slurm-on-Virtual-Machines) How to create a slurm cluster on virtual box. This is basically collected from other docs on the wiki, but with some specific configurations. Old and not updated, but maybe useful

[Graphs over ssh](graphics-over-ssh) Make graphics work over ssh. 

# TODO
- acabar sección de user management

- probar a fondo lo de [Keeping our plugins updated](keeping-our-plugins-updated). Ahí incluir el que es necesario pasar toda la batería de pruebas. AUTOMATIZAR LA BATERIA DE PRUEBAS
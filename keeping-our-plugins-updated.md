Basic idea:
- clone Slurm repo.
- create some branches on this clone for different stuff.
- from time to time, check whether there is any change on official Slurm repo. If so, update our local copy. Then, apply the changes we made on the branches to the official one. 

How to do this. 

- clone, create branches and so: not covered here. 
- create a 'pointer' to official Slurm

```
git remote add upstream https://github.com/SchedMD/slurm.git
```
from now on, "upstream/master" points to the latest version of official Slurm

- download data
```
git fetch upstream
```

- list local branches
```
git granch
```

- go to the branch we want to update
```
git checkout DMTCP
```

- merge with latest Slurm
```
git merge upstream/master
```

- if merge didn't succeed automatically, files need to be manually merged. Format is as follows. 
```
<<<<<<< HEAD
things present on my local branch
=======
things present on latest slurm
>>>>>>> upstream/master
```
think about what is needed, and manually edit the file so it contains the desired code. 



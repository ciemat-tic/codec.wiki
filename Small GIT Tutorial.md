###Organization of repositories

In this project we are going to follow the Workflow Feature Branch for the collaborative edition of the code. The basic idea is that we are going to make a branch for every new feature, and when it is well tested we will merge it with the main one.

A reference can be obtained [here](./doc/2\_Feature\_Branch\_Workflow.pdf) . If too complex, [this](./doc/1\_centralized\_workflow.pdf) can be employed as a starting point.


###Starting with GIT
The first steps on GIT for CODEC are:

0. Install **git** package from your favorite package manager

1. Make a local copy
```bash
git clone https://github.com/ciemat-tic/CODEC.git
```

2. Make a branch of your desired functionality
```bash
git checkout -b documentation master
```
   Switched to a new branch 'documentation'

3. Work on it. Ej, add some files
```bash
mkdir doc 
   (add files on doc)
git add doc
git status <- check status
git commit <- join all changes and consider them as a "unit"
   git commit -a  <- to commit all changes at once
```

4. Upload to central server as a new branch
```bash
git push -u origin documentation  
```
   -u: create branch with history and blabla
   -origin: target repository. Origin = the original one.
   -documentation: branch to upload

   after this, future uploads of the same branch only need “git push”

5. Please regard that this can all controlled with *SmartGIT*. However, it is best to do it by hand to understand it before employing a GUI.


###Undoing


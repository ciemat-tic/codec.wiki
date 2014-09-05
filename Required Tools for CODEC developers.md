#Tools for CODEC developers

in this page there is a list of the tools and common guidelines for CODEC development. 


##Required tools  for CODEC developers

###Tools

Right now, the recommended tools are

1. [GitHub](https://github.com/ciemat-tic/CODEC) for source repository

2. [Waffle](https://waffle.io/ciemat-tic/codec) for a high level vision of the ticket status in a AGILE-Scrum approach

3. [SmartGIT] (http://www.syntevo.com/smartgit) as local GIT GUI

4. [Sublime Text] (http://www.sublimetext.com) as source code editor

###GitHub

First, register! Don't forget to choose a photo avatar.  This will be your identification all around the project.

Then, ask to join "ciemat-tic" organization, and you'll be able to collaborate on this project.

Aaaand that's pretty much everything.


###Starting with GIT
This comes down to:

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


###Starting with Sublime

1. Download and install it

2. Open the project folder

3. Save it as a project

aaaand that's pretty much everything to start working with it.


##Working in CODEC

###Organization of repositories

In this project we are going to follow the Workflow Feature Branch for the collaborative edition of the code. The basic idea is that we are going to make a branch for every new feature, and when it is well tested we will merge it with the main one.

A reference can be obtained [here](./doc/2\_Feature\_Branch\_Workflow.pdf) . If too complex, [this](./doc/1\_centralized\_workflow.pdf) can be employed as a starting point.


###Introduction to AGILE-SCRUM methodology

**TODO**


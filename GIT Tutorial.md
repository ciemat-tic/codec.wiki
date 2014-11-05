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

###Merging
Instructions to merge branches are here 
https://help.github.com/articles/merging-a-pull-request/

###Undoing
(C&P from https://stackoverflow.com/questions/927358/undo-the-last-git-commit)

Undoing a commit is a little scary if you don't know how it works. But it's actually amazingly easy if you do understand.

Say you have this, where C is your HEAD and (F) is the state of your files.

```
   (F)
A-B-C
    ↑
  master
```
You want to **nuke commit C and never see it again**. You do this:

```
git reset --hard HEAD~1
```
The result is:

```
 (F)
A-B
  ↑
master
```

Now B is the HEAD. Because you used --hard, your files are reset to their state at commit B.

Ah, but suppose commit C wasn't a disaster, but just a bit off. You want to **undo the commit but keep your changes** for a bit of editing before you do a better commit. Starting again from here, with C as your HEAD:

```
   (F)
A-B-C
    ↑
  master
```

You can do this, leaving off the --hard:

```
git reset HEAD~1
```

In this case the result is:

```
   (F)
A-B-C
  ↑
master
```

In both cases, HEAD is just a pointer to the latest commit. When you do a git reset HEAD~1, you tell Git to move the HEAD pointer back one commit. But (unless you use --hard) you leave your files as they were. So now git status shows the changes you had checked into C. You haven't lost a thing!

For the lightest touch, you can even **undo your commit but leave your files and your index**:

```
git reset --soft HEAD~1
```

This not only leaves your files alone, it even leaves your index alone. When you do git status, you'll see that the same files are in the index as before. In fact, right after this command, you could do git commit and you'd be redoing the same commit you just had.

One more thing: Suppose you **destroy a commit** as in the first example, **but then discover you needed it after all**? Tough luck, right?

Nope, there's still a way to get it back. Type git reflog and you'll see a list of (partial) commit shas that you've moved around in. Find the commit you destroyed, and do this:

```
git checkout -b someNewBranchName shaYouDestroyed
```

You've now resurrected that commit. Commits don't actually get destroyed in Git for some 90 days, so you can usually go back and rescue one you didn't mean to get rid of.

###Troubleshooting
Error:error: The requested URL returned error: 403 Forbidden while accessing https://github.com/ciemat-tic/slurm.git/info/refs

Solution:
```
vi .git/config 
[remote "origin"]
#change github.com by username@github.com . Result is something like
        url = https://supermanue@github.com/ciemat-tic/slurm.git
```
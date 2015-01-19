in this page there is a list of the tools and common guidelines for CODEC development. 

###Tools

Right now, the recommended tools are

1. [GitHub](https://github.com/ciemat-tic/CODEC) for source repository

2. [Waffle](https://waffle.io/ciemat-tic/codec) for a high level vision of the ticket status in a AGILE-Scrum approach. See [Agile-Scrum](Agile-Scrum) for a description of the methodology and its implementation in CODEC. 

3. [SmartGIT] (http://www.syntevo.com/smartgit) as local GIT GUI

4. [Sublime Text] (http://www.sublimetext.com) as source code editor

###GitHub

First, register! Don't forget to choose a photo avatar.  This will be your identification all around the project.

Then, ask to join "ciemat-tic" organization, and you'll be able to collaborate on this project.

Aaaand that's pretty much everything.


###Starting with Sublime

1. Download and install it

2. Open the project folder

3. Save it as a project

aaaand that's pretty much everything to start working with it.


###Eclipse

Good ol' Eclipse. Please regard that the version on repositories is old and outdated, so downolad the latest one from the official web

How to make it work on virtual machines:
```
yum install java-1.7.0-openjdk
yum install xauth

(probably some more stuff)
```

Check the server's sshd_config (normally /etc/ssh/sshd_config), and make sure the X11Forwarding option is enabled with the line "X11Forwarding yes"

####PyDev

Install with marketplace in: 
- Help -> Eclipse Marketplace -> PyDev

If not found, add repository:
- http://pydev.org/updates

Some configuration, as explained in: 
- http://pydev.org/manual_101_interpreter.html
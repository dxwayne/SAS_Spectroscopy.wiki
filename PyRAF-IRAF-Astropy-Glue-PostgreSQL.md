# PyRAF/IRAF

Windows(tm) 7/10 pro has a HyperV (hypervisor) that directly supports Unubtu 18.04 Linux.
That environment needs to be made pretty large, and will support all the tools here.
Anaconda 3.x, astropy glue and PostgreSQL are platform agnostic. IRAF requires the
X11 windows system and is restricted to Unix. However, with the free HyperV support
for Linux -- that platform and its tools are now open to all.

This section is not intended to be a ground-up tutorial, just a link to some
interesting links and tricks associated with IRAF. 

[Anaconda](https://anaconda.com) graciously provides a robust virtual Python environment.
This means everything it wants is under one directory and path structure. This is 'the'
python to use in astronomy. 

The Space Sciences Institute (STSci) and others maintain IRAF, and it is offered and supported
through Anaconda as a sub-environment, usually referred to as IRAF27. The environment is
created with a "recipe". 

[SmartCookie PaTaPaTa](https://www.youtube.com/channel/UCYlQs-ut7w8HnO2LVpOBw-Q) has some of
the best YouTube videos on IRAF.

[Paso a Paso -- Good crib for IRAF](http://ast.noao.edu/sites/default/files/IRAF_paso_a_paso.pdf)

# Astropy

Astropy is a deep collection of routines useful for astronomy. There are issues, but in general
if the section is fully implemented, you can do wonders. Again, distributed under Anaconda
Python 3.x and Python 2.7.  Their celestial coordinate system, via Python, is extremely close
to the power of national labs. Highly recommended, and obtuse.

# Glue

[Glue](https://glueviz.org) Primarily developed by Alyssa Goodman, Principal Investigator and
Thomas Robitaille, Principal Software Architect this project is an extremely useful way to
tie radio and optical data together. OK it answers simple questions too.

# PostgreSQL

This is the database most professional astronomy groups use. There are others and other interfaces.
Check out [Q3C Sergey Koposov, Carnegie Mellon University](https://github.com/segasai/q3c) extremely
powerful technique to make star matches fast with JOIN statements.



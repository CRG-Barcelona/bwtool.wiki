This isn't the most professional install process i.e. no automake, etc., but I've tried to make relatively simple.  The main requirement is that, bwtool being command-line utility for UNIX operating systems, to have standard tools installed like gcc and git.  Certainly modern versions of linux are set up for this, but a recent Mac OS X with XCode Developer app installed (and additionally the command-line tools portion, which is possible to install from Preferences), and possibly Windows with Cygwin installed will do it as well.  

1. Make sure you have [libpng](http://www.libpng.org/pub/png/libpng.html) installed.  It is required for the UCSC library.  Many linux computers already have this installed in /usr/lib64/libpng.a or /usr/lib/libpng.a, but if not then install it, and make a note of where libpng.a resides.
2. Set two environment variables: **PNGLIB** and **PNGINCL** to the path to libpng.a and the directory containing png.h respectively.  For example:

    > $ export PNGLIB="/home/someone/lib/libpng.a"

    > $ export PNGINCL="/home/someone/include"

   using the bash shell.  Other shells have other commands to set environment variables.  To find out which shell your terminal is running, execute the command:

   > $ echo $SHELL

   The environment variables can be set more permanently by placing those commands in the shell configuration file e.g. .bashrc, .bash_profile, or .profile in the home directory.  This isn't very necessary, but they will need to be set every time compiling the UCSC library code.

2. Install the basic library of the UCSC Genome Browser source tree (not the whole genome browser, don't worry):

   > $ mkdir jkweb_only

   > $ cd jkweb_only/

   > $ git init

   > $ git remote add -t jkweb_only -f origin http://genome-source.cse.ucsc.edu/kent.git

   This can take a while to download. The repository is over 8 GB in size.  Anyway, the download proceeds to put everything in the .git subdirectory.  Once the command is finished, it is possible to check out the branch of code from the repository:

   > $ git checkout jkweb_only

   Now it is possible to make the library:

   > $ cd kent/src/lib/ 

   > $ make

   
This isn't the most professional install process i.e. no automake, etc., but I've tried to make relatively simple.  The main requirement is that, bwtool being command-line utility for UNIX operating systems, to have standard tools installed like gcc and git.  Certainly modern versions of linux are set up for this, but a recent Mac OS X with XCode Developer app installed, and possibly Windows with Cygwin installed will do it as well.  

1. Install the [GNU Scientific Library](http://www.gnu.org/software/gsl/).  Take note of the installation path: the directory where the include/ and lib/ subdirectories reside.
2. Install [samtools](http://samtools.sourceforge.net/).  At the moment this is linked into the same library bwtool uses even though bwtool doesn't use sam or bam files.  Soon this requirement won't be necessary.  But for now make note of the samtools installation path containing the .h files and libbam.a.
3. Install the basic library of the UCSC Genome Browser source tree (not the whole genome browser, don't worry):

   `$ git clone http://genome-source.cse.ucsc.edu/kent.git`

   This can take a while to download. The repository is several gigabytes in size.  It'll create a subdirectory wherever you run the command called "kent".  
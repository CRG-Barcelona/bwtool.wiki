This isn't the most professional install process i.e. no automake, etc., but I've tried to make relatively simple.

1. Install the [GNU Scientific Library](http://www.gnu.org/software/gsl/).  Take note of the installation path: the directory where the include/ and lib/ subdirectories reside.
2. Install the basic library of the UCSC Genome Browser source tree:

   `$ git clone http://genome-source.cse.ucsc.edu/kent.git`

   This can take a while to download. The repository is several gigabytes in size.  It'll create a subdirectory wherever you run the command called "kent".  
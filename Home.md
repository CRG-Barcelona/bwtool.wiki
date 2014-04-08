<img align="right" src="http://cromatina.crg.eu/bwtool/bwtool2.png" width="20%" height="20%" />
**bwtool** is a command-line utility for bigWig files.  bigWigs are an indexed and compressed form of wig file, a somewhat standard format for storing genome-wide real-valued signal data.  Much of the ENCODE processed data is in this form, and it is appearing more often in GEO as well.  The purpose of bwtool is to make these files more useful by providing some convenient functions.

## Programs
bwtool's functionality is subdivided into subprograms that roughly fall into three categories: data extraction, analysis, and data modification, although e.g. in the case of the matrix program or the sax program, the boundary between data extraction and analysis isn't very strong.  The data modification programs all have the behavior that a bigWig is inputted and a new bigWig is outputted.  

| Data Extraction | Analysis | Data modification | 
| --- | --- | --- |
| [extract](wiki/extract) | [aggregate](wiki/aggregate) | [fill](wiki/fill) |
| [matrix](wiki/matrix) | [chromgraph](wiki/chromgraph) | [lift](wiki/lift) |
| [paste](wiki/paste) | [distribution](wiki/distribution) | [remove](wiki/remove) | 
| [random](wiki/random)\* | [find](wiki/find) | [shift](wiki/shift) | 
| [sax](wiki/sax) | [summary](wiki/summary) |
| [window](wiki/window) | | |

\* normally available when linking to the GNU Scientific Library [(GSL)](http://www.gnu.org/software/gsl/), but at this time unavailable, pending maintenance.  

## Installation
Installing bwtool should just be a matter of a few commands, hopefully.  Required are [libpng](http://www.libpng.org/), libm, and [zlib](http://www.zlib.net/), all of which are included in modern linux distributions or Macs with the XCode command-line utilities installed.

To install bwtool, there are two options for obtaining the source code:
  1. Download an archive of a release from the [releases page](https://github.com/andypohl/bwtool/releases).
  2. Use git to directly clone the repository locally i.e. `$ git clone https://github.com/andypohl/bwtool.git`

Once the source archive is obtained, unpack/unzip it and do the following:

```
$ cd bwtool/
$ ./configure
$ make
$ sudo make install
```

If GSL is not detected in the configuration, it may be possible to install GSL in a home directory first by downloading the package from [this](http://ftpmirror.gnu.org/gsl/) site, unpacking the source archive, then compiling with `$ ./configure --prefix=$HOME; make; make install`.  Once GSL is installed, it's possible then to compile with bwtool by configuring first with LDFLAGS and CFLAGS variables set:

```
$ ./configure --prefix=$HOME LDFLAGS=-L$HOME/lib CFLAGS=-I$HOME/include
```

## FAQ
**Q:** *The program crashed with a "Segmentation fault" or "Abort" at some stage while it was running.  Why?*

**A:** I try my best to test the programs thoroughly, but ultimately some bugs will always be there.  Here are some common reasons:
  1. Malformed input.  Be very sure that your input conforms to expected formats.  I'm especially talking about [bed files](http://genome.ucsc.edu/FAQ/FAQformat.html) here... bigWigs are typically solid because they won't be created unless they're in the correct format).
  2. Unforeseen issues.  A good example was when someone tried giving as input a file that didn't exist.  I try to anticipate as much as I can, because it's always more helpful to provide a nice error message that mentions the mistake than to just have the program crash silently.  
  3. Logical errors.  These are the most sinister because it indicates the program failed while doing computation.  These are the main types of bugs I'm most zealous about seeking and destroying and I will catch most of them before they're public.  Nevertheless they're still likely to be found sometimes... and when they are, hopefully I can fix it quickly after I'm made aware (or we... this is open-source now I suppose).

**Q:** *Will it work in Windows?*

**A:** Maybe, with [Cygwin](http://www.cygwin.com/).  I haven't had access to a Windows computer yet to try.  

**Q:** *Is my computer powerful enough?*

**A:** Although my Mac laptop is able to run bwtool just fine, its 8 GB of RAM is a limitation, particularly with data modification operations.  I tend to run bwtool on industrial-strength servers, where 40 GB of RAM or more is quite normal.  But I work with data from human cancer cell lines, so if I worked with yeast or even worms, my laptop would probably be sufficient.

**Q:** *Why is it called "bwtool"?*

**A:** Simply because it's a **tool** for bigWig files, which often end in **.bw**.  In addition, it follows the mold of interface set by [bedtools](https://code.google.com/p/bedtools/) or [samtools](http://samtools.sourceforge.net/).  Perhaps in retrospect, a little more creativity could have been put into the name because it could erroneously be thought to be associated with [Burrows-Wheeler transforms](http://en.wikipedia.org/wiki/Burrows%E2%80%93Wheeler_transform), which are another topic in bioinformatics entirely.  

**Q:** *How do I cite bwtool?*

**A:** There is a short article in [Bioinformatics](http://bioinformatics.oxfordjournals.org/content/early/2014/02/16/bioinformatics.btu056).

**Q:** *I don't understand the license.  Can I use it?*

**A:** The program may be used for any purpose: commercial or academic.  What is restricted is the source code, which except for the code inside the libjkweb directory, falls under the GNU Public License v3... which means if the source code is used, it needs to be for open source software.  Using the code in a closed-source project is allowed only with permission, but don't expect permission to be granted.  The code in the libjkweb directory is a slightly-modified version of the code found in [Jim Kent's C library](http://genome-source.cse.ucsc.edu/gitweb/?p=kent.git;a=summary).  TThe licensing structure of Jim Kent's code is a bit complex, but essentially:
* The code used in bwtool's libjkeb is from [kent/src/inc](http://genome-source.cse.ucsc.edu/gitweb/?p=kent.git;a=tree;f=src/inc) and [kent/src/lib](http://genome-source.cse.ucsc.edu/gitweb/?p=kent.git;a=tree;f=src/lib).
This code is freeware and basically unrestricted in its use to copy, change, and redistribute as desired.
* The code in [kent/src/jkOwnLib](http://genome-source.cse.ucsc.edu/gitweb/?p=kent.git;a=tree;f=src/jkOwnLib) is nearly the opposite: it's code that is copyrighted by Jim Kent and only available through [Kent Informatics](http://www.kentinformatics.com/).  This is includes the code for the BLAT alignment software.
* [kent/src/hg](http://genome-source.cse.ucsc.edu/gitweb/?p=kent.git;a=tree;f=src/hg) contains code for the UCSC Genome Browser and is copyrighted by the University of California.  Well...  some parts of this are freeware also, but I'm not sure what.

It is a pity that [the bwtool paper](http://bioinformatics.oxfordjournals.org/content/early/2014/02/16/bioinformatics.btu056) incorrectly stated that libjkweb was copyrighted in a more restricted way.  Perhaps a corrigendum will be mentioned to the publisher if this isn't deemed visible enough.

## Contact
Please direct questions to [Andy Pohl](mailto:andy.pohl@crg.eu).
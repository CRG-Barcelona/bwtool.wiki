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

\* available when linking to the GNU Scientific Library [(GSL)](http://www.gnu.org/software/gsl/).

## Installation
Installing bwtool should just be a matter of a few commands, hopefully.  Required are [libpng](http://www.libpng.org/), libm, and [zlib](http://www.zlib.net/), all of which are included in modern linux distributions or Macs with the XCode command-line utilities installed.

To install bwtool, there are two options for obtaining the source code:
  1. Download an archive of a release from the [releases page](https://github.com/andypohl/bwtool/releases).
  2. Use git to directly clone the repository locally i.e. `$ git clone https://github.com/andypohl/bwtool.git`.

Once the source archive is obtained, unpack/unzip it and do the following:

```
$ cd bwtool/
$ ./configure
$ make
$ sudo make install
```

If GSL is not detected in the configuration, it may be possible to install GSL in a home directory first by downloading the package from [this](http://ftpmirror.gnu.org/gsl/) site, unpacking the source archive, then compiling with `$ ./configure --prefix=$HOME; make; make install`.  Once GSL is installed, it's possible then to compile with bwtool by configuring first with LDFLAGS and CFLAGS variables set:

```
$ ./configure --prefix=$HOME LDFLAGS=-L$HOME CFLAGS=-I$HOME
```

## FAQ
**Q:** *The program crashed with a "Segmentation fault" or "Abort" at some stage while it was running.  Why?*

**A:** I try my best to test the programs thoroughly, but ultimately some bugs will always be there.  Usually my focus when testing bwtool is to see that the output is what I expect it to be when correctly-formatted input is given to the program in the correct way.  Anticipating all kinds of malformed input or incorrect usage of the program is a lot more difficult.

## Contact
Please direct questions to [Andy Pohl](mailto:andy.pohl@crg.eu).
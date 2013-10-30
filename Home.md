<img align="right" src="http://cromatina.crg.eu/bwtool/bwtool2.png" width="20%" height="20%" />
bwtool is a command-line utility for bigWig files.  bigWigs are an indexed and compressed form of wig file, a somewhat standard format for storing genome-wide real-valued signal data.  Much of the ENCODE processed data is in this form, and it is appearing more often in GEO as well.  The purpose of bwtool is to make these files more useful by providing some convenient functions.

## Programs
bwtool's functionality is subdivided into subprograms that roughly fall into three categories: data extraction, analysis, and data modification, although e.g. in the case of the matrix program or the sax program, the boundary between data extraction and analysis isn't very strong.  The data modification programs all have the behavior that a bigWig is inputted and a new bigWig is outputted.  

| Data Extraction | Analysis | Data modification | 
| --- | --- | --- |
| [extract](extract) | [aggregate](aggregate) | [fill](wiki/fill) |
| [matrix](matrix) | [chromgraph](chromgraph) | [lift](lift) |
| [paste](paste) | [distribution](distribution) | [remove](remove) | 
| [random](random) | [find](find) | [shift](shift) | 
| [sax](sax) | [summary](summary) |
| [window](window) | | |

## Installation
Installing bwtool should just be a matter of a few commands, hopefully.  Required are [libpng](http://www.libpng.org/), libm, and [zlib](http://www.zlib.net/), all of which are included in modern linux distributions or Macs with the XCode command-line utilities installed.

To install:

```
$ git clone https://github.com/andypohl/bwtool.git
$ cd bwtool/
$ ./configure
$ make
$ sudo make install
```
## FAQ
At the moment there aren't any questions.

## Contact
Please direct questions to [Andy Pohl](mailto:andy.pohl@crg.eu).
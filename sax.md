Usage for sax:

```
bwtool sax - Implementation of SAX algorithm on bigWig data region.
usage:
   bwtool sax alphabet-size input.bw[:chr:start-end] output.sax
where:
   alphabet-size is from 2-20
options:
   -iterate-start=m
   -iterate-end=n         run SAX algorithm with varying alphabet sizes
                          ranging from m to n (inclusive).
   -sax-window=n          run SAX using a window size of n.  n should be
                          a power of 2 e.g. 16, 32, 1024, etc.
   -force-bed4            when set, disable the FASTA output in favor of
                          BED4 in the case of a single alphabet size
   -add-wig-out           in the case of BED4 output, add an additional
                          column that shows the original data
   -mean=val              force z-normalization to use fixed mean
   -std=val               force z-normalization to use fixed standard
                          deviation
```
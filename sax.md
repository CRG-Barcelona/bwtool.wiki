Usage for sax:

```
bwtool sax - Implementation of SAX algorithm on bigWig data region.
usage:
   bwtool sax alphabet-size input.bw[:chr:start-end] output.sax
where:
   alphabet-size is from 2-20
options:
   -bed4                  when set, disable the FASTA output in favor of BED4
   -add-wig-out           in the case of BED4 output, add an additional
                          column that shows the original data
   -mean=val              force z-normalization to use fixed mean
   -std=val               force z-normalization to use fixed standard
                          deviation
```
Like [fill](https://github.com/andypohl/bwtool/wiki/fill), this is a very simple program.  A value, *N*, must be specified and the data is shifted by *N* to all of the coordinates.  *N* may be a negative number.  Chromosome sizes stay the same as in the original bigWig, so data is clipped if it moves past the first or last base on the chromosome.

Usage message:
```text
bwtool shift - move the data on the chromosome by N number of bases
usage:
   bwtool shift N input.bw[:chr:start-end] output.bw
```

## Examples

This is one of the simpler programs in the **bwtool** suite.  All it does is fill missing regions of a bigWig.  Missing regions are defined by the bigWig's internal list of chromosomes and chromosome sizes.  To check this internal list, one must use the **bigWigInfo** program [available from UCSC](http://hgdownload.cse.ucsc.edu/admin/exe/) with the **-chroms** parameter.  By default, the whole bigWig is filled, but if specific regions are specified with **-regions** or a slice of the data is specified on the command-line, then the output is restricted accordingly.

Usage message:
```text
bwtool fill - fill given sections or whole chromosomes with
   a given value anywhere there is no data.
usage:
   bwtool fill <val> input.bw[:chr:start-end] output.bw
```

## Examples
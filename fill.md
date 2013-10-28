This is one of the simpler programs in the **bwtool** suite.  All it does is fill missing regions of a bigWig.  Missing regions are defined by the bigWig's internal list of chromosomes and chromosome sizes.  To check this internal list, one must use the **bigWigInfo** program [http://hgdownload.cse.ucsc.edu/admin/exe/](available from UCSC) with the **-chroms** parameter.

Usage message:
```
bwtool fill - fill given sections or whole chromosomes with
   a given value anywhere there is no data.
usage:
   bwtool fill <val> input.bw[:chr:start-end] output.bw
```

## Examples
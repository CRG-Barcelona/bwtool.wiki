The window program extracts data as tiled windows, in an easy-to-see way.

The usage:

```text
bwtool window - slide a window across the bigWig and at each step print data
   in a format like:

   chrom<TAB>start<TAB>end<TAB>val_start,val_start+1,val_start+2,...,val_end

usage:
   bwtool window size file.bw
options:
   -step=n         skip n bases when sliding window (default 1)
   -skip-NA        don't output lines (windows) containing any NA values
   -center         print start and end coordinates of the middle of the window
                   with size step such that the start/ends are connected each
                   line (if step < size)
```

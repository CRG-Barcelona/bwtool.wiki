Usage message:
```
bwtool aggregate - produce plot data as averages surrounding given regions
   seen in the bigWig.
usage:
   bwtool aggregate left:right a.bed,b.bed,... x.bw,y.bw,... output.txt
   bwtool aggregate left:right bed.lst bigWig.lst output.txt
where:
  left:right is a description of the range to use surrounding the
         centers/starts. A value of 200:300 will create plot points
         for -200 bp to +300 bp from the center of all the regions.
  bed.lst/bigWig.lst are files containing lists of files to be used
         in place of a comma-separated list.

options:
   -starts          use starts of bed regions as opposed to the middles
   -ends            use ends of bed regions as opposed to the middles
   -nozero          skip zero in the output i.e. -3,-2,-1,1,2,3,
                    this has the effect of the limits being
                    -size to size instead of -size to (size-1)
   -firstbase       in this case the zero base is used so output
                    has 2*size+1 lines (incompatible with -nozero)
   -expanded        output medians and standard deviations instead of just
                    averages
   -cluster=k       cluster with k-means with given parameter (2-10 are best)
   -cluster-sets=file.bed
                    write out the original bed with the cluster label along
                    with the accompanying region used for the clustering
   -long-form=[label1,label2,...,labeln]
                    output "long form" where each line is just the position
                    and one of the values and the first column is the name of
                    the file.
   -verbose=n       output some progress info every n regions loaded
```

## Examples
***
asf
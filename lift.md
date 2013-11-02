The **lift** program does quite a useful thing when one needs to use data generated for an old genome assembly and doesn't necessarily have the time or the means to go through the steps of generating the equivalent data for a newer genome assembly.  *Lifting* data is the process of converting the coordinates where that data lies, from one assembly to another through sequence alignment data.  UCSC creates special alignment files for this purpose called *liftOver chains* and makes them available on their [download page](http://hgdownload.cse.ucsc.edu).  Lifting is not a perfect process, but if the regions lifted are relatively short, usually only a small percent are not mappable through the chain.  In the case of bigWig data, each base is mapped one by one, and is only mapped to the destination genome if it maps to a new locus unambiguously.  Usage:

```text
bwtool lift - project data base-by-base into a new assembly using
   a liftOver chain file from UCSC.
usage:
   bwtool lift old.bw[:chr:start-end] oldToNew.liftOver.chain.gz new.bw
options:
   -sizes=new.sizes       if set use the chrom.sizes file specified instead of
                          gathering the size information from the chain.
                          This is one way to restrict the chromosomes lifted to
                          in the output.
   -unlifted=file.bed     save all the regions from the input not lifted
```

## Examples

For this example, we'll start with a larger example than usual.  Inside the "Stanf Nucleosome" track on the hg19/GRCh37 UCSC Genome Browser, there is a sample from K562. With just this and the UCSC Genes track turned on, and navigating to the SOD1 locus (chr21:33,031,935-33,041,243), the screenshot looks like:

![](http://cromatina.crg.eu/bwtool/hg19-sod1.png)

The Stanford Nucleosome track isn't available in the UCSC browser for the previous genome assembly (March 2006 hg18/NCBI36).  To convert the track's data to hg18 coordinates, we need the original bigWig and a liftOver chain file that describes the hg19 to hg18 alignment.  These files are available [here](http://hgdownload.cse.ucsc.edu/goldenPath/hg19/encodeDCC/wgEncodeSydhNsome/wgEncodeSydhNsomeK562Sig.bigWig) and [here](http://hgdownload.cse.ucsc.edu/goldenPath/hg19/liftOver/hg19ToHg18.over.chain.gz) respectively.  To convert this data we use the command:

```
$ time /users/GR/mb/apohl/bin/bwtool lift wgEncodeSydhNsomeK562Sig.bigWig hg19ToHg18.over.chain.gz wgEncodeSydhNsomeK562Sig.hg18.bigWig -bad=wgEncodeSydhNsomeK562Sig.unlifted.bed -decimals=1

real	152m51.541s
user	149m31.624s
sys	1m27.823s
```

As you can see, lifting is a heavy process and a genome-wide dataset will take several hours to run.  Like all of the bigWig-making commands, lift is memory-intensive.  Attempting to make a genome-wide bigWig on a computer with under 40GB of RAM perhaps will not work.  The lift procedure itself is quite memory-intensive as well, but overall the limiting step is the bigWig creation step.  The result can be added as a custom track on the hg18 UCSC genome browser:

![](http://cromatina.crg.eu/bwtool/hg18-sod1.png)

In terms of chromosomal coordinates, the SOD1 locus is over one megabase from the region it was located in hg19, although it is still 9,309 bases long.  The nucleosome data is also shifted and aligned to the gene in the same way, showing that the lift was largely successful.  At this zoom level, it doesn't appear that any data was lost around SOD1 in the conversion.  To look more closely, we can examine the file containing regions from the original bigWig that did not lift:

```
$ grep chr21 wgEncodeSydhNsomeK562Sig.unlifted.bed | awk '{OFS="\t";print $1, $2, $2+1;}' > chr21.bed
$ wc -l chr21.bed 
290066 chr21.bed
$ printf "chr21\t33031934\t33041243\tSOD1\n" > sod1.bed
$ bedtools intersect -a chr21.bed -b sod1.bed | wc -l
0
```

Even though there are 290,066 bases of data from the original bigWig that were lost in the conversion to hg18, none were from the SOD1 locus.
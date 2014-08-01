We'll use a ChIP-seq bigWig from ENCODE, in this case precipitated DNA from the chromatin IP using the antibody to H4K20me1, in human embryonic stem cells (h1-ESC) ([link](http://genome-euro.ucsc.edu/cgi-bin/hgTrackUi?hgsid=198617994_H65OAx65AnZD1nWbI9VCcW4APkks&g=wgEncodeBroadHistoneH1hescH4k20me1StdSig)).

We want to adjust this signal using the mappability, a signal from 0 to 1, with 1 being perfectly-mappable regions of the genome. ([link](http://hgdownload.cse.ucsc.edu/goldenPath/hg18/encodeDCC/wgEncodeMapability/)).  Multiplying the ChIP signal by the mappability improves the signal by removing some artifacts introduced by badly-mappable regions.  For this example, we'll use the 36 bp mappability track because it'

First we need to download the data.  For this, [paraFetch](http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/paraFetch) (linux x86_64 binary), is particularly useful:
```
paraFetch 30 10 http://hgdownload.cse.ucsc.edu/goldenPath/hg19/encodeDCC/wgEncodeBroadHistone/wgEncodeBroadHistoneH1hescH4k20me1StdSig.bigWig esc-H4k20me1.bw
paraFetch 30 10 http://hgdownload.cse.ucsc.edu/goldenPath/hg18/encodeDCC/wgEncodeMapability/wgEncodeCrgMapabilityAlign36mer.bw.gz 36mer.bw
```

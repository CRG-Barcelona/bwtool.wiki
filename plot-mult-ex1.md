We'll use a ChIP-seq bigWig from ENCODE, in this case precipitated DNA from the chromatin IP using the antibody to H4K20me1, in human embryonic stem cells (h1-ESC) ([link](http://genome-euro.ucsc.edu/cgi-bin/hgTrackUi?hgsid=198617994_H65OAx65AnZD1nWbI9VCcW4APkks&g=wgEncodeBroadHistoneH1hescH4k20me1StdSig)).

1. 
```
paraFetch 30 10 http://hgdownload.cse.ucsc.edu/goldenPath/hg19/encodeDCC/wgEncodeBroadHistone/wgEncodeBroadHistoneH1hescH4k20me1StdSig.bigWig esc-H4k20me1.bw
```
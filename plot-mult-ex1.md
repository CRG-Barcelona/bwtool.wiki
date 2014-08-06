We'll use a ChIP-seq bigWig from ENCODE, in this case precipitated DNA from the chromatin IP using the antibody to H4K20me1, in human embryonic stem cells (h1-ESC) ([link](http://genome-euro.ucsc.edu/cgi-bin/hgTrackUi?hgsid=198617994_H65OAx65AnZD1nWbI9VCcW4APkks&g=wgEncodeBroadHistoneH1hescH4k20me1StdSig)).

We want to adjust this signal using the mappability, a signal from 0 to 1, with 1 being perfectly-mappable regions of the genome. ([link](http://hgdownload.cse.ucsc.edu/goldenPath/hg18/encodeDCC/wgEncodeMapability/)).  Multiplying the ChIP signal by the mappability improves the signal by removing some artifacts introduced by badly-mappable regions.  For this example, we'll use the 36 bp mappability track because it'

First we need to download the data.  For this, [paraFetch](http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/paraFetch) (linux x86_64 binary), is particularly useful:
```
$ paraFetch 30 10 http://hgdownload.cse.ucsc.edu/goldenPath/hg19/encodeDCC/wgEncodeBroadHistone/wgEncodeBroadHistoneH1hescH4k20me1StdSig.bigWig esc-H4k20me1.bw
$ paraFetch 30 10 http://hgdownload.cse.ucsc.edu/goldenPath/hg18/encodeDCC/wgEncodeMapability/wgEncodeCrgMapabilityAlign36mer.bw.gz 36mer.bw.gz
```
The mappability bigWig is zipped for some odd reason, so needs to be unzipped:
```
$ gunzip 36mer.bw.gz
```
To multiply these two bigWigs together, we will use the [bwtool paste](wiki/paste) command, combined with a python script that performs the calculation and outputs a WIG file, which we will then convert to bigWig.  The python program [bwtool_paste_mult.py](https://gist.github.com/andypohl/bf24a1bc20606ec5edea) is very simple:
```python
# multiplies two columns of a bwtool paste -wigtype=fix
 
import sys
import numpy
 
for line in sys.stdin:
    line = line.rstrip()
    if line.startswith("fixedStep"):
        # no multiplying on WIG header lines
        print line
    else:
        # multiply
        words = line.split('\t')
        first = float(words[0])
        second = float(words[1])
        product = first * second
        # decimal precision to .1 (might want more)
        print "%0.1f" % (product)
``` 

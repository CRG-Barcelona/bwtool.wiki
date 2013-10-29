Like [fill](https://github.com/andypohl/bwtool/wiki/fill), this is a very simple program.  A value, *N*, must be specified and the data is shifted by *N* to all of the coordinates.  *N* may be a negative number.  Chromosome sizes stay the same as in the original bigWig, so data is clipped if it moves past the first or last base on the chromosome.

Usage message:
```text
bwtool shift - move the data on the chromosome by N number of bases
usage:
   bwtool shift N input.bw[:chr:start-end] output.bw
```

## Examples
The typical example:

![](http://cromatina.crg.eu/bwtool/main.png)

We can shift it all upstream 10 bases:

```
$ bwtool shift -10 main.bigWig shifted.bigWig -wigtype=var
$ bigWigToWig shifted.bigWig /dev/stdout
variableStep chrom=chr span=1
1	6
2	6
3	0
4	2
5	3
6	3
7	10
8	4
9	4
10	2
11	2
12	2
13	1
variableStep chrom=chr span=1
18	2
19	3
20	4
21	6
22	6
23	4
24	4
25	4
26	2
```

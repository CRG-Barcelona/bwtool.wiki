The **remove** program is slightly more complex than that of [fill](fill), which does the opposite operation.  There are two main ways of removing data: (1) threshold the data itself, or (2) select directly parts of the genome to remove using a bed file.  This program allows several ways to numerically select data but it should be noted that removal of data equal to a floating-point number is by nature a bit problematic.  [See an explanation here](http://floating-point-gui.de/errors/comparison/).  It's usually a lot more effective to select data using <, ≤, >, or ≥, than = or ≠.  The usage of **remove** is:

```text
usage:
   bwtool remove <operator> <value|mask.bed> input.bw[:chr:start-end] output.bw
where:
   operator is one of the following: "less", "less-equal", "more", "more-equal",
   "equal", "not-equal", or "mask".  In the case of "mask", the next parameter is
   a bed file containing the regions to remove.  If the operator is not "mask", it
   is a typical binary operator for a thresholding operation using the value
   parameter.
options:
   -inverse   remove the data NOT specified in the operation
```

## Examples
The usual example:

![](http://cromatina.crg.eu/bwtool/main.png)

Removing everything below 4 gives us:

```
$ bwtool remove less 4 main.bigWig removed.bigWig -wigtype=bg
$ bigWigToWig removed.bigWig /dev/stdout
#bedGraph section chr:2-36
chr	2	3	5
chr	3	4	6
chr	4	5	5
chr	7	8	5
chr	8	9	5
chr	9	10	5
chr	10	11	6
chr	11	12	6
chr	16	17	10
chr	17	18	4
chr	18	19	4
chr	27	28	2
chr	28	29	3
chr	29	30	4
chr	30	31	6
chr	31	32	6
chr	32	33	4
chr	33	34	4
chr	34	35	4
chr	35	36	2
```

It seems this is broken.
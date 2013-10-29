The **distribution** program provides a very course count of each value in the bigWig.  The values in the bigWig are converted to integers, and in the process the decimal portion is cut off.  For this reason, there are obvious caveats, and there are probably better programs for producing this.  But if the data are generally above zero, and have a wide range, it's possible to make good use of **distribution**.  The **-mult** option helps with this limitation a bit, by multiplying values in the bigWig by a constant prior to converting them to integers.  In this way, if *m = 10*,  then 1.6 is converted to 16 and 1.8 is converted to 18, and the two numbers would be counted separately than if they had not been multiplied, in which case they would both be converted to 1 and counted together.  Usage:

```text
bwtool distribution - produce plot data as the frequency of values
   seen in the bigWig (converted to integers)
usage:
   bwtool distribution input.bw[:chr:start-end] output.txt
options:
     -mult=m      multiply data by a number so the range is altered
```
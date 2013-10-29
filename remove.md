The **remove** program is slightly more complex than that of [fill](fill), which does the opposite operation.  This program allows several ways to numerically select data.  It should be noted that removal of data equal to a floating-point number is by nature a bit problematic.  [See an explanation here](http://floating-point-gui.de/errors/comparison/).  It's usually a lot more effective to select data using <, ≤, >, or ≥, than = or ≠.  The usage of **remove** is:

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

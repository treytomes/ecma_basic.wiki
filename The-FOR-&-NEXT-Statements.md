Execute each statement inside of the FOR / NEXT block some number of times.

e.g.

```basic
10 FOR N=1 TO 10 STEP 3
20 PRINT N
30 NEXT N
40 END
```

This will print the value of N for 1, 4, 7, 10.  N starts at 1, then at NEXT N the STEP value is added to N and then tested against 10 to see if we should keep iterating through the loop.  1 and 10 are the inclusive end-points of the range.

The rules governing FOR-NEXT loops follow the ECMA-55 standards.  Biggest thing there is not being able to jump into the middle of a FOR-block.
ON <value> GOTO <branch1>, <branch2>, ...

The list of input branches is treated as an array of line numbers.  <value> is evaluated, then used as the index into that array to decide where to GOTO.

e.g.

```basic
10 LET N=2
20 ON N GOTO 100,200,300,400
30 STOP
100 PRINT 1;
200 PRINT 2;
300 PRINT 3;
400 PRINT 4
1000 END
```

The output of this program would be " 2  3  4 ".

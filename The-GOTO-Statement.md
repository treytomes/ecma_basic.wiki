```basic
10 GOTO <line #>
```

The line # listed here will be the next statement executed by the interpreter.

This statement contains the first major "enhancement" to the standard:  Rather than accepting just a line number, you can use any numerical expression as a parameter.

e.g.

```basic
10 GOTO 20
20 LET A0=1234
30 GOTO A0
1234 GOTO 10
```

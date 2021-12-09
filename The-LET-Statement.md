LET is used to assign values to variables; either string variables or numeric variables.

String variables are named with a letter followed by "$", e.g. A$, B$, D$.  String variables have a maximum length of 18, as required by the ECMA-55 specification.  This will likely become configurable at some point.

Numeric variables are named with a letter followed by an optional number, e.g. A, B5, P0, P2.

# Examples

```basic
10 LET A=5
20 LET B1=10
30 LET S$="SOME TEXT"
40 END
```
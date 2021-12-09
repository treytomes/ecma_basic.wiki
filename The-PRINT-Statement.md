The PRINT statement sends it's parameters to the standard output stream.

Note that the whitespace between the word "PRINT" and the first parameter is required.  The parameter list can be left off entirely to print a blank line.

Semicolons in the print list are used to concatenate text together.  Commas will move the cursor to the next column.  The terminal is split into 5 columns (# columns will likely be made configurable), with an assumed terminal width of 80 (also will probably become configurable).

The TAB statement is used to move the cursor to a specific column, and is addressed in a separate article.

# Examples

```basic
10 PRINT "HELLO, WORLD!"
15 PRINT
20 PRINT "BACK AT YOU!"
25 PRINT "H";"E";Y";" ";"Y";"O";"U";"!"
30 PRINT "COL1","COL2","COL3","COL4","COL5"
45 PRINT TAB(20);"AQUI!"
50 END
```


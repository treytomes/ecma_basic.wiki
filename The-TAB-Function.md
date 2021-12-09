# From the ECMA-55 Specification

The purpose of the tab-call is to set the columnar position of the current line to the specified value prior to printing the next print-item.  More precisely, the argument of the tab-call is evaluated and rounded to the nearest integer n.  If n is less than one, an exception occurs.  If n is greater than the margin m, then n is reduced by an integral multiple of m so that it is in the range 1 <= n <= m; i.e. n is set to `n - m * INT((n - 1) / m`.

If the columnar position of the current line is less than or equal to n, then spaces are generated, if necessary, to set the columnar position to n; if the columnar position of the current line is greater than n, then an end-of-line is generated followed by enough spaces to set the columnar position of the new current line to n.

# What This Means To You

If the TAB argument is out of range you will get a non-fatal error message dumped to your output stream.  If it's < the current column the cursor will be moved to that column on the next line.  If it's too big it will be trimmed to basically (TAB column % terminal width).

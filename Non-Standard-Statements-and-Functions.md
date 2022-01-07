These language elements are not part of the ECMA-55 standard.  I don't know yet if they're part of the ECMA-116 standard or not.

# SLEEP [milliseconds]

I needed a way to slow down the program execution.  SLEEP seems to be a common enough keyword for this functionality.  It may change later on.

# ASC([string])

Convert the first character of the input string into an ASCII character index.

# POS([haystack],[needle],[index?])

Search the haystack string for the needle string, returning the 1-based string index.

If you provide an index parameter the search will start there.

# MID$([haystack],[index],[length?])

Pull a substring from haystack starting at index.

If you provide a length it will return that many characters, otherwise it will pull the remainder of the string.

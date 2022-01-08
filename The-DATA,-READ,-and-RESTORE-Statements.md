DATA can be used at runtime for whatever you need.

```basic
10 DATA TEST, "THIS IS MORE TEXT",3 ,3.141
20 READ A$,B$,C,D
30 RESTORE
40 END
```

READ will pull the next piece of DATA from your dataset.

RESTORE will move the DATA-pointer back to the beginning of the dataset.
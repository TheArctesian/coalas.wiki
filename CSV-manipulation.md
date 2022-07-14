
### mutating rows

For changing the values just used the standard python array manipulation functions, if you need a reminder on the python syntax follow [this link](https://www.w3schools.com/python/python_arrays.asp)

For example:
Say I am using the testData.csv file

the col headers are

```cs
Timestamp,Price,TradeVolume,TransactionsVolume,HashRate
```

So to add a value Price I can do

```py
Price.append("42069")
```

Remove an element with

```py
Price.pop(index)
```

or

```py
Price.remove("42069")
```

### addCol

To add a col to your CSV file pass a string of the name of your col to the addRow function

```py
addCol('newCol')
```

this will add the col to your headers and init a new array with your col name

```py
newCol = []
```

**Warning**

if you pass a collum Name like `' Tokenized Values '` this string will be parsed into `'TokenizedValues'`. and to mutate the state of it you will need to use the new parsed value.

### remove Col

This function checks if the colName is in the headers and removes it

to call it pass the colName in string format into the function

```py
removeCol('rowName')
```

The same as before please use printHeaders() to check the appropriate col name

### remove Row

Quite self-explanatory it removes row at index `x` with the index starting at 0 like normal arrays

```
removeRow(0)
```

### Sort

This function allows you to sort the entire CSV by one row

The function takes in col name and action either `"acc"` for accenting sort or `"des"` for descending sort

- Example (using testData.csv)

```py
sort(Price, 'acc')
```

=>

```cs
Timestamp,Price,TradeVolume,TransactionsVolume,HashRate
2019-07-02,10579,171482109,373409,59910359
2019-07-01,10738,172764922,336862,61165896
2019-07-03,10805,240430091,397554,61131189
```

### Merge File

This function merges two CSV files together and is currently the only method to work with 2 different CSV files

```py
mergeFile('path to file')
```
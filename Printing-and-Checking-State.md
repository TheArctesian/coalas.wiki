
### Print Headers/ Coloum Names

This function prints the current headers or names of the arrays of each row in array format

If the first line of your CSV file is

```CSV
Timestamp,Price,Trade Volume,Transactions Volume,Hash Rate
```

Then

```py

printHeaders()
```

recommendations
will print out

```py
['Timestamp', 'Price', 'TradeVolume', 'TransactionsVolume', 'HashRate']
```

### Print First Values

The name of this function is kinda bad, if you have recommendations for a better name please go ahead and change it. This function will print out the first three rows

```py
printSmall()
```

will return

```cs
Timestamp,Price,TradeVolume,TransactionsVolume,HashRate
2019-06-27,12933,521683548,361050,57195337
2019-06-28,11133,423175771,407094,57552683
2019-06-29,12374,251088678,356682,59739283
```

If using the testData.csv, can think of it as data.head() in pandas

### Print All Values

This is self-explanatory just prints it in nice formatting

Just use

```
printAll()
```

### RowCSV

This function formats a row into and returns a string with the row in CSV format

If we had a CSV file of:

```
foo,bar,biz
james,lars,kirk
john,paul,george #sorry ringo
gilmour,barret,waters
```

Using the import functions they would be formatted to

```py
foo = ['james', 'john', 'gilmour']
bar = ['lars', 'paul', 'barret']
biz = ['kirk', 'george', 'waters']
```

Now say we wanted the CSV line of the metalica members

```py
metalica = rowCSV(0)
print(metalica)
```

Would give us

```
james,lars,kirk
```

As output, don't know if you want to use this at all but it's there

### HeadCSV

Like the function above this just returns the headers

Using the `testData.csv` file:

```py
head = headCSV()
print(head)
```

would return

```
Timestamp,Price,Trade Volume,Transactions Volume,Hash Rate
```

## Core Functions

### Import Data

To import your file use the function

```py
importData(filename)
```

This will bring all the data from your CSV and initialize them into arrays that are named after your headers.

Example:
If I have a csv file like this:

```csv
timestamp,name of user,action
20-04-2020,the arctesian,sleep
20-04-2069,daniel,deaded
```

after importing the data you will get 3 arrays of

```py
timestamp = ['20-04-2020', '20-04-69']
nameofuser = ['the arctesian', 'daniel']
action = ['sleep', 'deaded']
```

### Create CSV

If you don't have a csv file already you can you the create CSV function to make a new CSV

To do so pass in an array of strings for your col names

```py
colNames = ["foo", "bar", "biz"]
createCSV(colNames)
```

then adding some values to the array and writing like

```py
foo.append("james")
bar.append("lars")
biz.append("kirk")
writeCSV("s.csv")
```

Will output a CSV file of

```cs
foo,bar,biz
james,lars,kirk
```

### Write to file

Writes the current state of your arrays to a file

Pass the file name relative to where you run the file you can get your dir but calling the function

```

listDir()

```

Which will print the current files in your dir

```

listUpDir()

```

Will list the ../ dir or the previous directory. I am writing this on arch btw so I have no clue if this will work on non-unix systems. If you are running windows you deserve it anyways.

To write just call

```py
writeCSV("yourFileName.csv")
```

### Merge File

This function merges two CSV files together and is currently the only method to work with 2 different CSV files

```py
mergeFile('path to file')
```
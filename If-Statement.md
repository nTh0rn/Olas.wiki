If statements in Olas have 4-5 functions.
### If Statement Values
To tell Olas what value your testing, you use the `ifval1` function.

Example:
```
ifval1 5
```

To tell Olas what value your testing your first value against, you use the `ifval2` function.

Example:
```
ifval2 10
```

### If Statement Conditions
To tell Olas what condition to use to test value 2 against value 1, you use the `ifcond` function.

Example:
```
ifcond lt
```

The parameters you can give `ifcond` are:

`lt` - Less Than

`gt` - Greater Than

`eq` - Equal To
### If Statement Action
To tell Olas what to do if the if-statement is true, you use the `ifdo` function.

Example:
```
ifdo print Hello World!
```

If you want it do something if it isn't true, you use the `ifelsedo` function.

Example:
```
ifelsedo print World Hello!
```

### If Statement Example
```
ifval1 5
ifcond lt
ifval2 10
ifdo print 5 is less than 10.
ifelsedo print 5 is somehow not less than 10.
```
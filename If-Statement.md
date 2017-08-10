If statements consist of 4 different functions.

Your first function is `ifval1`. This function is the first parameter you will be testing in your if-statement.

The next function is `ifcond`. This defines what condition the first parameter will be tested against.

The second to last function is `ifval2`. This is what will be tested against the parameter of `ifval1` using the `ifcond` condition.

The last function is `ifdo`. This is what the if-statement will do if its conditions are met.

An optional function is `ifelsedo`, which means that if the conditions were false, then do this instead.

Here is an example script:
```python
ifval1 5
ifcond lt
ifval2 10
ifdo print 5 is less than 10.
ifelsedo print 5 is not less than 10.
```

### ifval1
This function can accept a variable, number, or string as a parameter.

### ifcond
This function can accept either 'lt', 'gt', or 'eq' as a parameter.

Inputting `lt` will set the condition to 'Less Than'.

Inputting `gt` will set the condition to 'Greater Than'.

Inputting `eq` will set the condition to 'Equal To'.

### ifval2
This function can accept a variable, number, or string as a parameter.

### ifdo
This function accepts any other function, along with that function's parameters.

For example:
```python
ifdo print hello!
```

### ifelsedo
This function accepts any other function, along with that function's parameters.

For example:
```python
ifelsedo print hello!
```
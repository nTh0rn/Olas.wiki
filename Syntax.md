Syntax in Olas is very odd.

First off, and **VERY IMPORTANTLY**, all Olas scripts must start off with a blank line.
This is because of compiler limitations. An example script with this is:
```

decvar name
setvar Nick
print I am 
newline
print `name`
print .
```
Notice how the script starts off with a blank space.

Next thing is, functions in Olas can only intake 1-parameter. That is why there are 2 functions for creating a variable, 1 for the variable's name and 1 for the variable's contents.

To plug a variable into a function, you type the variable name and then surround it with the '&#96;' character.

For example:
```

decvar name
setvar Nick
print `name`
```
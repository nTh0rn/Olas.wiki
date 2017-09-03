As-per programming tradition, your first script is printing `Hello World`. However we will also go into more detail about how Olas prints text.

### Printing Text
We use the `print` function to print text.

Example:
```
print Hello World!
```

### Printing Variables
Printing variables is very easy. You surround your variable name with the ' ` ' character.

Example:
```
print `x`
```
### Limitations
One major limitation with Olas, however, is that functions can only accept 1 parameter. For the print-function, this means you cannot print text and variables in the same function.

This means you cannot do this:
```
print Hello `name`!
```
To counteract these limitations, all print-functions print onto the same line. Which means the code above would be:
```
print Hello 
print `name`
print !
```

### Printing Onto New Line
To print onto a new line, you use the `newline` function.

Example:
```
print Line 1
newline
print Line 2
newline
print Line 3
```
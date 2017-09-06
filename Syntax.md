### Formatting your script.
Olas's syntax is very odd.

Every Olas script must start with a blank line.

Example:
```

print Hello world!
```

Olas ignores whatever is in the first line of your script.


Olas also does not handle blank-lines very well. If you wish to have whitespace, make sure you fill in the white-space with a space.

Example:
```

print Understandable,
 
newline
 
print have a good day.
```
If you look, the white-space has a space in it.

### Inputting Parameters
All function will accept normal text-parameters.

Example:
```

print Hello World!
```

You can also give variable-parameters to certain functions. ***NOT ALL FUNCTIONS ACCEPT VARIABLES***

Example:
```

decvar x
setvar Hello World!
print `x`
```
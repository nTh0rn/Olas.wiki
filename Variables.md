Because Olas can intake 1 parameter at a time, setting a variable takes 2 functions. This is because in other languages, making a variable has 2 parameters. You have your variable name, and the its contents.

### Declaring Variable
To declare a variable, you use the `decvar` function.

Example:
```
decvar x
```
This will declare a blank variable called `x`. To set its contents, you must use the `setvar` function.
### Setting Variable
To set a variables contents you use the `setvar` function.

Example:
```
setvar 5
```

### Using both functions
An example of both functions being used is:
```
decvar x
setvar 5
print `x`
```
This would print out `5`
### User Input
If you want the user to input into a variable, you use the `input` function.

Example:
```
input x
```
This will prompt the user to type in the variable's contents.

### Math Variable
Math in Olas is somewhat complex. Also very limited.

***OLAS DOES NOT SUPPORT FLOATING-POINT NUMBERS!***
#### Starting Math Variable
To start a math variable, you use the `mathstart` function.

Example:
```
mathstart x
```
This creates a blank math variable called `x`.
#### Adding To Math Variable
Now to add to `x`, you use the `mathadd` function.

Example:
```
mathstart x
mathadd 2
```
#### Subtracting From Math Variable
Now to subtract from `x`, you use the `mathsub` function.

Example:
```
mathstart x
mathsub 2
```
#### Multiplying Math Variable
Now to Multiply `x`, you use the `mathmult` function.

Example:
```
mathstart x
mathadd 1
mathmult 2
```
The above code adds 4 before `mathmult` because 'mathstart' creates a blank variable. That means if you then multiply it by 2, it would just be `0`.
#### Dividing Math Variable
Now to divide `x`, you use the `mathdiv` function.

Example:
```
mathstart x
mathadd 1
mathdiv 2
```
The above code adds 4 before `mathdiv` because 'mathstart' creates a blank variable. That means if you then divide it by 2, its a divide-by-zero error.

### Example Math Script
```
mathstart x
mathadd 10
mathsub 5
mathadd 3
mathdiv 2
mathmult 8
```
The result of this would be `32`.
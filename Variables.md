To make a variable in Olas you use the `decvar` and `setvar` functions.

`decvar` is used to declare the variable's name. So if I were to make a variabled called 'x' I would do `decvar x`.

`setvar` is used to set the contents of the variable. So if I wanted `x` to be equal to `2`, I'd do `setvar 2`

It is technically possible to use `setvar` not after `decvar`, however doing so could cause confusion when reading through your code so the suggested format is to simply having them right next to each other.
```
decvar x
setvar 2
```

If you would like to reference to a variable in a seperate function, you refer to the variable name in the parameter, and then surround it with the '&#96;' character. For example:
```
print `x`
```
The code above, paired with the `decvar x` and `setvar 2` above it, would print out '2'.


Another form of variable is the `input` variable. This allows the user to input what the variable is equal to.
For example, I could do:
```
input x
```
And it would ask the user to type whatever `x` equals.
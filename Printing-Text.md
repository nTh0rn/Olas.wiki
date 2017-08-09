Printing text in Olas is very easy. All you need are the `print` and `newline` functions.

To print text, use the `print` function, it accepts any string after the function as a parameter.
```
print Hello World!
```
However, We compensate for Olas only being able to have 1 parameter per function by having `print` functions always print on the same line.

This is because you cannot do this:
```
print Hello `name`!
```
Instead you must do:
```
print Hello 
print `name`
print !
```
That is because print functions always print onto the same line.

To get onto a new line, you use the `newline` function.
For example:
```
print Line 1!
newline
print Line2!
```
It is important you never give the `newline` function any parameters, this includes spaces after the function name.
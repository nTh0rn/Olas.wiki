Doing math in Olas is very different than any other programming language.

Because functions only take 1 parameter at a time, math equations are multi-line.

To use math in Olas at all, it must be stored in a variable. You make this variable and start your math chain with the function `mathstart`.

```
mathstart x
```

After that you then can use other various math functions to set what 'x' is equal to.

These functions are:
* `mathadd`
* `mathsub`
* `mathmult`
* `mathdiv`
You use these functions in how they look like they'd be used. Here is an example of setting the variable 'x' equal to '7/3+8-3*9'.
```
mathstart x
mathadd 7
mathdiv 3
mathadd 8
mathsub 3
mathmult 9
mathend
```
You may have noticed that ending function, that tells the compiler that this math variable is over.

One major thing with math in Olas is that is does not follow PEMDAS, or the 'Parenthesis, Exponents, Multiplication, Division, Adding, Subtracting" order. Whatever order you put the functions in, it will do them to that order. Then the next function with apply itself to the previous total.

That means that the total of what the math functions above do, are not the same as following PEMDAS in '7/3+8-3*9'. A good way to imagine it is that Olas does whatever math function is next, then hits the `equals` key on the calculator, and the next function applies itself to the total, after that it then hits `equals` key again ready for the next function to apply itself to the total.

One other thing with the Math functions are that when you do `mathstart`, the variable is always equal to `0` at first. So to start operating on numbers, you must use the `mathadd` function to add a number to start working on.
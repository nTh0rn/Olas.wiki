The goto function is simple. Whatever parameter you feed it, it will go to that line in the script.
However, as you may know if you look at the Syntax page, Olas starts reading code on line 2 of your script. Line 1 of your script must be blank. This means whatever your editor says, Olas is 1-line behind.

For example:
```

print Hello!
newline
Print I am looping!
goto 2
```
Doing the code above would goto the `newline` function, and not the `print Hello!` function, because Olas starts reading from line 2.
The correct use would be:
```

print Hello!
newline
Print I am looping!
goto 1
```
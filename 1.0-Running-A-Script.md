There are 2 ways you can run a script in Olas. The first method is by directly opening `olas.bat` and then navigating to the folder where your script is. The second method is having your script and `olas.bat` in the same folder, and you open it via your command-prompt.
### Opening via `olas.bat`
Open up `olas.bat`. Because it was opened without a parameter, it will give you this screen.
```html
Compiler was started without console parameter.

Please type in the directory to the script you'd like to open.

Commands:
filename.ola (Select script to run)
showdir (Show files in directory)
cd .. (Move up a directory)
cd pathname (Move into a directory)

C:\Wherever\You\Keep\Olas>
```
As you can see, it gives you a terminal. Use the commands it lists to navigate to your script. Once you navigate to your script, type its name. `olas.bat` will then run your script.
### Opening via Terminal
To open via the terminal, open up your command prompt. Then navigate to the folder where you have `olas.bat`. Make sure your script is in the same directory as `olas.bat`.

Now type into command-prompt:
```
olas script.ola
```
Rename `script.ola` to the name of your script. `olas.bat` will then run your script.

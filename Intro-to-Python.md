
# Definitions
Anaconda Prompt    - A terminal with Conda installed. The terminal will have `(base)` before the directory path.\
Conda              - A package manager for Python.\
Directory          - A hierarchical structure of folders.\
Environment        - \
GUI                - \
Keywords           - \
Libraries          - \
IDE                - \
Packages           - \
Python             - \
Spyder             - \
Statements         - \
Terminal           - \
`Text, code block` - Green text denotes code or text that can be directly copied or viewed. If there is text between `< >`, it should be replaced with the correct variable.\
UI                 - \
Variables          - 

# Installing Python
## Install Conda
1. Go to [Miniconda — Anaconda documentation](https://docs.anaconda.com/miniconda/)
   * If you encounter problems with Miniconda an alternative is Conda-Forge, which can be downloaded at [GitHub - conda-forge/miniforge: A conda-forge distribution.](https://github.com/conda-forge/miniforge)

![Screenshot 2024-09-06 150455](https://github.com/user-attachments/assets/323c92b5-2f19-41a0-a33e-79648fc0c8cf)

2. Scroll down to the latest installer links.

![Screenshot 2024-09-06 150508](https://github.com/user-attachments/assets/4a1d00d5-ef4d-423b-a5d5-fb0890f2001c)

3. Download the correct installer for your operating system.
   * For Apple and Linux operating systems, make sure you download the correct installer. To know which one you need for apple computers, click on the `Apple symbol` in the top left hand corner, then click on `About this Mac`, if the processor name contains `Intel`, download the installer with `intel` and `pkg` in the installer name, otherwise get the one with `m1` and `pkg` in the name:

![thumbnail_Schermafbeelding 2024-09-30 om 16 17 07](https://github.com/user-attachments/assets/1337b5ab-2a11-4b29-9706-e3129797a842)
<img width="295" alt="thumbnail_Schermafbeelding 2024-09-30 om 16 16 39" src="https://github.com/user-attachments/assets/e892146d-c609-4aa3-b88b-19a1b978f93d">

4. Once downloaded, open the installer. Agree to the license terms.

![Screenshot 2024-09-06 145045](https://github.com/user-attachments/assets/7fb3eb0e-a618-49ce-b6f9-3a5b27d40b94)

5. After agreeing to the terms, make sure that the option  `Just \space Me \space (recommended)` is selected and click Next.

![Screenshot 2024-09-06 145109](https://github.com/user-attachments/assets/c41d06fc-75de-409a-8115-57ff9d62f8bf)

6. Leave the install location as is, and click Next.

![Screenshot 2024-09-06 145149](https://github.com/user-attachments/assets/e3396c64-2c3b-4438-8d41-843aa9beb0c9)

7. Make sure the following boxes are selected, then click Install.

![Screenshot 2024-09-06 145237](https://github.com/user-attachments/assets/1c05c310-4034-4f98-8aa7-f1cedcd04d94)

8. After installation has finished, click Next. Then uncheck both boxes, then click Finish.

![Screenshot 2024-09-06 153150](https://github.com/user-attachments/assets/3760217c-9ba9-4ff2-aaab-d5340fc0553b)

## Creating a new Conda environment
A conda environment is a separate space with its own collection of packages and libraries. These separate spaces are so that unnecessary packages and libraries won’t interfere with the ones you use.

1. Open the anaconda prompt
   * On Apple computers, Conda is automatically installed in the terminal. Therefor the terminal should be opened instead of the anaconda prompt. To open it, see: https://support.apple.com/en-gb/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/mac

![Screenshot 2024-09-06 153613](https://github.com/user-attachments/assets/39a5f0b5-48f3-477f-9cc8-cbb1dcac0af0)

2. Type in: `conda create -c conda-forge -n Neuro python=3.12 spyder numpy scipy pandas matplotlib`, then press Enter
   * This creates an environment called "Neuro" with the Python version 3.12 and the libraries spyder, numpy, scipy, pandas, matplotlib, and their dependencies installed.

![Screenshot 2024-09-06 153715](https://github.com/user-attachments/assets/f0db7a31-93ba-41e0-b582-df7d36d4e539)

3. When prompted to proceed, type in: `y`, then press Enter
4. Wait for it to finish, then type in: `conda activate Neuro`, then press Enter.
   * This activates the environment, allowing you to work in it.
5. Type in: `conda config --env --add channels conda-forge`, then press Enter.
   * This adds the conda-forge channels as channels, which tend to be faster.
6. Type in: `conda config --env --set channel_priority strict`, then press Enter.
   * This ensures that the conda-forge channel is used after updates in the environment.

## Updating an environment
Updating an environment is necessary when the code you want to run requires it. It is generally only required to update an environment when you want to use new features that come with the updates.
1. Open Anaconda prompt
2. Type in: `conda update -n base conda`
   * This updates conda itself
3. Type in: `conda activate <environment name>`
   * Following this guide: conda activate Neuro
4. Type in: `conda update --all`
   * It is likely that not all packages will be updated to the latest version, due to version conflicts between packages.
   * You can substitute `--all` with the package names of individual packages if you wish to update specific packages.


# Using Python in Spyder
## Opening spyder
Spyder is an IDE, used to easily edit and run scripts.
From command line:
1. Open the anaconda prompt
2. Type in: `conda activate <environment name>`, then press Enter
   * For example: `conda activate Neuro`
3. Type in: `spyder`, then press Enter.

Alternative on Windows:
1. Use the start menu shortcut
   * The name of the shortcut should be `Spyder (<environment name>)`.\
For example: `Spyder (Neuro)`

Once Spyder has started you can follow the guide that appears when Spyder is first booted up to get more familiar with the windows. A rundown of the most important aspects comes next in this guide.

## Spyder’s GUI
The following image displays how Spyder looks, with the most important parts marked and numbered in red.

![Screenshot 2024-09-11 185539](https://github.com/user-attachments/assets/4496dbc1-ca1e-4af9-b1eb-94137f10ba4e)

1. This is the script window. Within this window, you can write and edit your python scripts.
2. This is the IPython Console. Every line of code will be run through this console and the results of the code will be printed in here. You can also directly write code in here, but those lines won’t be saved in a file.
3. This is the variable explorer. This lists all variables currently in memory, with their name, type, size and value.
4. This bar lists the open scripts, making navigation easy. The pair of arrows directly to the right allows you to scroll through the bar.
5. This is the toolbar. The most important icons are the 5 leftmost icons.

![Screenshot 2024-09-11 191226](https://github.com/user-attachments/assets/aa0941c6-06c6-453b-b24d-9b270d567a5d)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. Clicking this icon will create a new script.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. Clicking this icon opens a file manager to open a python file.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c. Clicking this icon will save the current script. \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;d. Clicking this icon will all open scripts. The save icons are only clickable when there have been changes in a script.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;e. Clicking this icon will run the current script.

## Spyder settings
1.	Click on Tools, then Preferences.

![Screenshot 2024-09-11 192108](https://github.com/user-attachments/assets/4a409e96-e021-46ba-a597-89d356fab5de)

2.	This will open the following window:

![Screenshot 2024-09-11 192258](https://github.com/user-attachments/assets/c1072192-0074-480f-8f66-bc595018940c)

3.	In `Appearance` you can change how Spyder looks if you so wish.
4.	Go to `IPython console`. Then to the `Graphics` tab and change the `Backend` to `Automatic`.

![Screenshot 2024-09-11 192518](https://github.com/user-attachments/assets/352a29f8-b848-41a3-9e0b-435be13cc204)

## Python coding basics
When starting with python it is important to use the correct interpunction to avoid unnecessary errors. The most important of these are:
-	The decimal separator is a dot ..
-	The variable separator is a comma ,.
-	Lines with the same indent are considered part of the same group. An indent is generally 4 spaces long.

### Print statement
Once you’ve created your first script, you can type in:
```python
print("Hello World")
```

The `print( )` function prints something to the console. Saving and then running the script will result in the text `Hello World` appearing in the console. Multiple values can be printed by separating them with a comma `,`. For example:
```python
print("Hello World", 1)
```

### Variables
Variables are the main way to store data values and are easily created using your `<variable name>` followed by an equal sign `=` and then the `<value>`.
```python
x=5
y="Hello World"
print(x)
print(y)
```

This code will create the variable x containing the value `5` and the variable y containing the string `Hello World`. Then it will print both variables to the console.
The variable name can contain any alphanumerical symbol and underscore (_A-z_, _0-9_ and _). However, a variable name cannot start with a number. Furthermore, variable names are case sensitive, so a variable named `y` is not the same as a variable named `Y`.
Changing a variable is as simple as reassigning it. For example:
```python
x=5
x="Hello World"
print(x)
```
This will print the text `Hello World` in the console.
Multiple variables can be stored within a single variable by using lists. A list is created by typing a comma `,` separated list between brackets `[ ]`. For example:
```python
x=[1,2,3,4,5]
y=["Hello", "World"]
z=[1, "Hello World"]
```

A specific value of a list can be extracted by indexing the list. A list can be indexed with the use of brackets `[ ]` directly following the variable name, these brackets contain the index number or range. By giving negative integers, the list can be indexed in reverse. A range can be given using the starting point and ending point separated by a colon `:`. **Note that python starts counting at 0, therefor the first element is retrieved by 0 and not 1. Further note that the range ends before the ending point.** For example:
```python
x=[1, 2, 3, "Hello", "World"]
print(x[0]) #this prints 1
print(x[-1]) #this prints World
print(x[1:3]) #this prints the list [2, 3]
print(x[-3:-1]) #this prints the list [3, “Hello”]
```

### Variable types
In python a variable can have one of several types. The most important of these are:
* String: used for text values
  * All character within quotes. `" "` or `' '`. Can also be triple quotes for multiline strings `""" """` or `''' '''`.
  * Printing a new line in a single line string can be done with `\n`.
    * For example: `"Hello\nWorld"` will print both words on separate lines.
  * Denoted with `str`
* List: used for multiple data points in a single variable
  * A comma separated list of variables within `[ ]`. These lists can contain lists.
  * Denoted with `list`
* Integer: used for whole numbers
  * All whole numbers, both positive, negative and 0
  * Denoted with `int`
* Float: used for decimal numbers
  * All decimal numbers
  * Denoted with `float`
* Boolean: true or false
  * Used with `True` of `False`
  * Denoted with `bool`
* NoneType: denotes that the variable has no type, and in most cases is empty
  * Used with `None`
  * Denoted with `NoneType`

By using the `type( )` function, you can discern the type of a variable. For example:
```python
x="Hello World"
print(type(x))
```
Saving and running this will result in str appearing in the console.

Furthermore, variable types can be changed. For example:
```python
x=str(5) # x will be "5"
y=int("2") # y will be 2
z=float(9) #z will be 9.0
```
To be able to do this, it needs to be possible. For example, the next line of code will give a `TypeError`.
```python
list(3)
```

Note that python uses a dot `.` as decimal separator and not a comma `,`.
```python
float("9,1") # this will not work
float("9.1") # this will work
```

### Comments
In python, everything after an `#` will be ignored. For example:
```python
x=5
#x="Hello World"
print(x)
```
Saving and running the script now, will result in the number `5` appearing in the console and not `Hello World`.
Another method to create comments is through strings. Strings that aren’t assigned to a variable won't impact how the code is ran. This includes multiline strings. For example:
```python
"This counts as a comment"
"""This 
counts as a 
comment as well"""
```

### If-statement
If statements are important for conditional code. For the comparisons within if statements, logical conditions are used. These conditions include:
* Equals: x`==`y
* Not equals: x`!=`y
* Less than: x`<`y
* Less than or equal to: x`<=`y
* Greater than: x`>`y
* Greater than or equal to: x`>=`y

If statements consist out of the `if` keyword, followed by the logical conditions with a colon `:` and the code indented on the next line. For example:
```python
x=5
y=4
if x>y:
    print("x is greater than y")
```

Indentations normally consist out of 4 spaces. Spyder automatically adds these on the next after a colon :. All code following the colon : with the same indent is part of the if statement.
If statements can be expanded by the `elif` and `else` keywords. `elif` adds a different condition to the if statement and `else` adds a condition that is used when none of the `if` or `elif` conditions are met. For example:
```python
x=5
y=6
if x>y:
    print("x is greater than y")
elif x<y:
    print("x is smaller than y")
else:
    print("x is equal to y")
```

Python checks the conditions top to bottom. Once a condition has been fulfilled, the remaining conditions are not checked. For example, this only prints the first print statement, and not the second:
```python
x=9
y=9
if x==y:
    print("x is equal to y")
elif x>=y:
    print("x is greater or equal to y")
```

You can also use keywords when you need multiple comparisons in the same if statement. These keywords include:
* `and`
  * Both conditions need to be true
* `or`
  * One of the conditions needs to be true
* `not`
  * The condition needs to be false
For example:
```python
x=13
y=7
z=9
if x>y and x>z:
    print("x is greater than y and greater than z")
```
```python
x=5
y=7
z=3
if x>y or x>z:
    print("x is greater than y or x is greater than z")
```
```python
x=5
y=7
if not x>y:
    print("x is not greater than y")
```

Lastly, if you wish to have an empty if statement, you can use the `pass` keyword. This keyword also works for other statements such as for loops, while loops and functions. For example:
```python
x=5
y=7
if x<y:
    pass
```

### For loops
If you need to execute a set of code multiple times or over a sequence you can use a for loop. For loops are initiated with the `for` keyword, followed by a variable, the `in` keyword, a sequence and a colon `:`. The looped code follows on the next line with an indentation.
Sequences can be set up in several manners.
* With a list
  * For example: `[1, 2, 3, 4, 5]`
* With the `range( )` function
  * The `range( )` function can take up to 3 integers. The starting point, ending point, and the step size.
  * Passing only one integer sets the starting point at 0, the step size to 1 and the ending point to the given integer.
    * For example: `range(5)` gives the range `0 1 2 3 4`
    * Note that the range starts at 0 and ends at 4. **This is because python starts counting at 0 and not at 1.**
  * Passing two integers sets the starting point to the first integer, the ending point to the second integer and the step size to 1.
    * For example: `range(1, 6)` gives the range `1 2 3 4 5`
  * If a third integer is given that integer defines the step size.
    * For example: `range(1, 7, 2)` gives the range `1 3 5`
  * The `len( )` function is often combined with the `range( )` function. The `len( )` function returns the length of a given variable.
    * For example: `range(len([4,5,6]))` gives the range `0 1 2`
* With a string
    * Python handles a string as a sequence of characters and can therefore be looped through.
Examples:
```python
animals=["cat", "dog", "horse"]
#This for loop prints all the animals by assigning each animal sequentially to the x variable.
for x in animals:
    print(x)
#This loop prints the range 0 1 2.
for x in range(len(animals)):
    print(x)
#This loop prints the letters of cat separately
for x in animals[0]:
    print(x)
```

### While loops
A while loop loops through a set of code until the given condition is met. These conditions use the same logic and keywords as the if statement. A while loop is initiated by the while keyword, followed by the condition and a colon :. The looped code follows on the next line with an indentation. For example:
```python
x=1
while x<6:
    print(x)
    x+=1 #x+=1 is the same as writing x=x+1
```
  
**Note that if line 4 is not included the condition for the while loop is never met and therefor the loop will run forever.** If this happens, you can click on the `red square` visible in the top right of the console or by pressing `ctrl+c` (`cmd+c` on Apple computers).

![Screenshot 2024-09-11 204442](https://github.com/user-attachments/assets/f8550815-0ffe-4538-8135-c7be00257619)

Another way to implement a stop in a while is using the `break` statement. This keyword also works for `for` loops. For example:
```python
x=1
while True:
    print(x)
    if x==5:
        break
    x+=1
```
 
You can also stop the current iteration while continuing the loop with the `continue` statement. This keyword also works for for loops. For example:
```python
x=0
#This loop will print the sequence 1 2 4 5
while x<6:
    x+=1
    if x==3:
        continue
    print(x)
```

Just like an if statement, the while loop can be combined with the `else` statement as well. However, the difference is that the `else` statement will always be run if the condition for the while loop is met. For example:
```python
x=1
#This loop will print the sequence 1 2 3 4 5. Followed by the text End of the loop
while x<6
    print(x)
    x+=1
else:
    print("End of the loop")
 
x=0
#This loop will only print the sequence 1 2 3 4 5
while True:
    x+=1
    if x==6:
        break
   print(x)
else:
    print("End of the loop")
```

### Creating Functions
Functions are useful when you need to repeatedly call the same set of code in multiple different places. These sets of code are only run when the function is called.
A function can be created by the `def` keyword, followed by the function name, with the variables in brackets `( )` directly following the name, and a colon `:`. Variables are not mandatory. For example:
```python
def my_function():
    print("Hello World from a function!")
```
This has created a function, but it hasn’t done anything yet. To use a function, it needs to be called as follows:
```python
def my_function( ):
    print("Hello World from a function!")

my_function()
```
Note that the function needs to be defined first before it can be called.
Another example of a function with arguments:
```python
def my_function(string_argument):
    print("Hello " + string_argument + "!")
 
my_function("World") #This prints Hello World!
```

You can add more arguments by separating them with a comma `,`. Note that when calling the function, you need to pass the correct number of arguments to it. You can also assign specific values to specific variables by directly setting them. For example:
```python
def my function(arg1, arg2, arg3):
    print(arg1)
    print(arg2)
    print(arg3)

my_function(1,2,3) #this prints 1 2 3
my_function(arg1=3, arg2=1, 2) #this prints 3 1 2
my_function(1) #this gives a TypeError. my_function(1,2,3,4) would give a TypeError as well.
```

When you do not know how many arguments the function will receive, you can use arbitrary arguments with an asterisk `*` followed by the variable name. For example:
```python
def my_function(*args):
    for argument in args:
        print(argument)

my_function(1,2,3,4,5) #this prints 1 2 3 4 5
my_function(1) #this prints 1
my_function("Hello World!") #this prints Hello World!
```

Arguments can also be assigned a default value when the function is created. This way the argument doesn’t need to be set when the function is called. For example:
```python
def my_function(arg1="Hello World!"):
    print(arg1)

my_function() #this prints Hello World
my_function(2) #this prints 2
```


### Classes
Classes are meant to bundle variables and functions together. This is especially useful for GUIs.
A class can be created by the `class` keyword, followed by the class name, brackets `( )` and a colon `:`. Within the brackets you can add a typing for the class, but this is not important for now. For example:
```python
class my_class():
    x=5
    def my_function1(arg1):
        print(arg1)

print(my_class.x)
my_class.my_function1("Hello World!")
```
Running this, will print `5` and `Hello World!` into the console. Variables created starting with `self`. can be used anywhere inside the class.
A special function you can add to a class is the `__init__` function. This function is run automatically when the class is created, and arguments for the class can be added here. For example:
```python
class my_class():
    def __init__(self, arg1, arg2):
        self.x=arg1
        self.y=arg2
    def my_function1(self):
        print(self.y)
 
my_created_class=my_class(5, "Hello World")
print(my_created_class.x)
my_created_class.my_function1()
```

### Installing libraries
New libraries can easily be installed via pip. This command can be used in both spyder console and the Anaconda terminal. When used in the terminal, make sure you have the correct environment activated. An example to install the library `NumPy`:
```python
pip install numpy
```

### Importing libraries
Libraries contain premade functions and can be imported using the import keyword. A function from a library can be called by `<library name>.<function name>` For example:
```python
import random
print(random.randint(1, 10)) #this prints a random integer from 1 to 10 (including end points)
```

You can also import specific functions from libraries using the `from` keyword and rename the library name when importing using the `as` keyword. For example:
```python
import random as rnd
from random import randint
print(rnd.randint(1,10))
print(randint(1.10))
```

### Importing data

### Plotting data

# Creating a GUI with PyQt5
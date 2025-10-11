---The [Creating a GUI with PyQt5](https://github.com/LukSullock/SpikeAnalysis/wiki/Intro-to-Python#creating-a-gui-with-pyqt5) chapter will be getting screenshots of the widgets in the future---


# Definitions
Anaconda Prompt    - A terminal with Conda installed. The terminal will have `(base)` before the directory path.\
Conda              - A package manager for Python.\
Directory          - A hierarchical structure of folders.\
Environment        - A bundle of packages.\
File extensions    - Denotes what type of file it is. By default these are not visible on windows.\
Function           - Written code designed to handle a specific task.\
GUI                - Graphical User Interface. An interface with visual indicators to manage interactions.\
Keywords           - Keywords with specific functions in Python code.\
Library            - A bundle of Python functions.\
Module             - A Python file meant to be imported in another file.\
IDE                - Integrated Development Environment. A software application meant to help with coding.\
Packages           - A bundle of Python modules.\
Python             - A general purpose high-level programming language aimed at readability.\
Spyder             - An IDE\
Statements         - Python instructions with a specific task.\
Terminal           - A text based window. Used to write and execute commands, and view outputs.\
`Text, code block` - A code block denotes code or text that can be directly copied or viewed. If there is text or code between `< >`, it should be replaced with the correct variable.\
UI                 - User Interface. The appearance of a GUI.\
Variables          - Containers for storing data values.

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

The `print( )` function prints something to the console. Saving and then running the script will result in the following console output:
```
Hello World
```

Multiple values can be printed by separating them with a comma `,`. For example:
```python
print("Hello World", 1)
```
This will result in the following console output:
```
Hello World 1
```

### Variables
Variables are the main way to store data values and are easily created using your `<variable name>` followed by an equal sign `=` and then the `<value>`.
```python
x=5
y="Hello World"
print(x)
print(y)
```

This code will create the variable x containing the value `5` and the variable y containing the string `Hello World`. Then it will print both variables to the console as follows:
```
5
Hello World
```

The variable name can contain any alphanumerical symbol and underscore (_A-z_, _0-9_ and _). However, a variable name cannot start with a number. Furthermore, variable names are case sensitive, so a variable named `y` is not the same as a variable named `Y`.
Changing a variable is as simple as reassigning it. For example:
```python
x=5
x="Hello World"
print(x)
```
The console output will then be as follows:
```
Hello World
```

Multiple variables can be stored within a single variable by using lists. A list is created by typing a comma `,` separated list between brackets `[ ]`. For example:
```python
x=[1,2,3,4,5]
y=["Hello", "World"]
z=[1, "Hello World"]
```

A specific value of a list can be extracted by indexing the list. A list can be indexed with the use of brackets `[ ]` directly following the variable name, these brackets contain the index number or range. By giving negative integers, the list can be indexed in reverse. A range can be given using the starting point and ending point separated by a colon `:`. Leaving either side of the colon empty means to index to the end of that side.\
**Note that python starts counting at 0, therefor the first element is retrieved by 0 and not 1. Further note that the range ends before the ending point, so if you want to iterate over the first 3 elements, you can use [0:3].**\
For example:
```python
x=[1, 2, 3, "Hello", "World"]
print(x[0])
print(x[-1])
print(x[1:3])
print(x[-3:-1])
print(x[3:])
```
This will print the following in the console:
```
1
World
[2, 3]
[3, 'Hello']
['Hello', 'World']
```

A different way to store items within a list is by using a dictionary, or dict for short. A dict can be created by using curly brackets `{ }`. The difference between a dict and a list is that a dict makes use of `key:value` pairs. Which means that every value stored within the dict is connected to a key value.
For example:
```python
datatype = "SpikerBox"
data = [1, 2, 3, 4, 5]
fulldata = {"Datatype": datatype,
                  "Data": data}
print(fulldata)
```
A dict is printed as follows:
```
{'Datatype': 'SpikerBox', 'Data': [1, 2, 3, 4, 5]}
```

This creates the dict fulldata with the `key:value` pairs `"Datatype":"SpikerBox"` and `"Data":[1, 2, 3, 4, 5]`. To retrieve a value stored within a dict, you need to index it using the linked key. Note that you cannot index on positions, only on the keys themselves. To retrieve the data for example:
```python
print(fulldata["Data"])
```
This will print the following:
```
[1, 2, 3, 4, 5]
```

You can add more `key:value` pairs after initiation as well by setting a new indexed position:
```python
fulldata["Time"] = [0.1, 0.2, 0.3, 0.4, 0.5]
print(fulldata["Time"])
```
This will print:
```
[0.1, 0.2, 0.3, 0.4, 0.5]
```

### Variable types
In python a variable can have one of several types. The most important of these are:
* Integer: used for whole numbers
  * All whole numbers, both positive, negative and 0
  * Denoted with `int`
* Float: used for decimal numbers
  * All decimal numbers
  * Denoted with `float`
* String: used for text values
  * All character within quotes. `" "` or `' '`. Can also be triple quotes for multiline strings `""" """` or `''' '''`.
  * Printing a new line in a single line string can be done with `\n`.
    * For example: `"Hello\nWorld"` will print both words on separate lines.
  * A special case of strings are so-called f-strings. They are used by typing an `f` before the quotes and can take a variables within curly brackets inside the quotes. Those variables will be converted into strings.
    * For example: `x = f'Hello {[1,2,3]}'` will give the variable x of type string with the value `"Hello [1,2,3]"`. [1,2,3] can be replaced by any variable.
  * Denoted with `str`
* Boolean: true or false
  * Used with `True` or `False`
  * Denoted with `bool`
* NoneType: denotes that the variable has no type, and in most cases is empty
  * Used with `None`
  * Denoted with `NoneType`
* List: used for multiple data points in a single variable.
  * A comma separated list of variables within `[ ]`. These lists can contain lists.
  * Denoted with `list`
* Dictionary: used for multiple data points attached to a key value in a single variable.
  * A list of key:value pairs created within `{ }`. Dictionaries within dictionaries are possible.
  * Denoted with `dict`

By using the `type( )` function, you can discern the type of a variable. For example:
```python
x="Hello World"
print(type(x))
```
This will result in the following console output:
```
<class 'str'>
```

Furthermore, variable types can be changed. For example:
```python
x=str(5)
y=int("2")
z=float(9)
print(type(x), x)
print(type(y), y)
print(type(z), z)
```
This will print the following:
```
<class 'str'> 5
<class 'int'> 2
<class 'float'> 9.0
```
To be able to do this, it needs to be possible. For example, the next line of code will give a `TypeError`.
```python
list(3)
```
When Spyder runs into an error in the code, it will result in a traceback and causes the code to exit. Later in this guide there will be more on tracebacks. For now you can ignore the details of it. The full traceback will look as follows in the console (Note that in the console it will be partly coloured text):
```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Cell In[2], line 1
----> 1 list(3)

TypeError: 'int' object is not iterable
```

Note that python uses a dot `.` as decimal separator and not a comma `,`.
```python
float("9.1")
float("9,1")
```
This will give a `ValueError` at the second line (you don't have to understand tracebacks yet):
```
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
Cell In[4], line 2
      1 float("9.1")
----> 2 float("9,1")

ValueError: could not convert string to float: '9,1'
```

### Comments
Almost always in python, everything after an `#` will be ignored. For example:
```python
x=5
#x="Hello World"
print(x)
```
Running the script will result in the following console output:
```
5
```
An example for an exception for when this is not ignored, is the `# -*- coding: utf-8 -*-` part that is found at the top of a python file. This line, when on either the first or second line, determines the text encoding, and can be ignored. Don't delete it though.

Another method to create comments is through strings. Strings that aren’t assigned to a variable won't impact how the code is ran. This includes multiline strings. For example:
```python
"This counts as a comment"
"""This 
counts as a 
comment as well"""
```

### If-statement
If statements are important for conditional code. For the comparisons within if statements, logical conditions are used most often. These conditions include:
* Equals: x`==`y
* Not equals: x`!=`y
* Less than: x`<`y
* Less than or equal to: x`<=`y
* Greater than: x`>`y
* Greater than or equal to: x`>=`y
Other things that can be used as the if statement condition are values, where a 0-value equates to `False`, while non-0-values equate to `True`. Lastly, there are some keywords that can be used, like the `in` keyword, to check if a value is within another value.

If statements consist out of the `if` keyword, followed by the logical conditions with a colon `:` and the code indented on the next line. For example:
```python
x=5
y=4
if x>y:
    print("x is greater than y")
```
The console output for this is as follows:
```
x is greater than y
```

Indentations normally consist out of 4 spaces. Spyder automatically adds these on the next after a colon `:`. All code following the colon `:` with the same indent are part of the if statement.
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
This gives the output:
```
x is smaller than y
```

Python checks the conditions top to bottom. Once a condition has been fulfilled, the remaining conditions are not checked. For example, this only prints the first print statement, and not the second:
```python
x=1
y=2
z=[1,2,3,4]
if x in z:
    print("x is included in z")
elif y in z:
    print("y is included in z")
```
The console output for this is just:
```
x is included in z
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
Gives:
```
x is greater than y and greater than z
```
```python
x=5
y=7
z=3
if x>y or x>z:
    print("x is greater than y or x is greater than z")
```
Gives:
```
x is greater than y or x is greater than z
```
```python
x=5
y=7
if not x>y:
    print("x is not greater than y")
```
Gives:
```
x is not greater than y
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
For example:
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
Gives the output:
```
cat
dog
horse
0
1
2
c
a
t
```

Another way to use for loops are with so called 1-line for loops. These are made by placing an iterator followed by the for keyword, then the iterator, the in keyword, and lastly the iterable. For example:
```python
numberlist = [7, 4, 6, 2, 4, 1, 8]
[print(x) for x in numberlist]
```
This will print every value in the variable numberlist, and gives a list as output:
```
7
4
6
2
4
1
8
Out[13]: [None, None, None, None, None, None, None]
```

Note that the number between the brackets `[ ]` after `Out` varies depending how many times you ran something through the console.

These kind of for loops are especially useful when either calling functions multiple times with potentially different inputs, like in the example above, or to create a variable with the list type. For example:
```python
x = [ii for ii in range(10)]
print(x)
```
This creates a variable x containing the list of the integers 0 to 9, and will print the following:
```
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### While loops
A while loop loops through a set of code until the given condition is met. These conditions use the same logic and keywords as the if statement. A while loop is initiated by the while keyword, followed by the condition and a colon :. The looped code follows on the next line with an indentation. For example:
```python
x=1
while x<6:
    print(x)
    x+=1 #x+=1 is the same as writing x=x+1
```
This gives the output:
```
1
2
3
4
5
```
  
**Note that if line 4 is not included the condition for the while loop is never met and therefor the loop will run forever.** If this happens, you can click on the `red square` visible in the top right of the console or by pressing `ctrl+c` (`cmd+c` on Apple computers).

![Screenshot 2024-09-11 204442](https://github.com/user-attachments/assets/f8550815-0ffe-4538-8135-c7be00257619)

Another way to implement a stop in a while is using the `break` statement. This keyword also works for for loops. For example:
```python
x=1
while True:
    print(x)
    if x==5:
        break
    x+=1
```
This gives the output:
```
1
2
3
4
5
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
This gives the output:
```
1
2
4
5
6
```

Just like an if statement, the while loop can be combined with the `else` statement as well. However, the difference is that the `else` statement will always be run if the condition for the while loop is met. For example:
```python
x=1
#This loop will print the sequence 1 2 3 4 5. Followed by the text End of the loop
while x<6:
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
This will output the following:
```
1
2
3
4
5
End of the loop
1
2
3
4
5
```

An example of a for loop, if statement, 1-line for loops and a while loop from the Spike Analysis Tool can be found at line 308 by default in GUIMain.py, with added comments. This code snippet is located within the function to load in data, and checks for specific values in the history of a dataset.
```python
for his in self.history: #for loop to iterate over the history of a dataset stored in self.history
    if "cut-off" in his: #check for a cut-off threshold in the current history item
        #If a cut-off threshold has been found, parse the string to get the cut-off value out of it.
        cutoff_thresh=int(his.split(": ")[-1])
        #Then check the checkbox for the cut-off value in the GUI
        self.ch_cutoff.setChecked(True)
        #Lastly, set the value in the GUI to the found value
        self.sp_cutoff.setValue(cutoff_thresh)
    elif "thresholds" in his: #If the history item was not for a cut-off threshold, check if it was for general thresholds instead.
        #Clear the thresholds in the GUI
        while self.sps_thresholds: #While loop, since it can be an arbitrary amount of thresholds
            self.RemoveThreshold() #Call the function that handles removing a threshold
        #Parse the string to get the threshold values
        thrstring=his.split(": ")[-1] #Get the relevant data
        thresholds=[int(float(val)) for val in thrstring.split(", ")] #convert the string data to individual float values using a 1-line for loop
        [self.AddThreshold() for _ in range(len(thresholds))] #1-line for loop to add the necessary amount of thresholds in the GUI
        [self.sps_thresholds[ii].setValue(val) for ii, val in enumerate(thresholds)] #1-line for loop to set all the thresholds in the GUI to the correct value
    elif "recurrence" in his: #As a last check, check if the history item was for the recurrence value
        recurrence=float(his.split(": ")[-1]) #Parse the string to get the value
        self.dsp_recurrence.setValue(recurrence) #Set the value in the GUI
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
This outputs:
```
Hello World from a function!
```
Note that the function needs to be defined first before it can be called.
Another example of a function with arguments:
```python
def my_function(string_argument):
    print("Hello " + string_argument + "!")
 
my_function("World")
```
This prints the following:
```
Hello World
```

You can add more arguments by separating them with a comma `,`. Note that when calling the function, you need to pass the correct number of arguments to it. You can also assign specific values to specific variables by directly setting them. For example:
```python
def my_function(arg1, arg2, arg3):
    print(arg1)
    print(arg2)
    print(arg3)

my_function(1,2,3)
my_function(2, arg3=3, arg2=1)
my_function(1)
```
This gives the output (Still no need to know how to read the traceback):
```
1
2
3
2
1
3
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Cell In[25], line 8
      6 my_function(1,2,3)
      7 my_function(2, arg3=3, arg2=1)
----> 8 my_function(1)

TypeError: my_function() missing 2 required positional arguments: 'arg2' and 'arg3'
```

Arguments can also be assigned a default value when the function is created. This way the argument doesn’t need to be set when the function is called. For example:
```python
def my_function(arg1="Hello World!"):
    print(arg1)

my_function()
my_function(2)
```
This prints:
```
Hello World!
2
```
Note that arguments with a default value should be placed after the arguments without a default value.

An example of a function from the Spike Analysis tool looks as follows. This code snippet can be found at line 345 in SpikeFunctions.py by default. The function calculates auto- and cross-correlations between 2 spikesets. The triple quote block directly following the function definition is called a doc-string. A doc-string is meant to give an explanation of what the code does, and what the inputs and outputs are. The argument `preinterval` is not defined within the doc-string, since it is not in use currently. Some comments have been added/removed/changed.
```python
def cross_correlate(spikeset1, spikeset2, interval, binsize, preinterval=0):
    """
    Function to calculate cross-correlation.
    Giving the same spikeset twice will calculate auto-correlation.

    Parameters
    ----------
    spikeset1 : list of int
        First set of spike timings in frames.
    spikeset2 : list of int
        Second set of spike timings in frames.
    interval : int
        Interval in frames to calculate cross-correlation in.

    Returns
    -------
    cross : numpy.array
        Array containing the amount of spikes at a given relative datapoint.

    """
    cross = np.zeros(int(2*interval+1), 'd') #Prepare an array filled with zeros
    startint=0 #Variable that denotes the index at which the spike search is started
    for spike in spikeset1: #Iterate over every spike in the first spikeset
        ii=startint #Set the iterator
        #Look for the index of the first spike in spikeset2 that is within the given interval
        while ii<len(spikeset2) and spikeset2[ii]-spike<-max(preinterval, interval):
            ii+=1
        startint=ii #Update startint to skip values that are certain to be outside the interval of the next spike
        #Add spikes to the correct bins
        while ii<len(spikeset2) and spikeset2[ii]-spike<=max(preinterval, interval):
            cross[int(spikeset2[ii]-spike+interval)]+=1 #Change interval to preinterval when implementing variable interval sizes on both sides
            ii+=1
    return cross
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
This gives the following output:
```
5
Hello World
```

### Try-except statement
The try statement lets you test a code block for errors and use those errors to determine what happens next. An example of a try-except statement from the Spike Analysis Tool code (within the OpenRecording function in SpikeFunctions.py) is as follows, with some added comments:
```python
filename = "Strijder.wav" #Normally an input of the function

markername =f"{filename[:-4]}-events.txt" #Line 67 by default. Determines the name of the marker file
markerfile=os.path.join(folder, markername) #Create a path to the marker file

try: #Line 83 by default. Not every data file has an accompanied marker file, so a FileNotFoundError can be expected.
    with open(markerfile, encoding="utf8") as csvfile: #with open( ) opens a file and closes it automatically once the code goes out of the with block.
        markersCSV=np.genfromtxt(csvfile, delimiter=',') #Store the information in the file in a variable. The marker files are formatted as comma separated lists.
except FileNotFoundError: #If the file does not exist, Python will raise a FileNotFoundError, which will be caught and handled by the except statement.
    nomarker=[traceback.format_exc()] #Pass along the traceback, since it is nice to do so, but not always needed
    markersCSV=[] #Empty marker list
```
In this code a marker file is being tried to open, this file is not present for every data file, however, so when it cannot find the file a FileNotFoundError will be raised. Normally, this would result in the code to crash and stop working, with the try-except statement, this error will be caught with the `except FileNotFoundError:` part, and the code in the except block will be ran instead of the remainder of the code in the try block. Note that the code up until the line that gave the error will be ran and then the code in the except block only if there was an error.

There are a two main ways to determine the name of the error you want to catch, the first is by looking it up on the internet, the second is by running your code, knowing it will crash and then reading the traceback.\
An example of a traceback you have seen earlier in this guide, during the function section, is:
```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Cell In[25], line 8
      6 my_function(1,2,3)
      7 my_function(2, arg3=3, arg2=1)
----> 8 my_function(1)

TypeError: my_function() missing 2 required positional arguments: 'arg2' and 'arg3'
```
The structure is important to note, in Spyder the traceback starts with a line of red dashes `-`. Directly underneath this is the type of the error in red, followed by the text `Traceback (most recent call last)`. After this the function calls will be displayed, with the lines at which the errors occurred marked. In this case the call was from `Cell In[25], line 8`, which means the 25th input in the console at line 8. After the function calls, the error will be listed again, but this time with more details about what caused the error. This is a simple error caused by a function call missing 2 required arguments, named `arg2` and `arg3`.

Here is an example of a more complex traceback, caused by removing the try-except statement at line 83 (by default) in the OpenRecording function in SpikeFunctions.py and trying to import grasshopper_doublespike.wav, a dataset without a marker file. File locations have been censored:
```
---------------------------------------------------------------------------
FileNotFoundError                         Traceback (most recent call last)
File c:\<file location>\spikeanalysis\modules\GUI\GUIMain.py:104, in Main.__init__.<locals>.<lambda>()
    102 self.Btn_Next.clicked.connect(self.NextTab)
    103 self.Btn_Previous.clicked.connect(self.PreviousTab)
--> 104 self.btn_import.clicked.connect(lambda: self.LoadData(True))
    105 self.actionImport_file.triggered.connect(lambda: self.LoadData(False))
    106 self.btn_savefilt.clicked.connect(lambda: self.SaveData("filt"))

File c:\<file location>\spikeanalysis\modules\GUI\GUIMain.py:268, in Main.LoadData(self, plotloadeddata)
    266 direc=os.path.dirname(file)
    267 #filename is called in GUIFunctions, and data is set within GUIFunctions as well
--> 268 nomarker=GUIFunctions.ImportData(self, direc)
    269 self.history=list(self.history)
    270 if nomarker:

File c:\<file location>\spikeanalysis\modules\GUI\GUIFunctions.py:33, in ImportData(self, directory)
     32 def ImportData(self, directory):
---> 33     self.data, self.clusters, self.markers, self.time, self.framerate, self.datatype, self.history, self.identifier, self.channels, nomarker=SpikeFunctions.OpenRecording(directory, self.filename)
     34     return nomarker

File c:\<file location>\spikeanalysis\modules\analysis\SpikeFunctions.py:84, in OpenRecording(folder, filename)
     82 nomarker=False
     83 #try:
---> 84 with open(markerfile, encoding="utf8") as csvfile:
     85         markersCSV=np.genfromtxt(csvfile, delimiter=',')
     86 #except FileNotFoundError:
     87 #    nomarker=[traceback.format_exc()]
     88 #    markersCSV=[]
     89 #setup data from import .wav file

FileNotFoundError: [Errno 2] No such file or directory: 'C:/<file location>/SpikeAnalysis/data\\grasshopper_doublespike-events.txt'
```
Here you can see multiple function calls, starting with the function call resulting from the function attached to the data import button. Since this is from a file, you can see the file it is located in, followed by a colon and the line number. If you click on this, you will jump to the displayed line in the file editor in Spyder. This first function call calls the function `self.LoadData(True)`, since this is the marked part of the traceback in this part of the stack. The next call is within the same file, but at line 268 and the function call that is marked is `GUIFunctions.ImportData(self, direc)`. In this way you can track the entire error to the first function that has been called which produced the error. Generally, the first and last function calls of the traceback are the most insightful. For this traceback, the error makes it easy to determine the cause of which states that the file searched for has not been found. In this case, the solution is to implement a way to safeguard against datasets that do not have a marker file, which can be easily done with a try-except statement.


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
For me it gave the following output:
```
4
```

You can also import specific functions from libraries using the `from` keyword and rename the library name when importing using the `as` keyword. For example:
```python
import random as rnd
from random import randint
print(rnd.randint(1,10))
print(randint(1,10))
```
With my output looking like:
```
3
5
```

### Importing data
To be able to use data it needs to be imported into python. The most common file types are listed below with examples.
#### Csv
```python
import pandas as pd
data=pd.read_csv(<path to file>, header=None)
```
`<path to file>` must be a string and if you have a header in the csv file, omit the `header` argument. Column names can be added by passing the `names` argument. The argument takes a list of strings, for example `["first", "second", "third"]`. With the `nrows`, `usecols`, and `skiprows` arguments, you can select which rows and columns you want to import.

#### Excel
```python
import pandas as pd
data=pd.read_excel(<path to file>, sheetname="sheet1")
```
Importing an excel file is almost the same as importing a csv file, but with the `sheetname` argument, leaving this empty takes the first sheet.

#### Txt
```python
import pandas as pd
data=pd.read_table(<path to file>)
```
`<path to file>` must be a string.

#### Wav
```python
from scipy.io import wavfile
samplerate, data = wavfile.read(<path to file>)
```
`<path to file>` must be a string.

### Plotting data
Plotting can be done using the `plot( )` function inside `matplotlib.pyplot`. This function will draw lines between the given points. The first argument passed through is a list of the x-coordinates of the points and the second argument is a list of the y-coordinates of the points. Not passing any x-coordinates will result in them being set to index numbers, starting at 1. You can plot multiple lines in the same figure by passing multiple sets of coordinates or by calling the `plot( )` again with the second set of coordinates. Other useable arguments include `color`, `linewidth`, `marker`, `markersize`, `line` and `linestyle`. Labels can be set with `plt.xlabel( )` and `plt.ylabel( )`. Legends can be added to any plot with `plt.legend( )`.
```python
import matplotlib.pyplot as plt

x1=[0, 3, 5]
y1=[0, 9, 7]
x2=[0, 3, 5]
y2=[5, 7, 3]
y3=[8, 3, 5, 7, 2]

plt.plot(x1, y1, x2, y2)
plt.plot(y3)
plt.title("Example plot")
plt.xlabel("x-coordinates")
plt.ylabel("y-coordinates")
plt.show()
```
![Screenshot 2024-10-25 122716](https://github.com/user-attachments/assets/61b4b960-321e-4ef5-97ab-f959db95ef48)

To draw multiple plots in the same window you can use the function `plt.subplot( )`. This function takes three arguments, the first is the number of rows, the second is the number of columns, and the third is in which subplot you will be plotting. `plt.suptitle( )` can be used for a title above all graphs.
```python
import matplotlib.pyplot as plt

x1=[0, 3, 5]
y1=[0, 9, 7]
x2=[0, 3, 5]
y2=[5, 7, 3]

plt.subplot(1,2,1)
plt.plot(x1, y1)
plt.title("Example plot 1")
plt.xlabel("x-coordinates 1")
plt.ylabel("y-coordinates 1")
plt.subplot(1,2,2)
plt.plot(x2, y2)
plt.title("Example plot 2")
plt.xlabel("x-coordinates 2")
plt.ylabel("y-coordinates 2")
plt.show()
```
![Screenshot 2024-10-25 123237](https://github.com/user-attachments/assets/309f85c7-b8b2-476c-9a09-8a7a1e4bd117)

To display points, `plt.scatter( )` can be used. Arguments mentioned with the `plot( )` function also work for the `scatter( )` function.
```python
import matplotlib.pyplot as plt

xpoints = [0, 3, 5, 2]
ypoints = [0, 9, 7, 4]

plt.scatter(xpoints, ypoints)
plt.show()
```
![Screenshot 2024-10-25 123737](https://github.com/user-attachments/assets/a3bb4f25-f0d8-4935-9e4b-b9af6b825b8b)

Bar plots can be created using the function `plt.bar( )`.
```python
import matplotlib.pyplot as plt

xpoints = ["A", "B", "C", "D"]
ypoints = [1, 9, 7, 4]

plt.bar(xpoints, ypoints, width=0.5)
plt.show()
```
![Screenshot 2024-10-25 124241](https://github.com/user-attachments/assets/cac25ec4-5324-4ac2-b13f-b8bdff5b210a)

Histograms can be created with the function `plt.hist( )`. You can pass the `bins`, `density`, `color`, and `edgecolor` arguments. `bins` denote the starting and ending points of the individual bars on the x-axis when a `list` is passed, and the width of the bars when a `float` or `int` is passed. `density` will plot the histogram as probabilities if set to `True`. `color` sets the bar colours, and `edgecolor` gives the bars a different colour at their edges.
```python
import matplotlib.pyplot as plt
import numpy as np

x=np.random.normal(10, 2, 1000) #This generates 1000 numbers in a normal distribution centered around 10 with a standard deviation of 2

plt.hist(x)
plt.show()
```
![Screenshot 2024-10-25 124910](https://github.com/user-attachments/assets/7b1882c5-f151-4f9c-95e3-5d6b04de6fb6)


# Creating a GUI with PyQt5
PyQt5 is a library for python which allows you to create GUIs. The main reasons for this library instead of another are that Spyder is build on PyQt5, and PyQt has the Qt Designer app, an interactive tool to create a GUI with drag-and-drop widgets. Alternatives could be toga (beeware) or kivy, both are easier to write in, but do not have a free app to create UIs and are less practical for more complicated GUIs.\
Qt Designer can be installed via the command `pip install qt5-tools` in the anaconda prompt. It can be started by typing `qt5-tools designer` in the anaconda prompt. An alternative for Windows is to navigate to the `designer.exe` file in the folder with the python environment.

## Creating a GUI
Creating a GUI window can be done with the following code:
```python
from PyQt5.QtWidgets import QApplication, QMainWindow
import sys

app = QApplication(sys.argv)
app.setQuitOnLastWindowClosed(True)

ui=QMainWindow()

ui.show()
sys.exit(app.exec())
```
The `QApplication` is PyQt's application handler and holds the event loop, and the `QMainWindow` is the main window of the GUI. `app.exec( )` starts the event loop, so that the GUI will be interactable. The event loop is a chain of interactions that the GUI will need to perform, for example a function that should be ran when a button is pressed. `app.setQuitOnLastWindowClosed` and `sys.exit( )` make sure the event loop stops when all windows of the GUI are closed.\
Running this code will create a blank window as follows:

![Screenshot 2024-10-21 134953](https://github.com/user-attachments/assets/66c63cad-7795-4a9d-8a0f-905dc07f400c)

It currently holds no UI, which can be created in two ways. The first via the earlier installed Qt Designer, the second is by coding it directly. A combination of both ways tends to be the most efficient.

## Using Qt Designer
When you open Qt Designer, you will get the following window. Select the type you will need, in this case `MainWindow`, and click `Create`.

![Screenshot 2024-10-23 104222](https://github.com/user-attachments/assets/14e84719-933b-4c10-a1d0-6756016abdaa)

Once created, you will see the following boxes marked:
1.	In this box you can see the UI of your window. You can change your UI’s size by dragging a corner.
2.	This is the widget box, here you can see all the available widgets, these can be dragged and dropped onto the UI to place them.
3.	This is the object inspector, here you can see a tree-style list with all your widgets.
4.	This is the property editor, here you can see a list with all the properties of the selected widget.
5.	These icons represent different layouts you can use for your UI

![Screenshot 2024-10-23 104918](https://github.com/user-attachments/assets/b9506e31-e22c-4313-b736-1f03d3fba5d3)

You can now drag some widgets onto your GUI, an overview of the most used widgets with their most used functions is given at the end of this chapter. Once you have placed some widgets, select `centralwidget` in the `Object Inspector`. This allows you to set a layout, with one of the before mentioned buttons.

![Screenshot 2024-10-23 110827](https://github.com/user-attachments/assets/8259df00-e03b-416a-a1e2-d1162c33d568)

Selecting `Lay Out in a Grid` (the icon with the 3 by 3 grid of squares), you will get the following:

![Screenshot 2024-10-23 110952](https://github.com/user-attachments/assets/1dd02dd8-e12a-4eb5-b8d5-3e9a853bf1b9)

If you want everything to be more bunched up, you can use `spacers` by dragging them to the location you wish to take up more space. For example:

![Screenshot 2024-10-23 111135](https://github.com/user-attachments/assets/096dcc1d-f159-4e58-acfe-647a1c0fc7af)

### Using an .ui file directly
To use this UI, you have a few options, the first one is to save and use the `<filename>.ui` file generated. Saving can be done by clicking on `File` in the top left corner and then clicking on `Save` or `Save as`, or by using the hotkeys. **Make sure the `<filename>.ui` file is in the same file directory as the python script file you will be using to be able to use it.**\
Using the following code, we now create a main window with the created UI. The ui is named example.ui:
```python
from PyQt5.QtWidgets import QApplication, QMainWindow
from PyQt5 import uic
import sys

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        uic.loadUi("example.ui", self)

app = QApplication(sys.argv)
app.setQuitOnLastWindowClosed(True)
window=MainWindow()
window.show()
sys.exit(app.exec())
```

### Converting the UI to python code
An alternative to using the `<filename>.ui` file directly is by converting it to a python script. The easiest way is to click on `Form` in the top left in the Qt Designer, then click on `View Python Code`. You will get the following pop-up window:

![Screenshot 2024-10-23 112141](https://github.com/user-attachments/assets/98f8f1d3-37f6-45bc-9de0-1875c4f232ca)

Right click the code in the preview, click on `Select All` or select the part you want to copy, then right click again and click on `Copy`. **Don't use the short cut since you will be copying the xml code instead of the python code that way.** Paste the copied code in a python script and save it. **Again make sure the script is in the same folder as your python script.** You can also convert your `<filename>.ui` file to a python script with the following command: `pyuic5 mainwindow.ui -o MainWindow.py`, replace `mainwindow.ui` with the name of your `<filename>.ui` file and `MainWindow.py` with how you want your python script to be called, make sure to keep the extensions. This command needs to be typed into the Anaconda prompt in the directory where your `<filename>.ui` file is located. To load the UI, we can use the following code:
```python
from PyQt5.QtWidgets import QApplication, QMainWindow
import sys
from exampleui import Ui_MainWindow

class MainWindow(QMainWindow, Ui_MainWindow):
    def __init__(self):
        super().__init__()
        self.setupUi(self)

app = QApplication(sys.argv)
app.setQuitOnLastWindowClosed(True)
window=MainWindow()
window.show()
sys.exit(app.exec())
```

### Connecting functions to buttons
To add functionality to your widgets, you can attach function to them, for example with a button you can use `self.pushButton.clicked.connect(self.button_pressed)` to run the function `button_pressed` when the button is pressed. For example:
 ```python
from PyQt5.QtWidgets import QApplication, QMainWindow
import sys
from exampleui import Ui_MainWindow


class MainWindow(QMainWindow, Ui_MainWindow):
    def __init__(self):
        super().__init__()
        self.setupUi(self)
        self.pushButton.clicked.connect(self.button_pressed)
    
    def button_pressed(self):
        print("Hello World!")

app = QApplication(sys.argv)
app.setQuitOnLastWindowClosed(True)
window=MainWindow()
window.show()
sys.exit(app.exec())
```
If you have converted the UI to python code, you can also edit the UI code, although this is only recommended if you know what you are doing.

### QtWidgets
The most used widgets with their most used functions are listed below. More details and functions can be found in their respective documentations. All widgets can be disabled with `.setEnabled(False)` and can be reenabled with `.setEnabled(True)`. Tooltips can be set for a widget with `.setToolTip(<tooltip>)`. A tooltip is a pop-up text box when you hover over the widget The functions starting with a dot `.` denote that the function should be used as additive to the widget they are to be used for. To set a tooltip for a button for example:
```python
button=QPushButton("Hover over me!")
button.setToolTip("Hello World!")
```

#### QCheckBox
`QCheckBox( )` gives a checkable option button. This can be bistate (checked/unchecked or tristate (checked/partially checked/unchecked). Tristate can be enabled with `.setTristate( )`, `.setCheckState( )` can be used to set the tristate and the `.checkState( )` can be used to get the state. `.setChecked( )` can be used to set the bistate of the checkbox, and the current state can be received with `.isChecked( )`. To send a signal if the state is changed, `.stateChanged( )` can be used.

CheckBox, unchecked:\
<img width="112" alt="Screenshot 2025-10-11 203135" src="https://github.com/user-attachments/assets/c1d0d884-f837-43ea-8f30-14a13667f97d" />

CheckBox, checked:\
<img width="106" alt="Screenshot 2025-10-11 203321" src="https://github.com/user-attachments/assets/b60ef876-2b20-437e-8a6c-d800ce9a8f46" />

#### QComboBox
`QComboBox( )` gives a dropdown list of options. Items can be added per item with `.addItem( )` or per list with `.addItems( )`. The currently selected item’s index can be retrieved with `.currentIndex( )` and the current text can be retrieved with `.currentText( )`. The selected text can be made editable with `.setEditable( )`. To send a signal if the item is changed, the signals `.currentIndexChanged( )` and `.currentTextChanged( )` can be used. To send a signal when the dropdown menu is activated, `.activated( )` can be used.

ComboBox:\
<img width="343" alt="Screenshot 2025-10-11 203417" src="https://github.com/user-attachments/assets/1544d938-8f30-4388-ada0-0ce164352a06" />

ComboBox, clicked:\
<img width="344" alt="Screenshot 2025-10-11 203357" src="https://github.com/user-attachments/assets/2b5bed45-59eb-4c9d-84ea-082ccb6f8498" />

#### QLabel
`QLabel( )` is used for displaying text or images. Text can be set with `.setText( )`. The font can be changed with `.setfont( )` and the text alignment can be set with `.setAlignment( )`. An image can be set with `.setPixMap( )` (must be a `QPixmap( )`), and a movie can be set with `.setMovie( )` (must be a `QMovie( )`). Content can be set to scale with the label with `.setScaledContents( )`.\
`QPixmaps` can be created by passing an image to `QPixmap( )` and a `QMovie` can be created by passing a gif to `QMovie( )`.

Label:\
<img width="117" alt="Screenshot 2025-10-11 203524" src="https://github.com/user-attachments/assets/cb3528ad-c2f3-4fe6-9b2c-98e4ecc455fc" />

#### QLineEdit
`QLineEdit( )` allows users to write a single line of text. The maximum length can be set with `.setMaxLength( )`. Text can be set with `.setText( )` and retrieved with `.text( )`. To send a signal when the text has been edited `.textEdited( )` can be used. To send a signal when the user has pressed on the return key or has clicked somewhere else in the GUI, `.editingFinished( )` can be used. A placeholder text can be set with `.setPlaceholderText( )`. Placeholder text appears when the `QLineEdit` is empty.

LineEdit:\
<img width="346" alt="Screenshot 2025-10-11 203606" src="https://github.com/user-attachments/assets/4e96649a-cf9d-4016-ad01-07c55c868a59" />

#### QListWidget
`QListWidget( )` is used for displaying a list of items. Single items can be added using `.addItem( )` or `.insertItem( )` and multiple items can be added using `.addItems( )` or `.insertItems( )`. An item can be removed with `.takeItem( )` and the currently selected item can be retrieved with `.currentItem( )`. Different selection modes can be set with `.setSelectionMode( )`. To send a signal when the selected item changes, `.currentItemChanged( )` can be used.

ListWidget:\
<img width="261" alt="Screenshot 2025-10-11 203700" src="https://github.com/user-attachments/assets/f2499892-878d-4301-bd15-39a502e05142" />

#### QPushButton
`QPushButton( )` is a button. The text on a button can be set with `.setText( )` and an icon can be set with `.setIcon( )`. To send a signal when the button is pressed, `.clicked( )` can be used.

PushButton:\
<img width="339" alt="Screenshot 2025-10-11 203742" src="https://github.com/user-attachments/assets/1c3c5f52-3192-4123-86e9-d544202348d4" />

#### QRadioButton
`QRadioButton( )`s are mutually exclusive bistate checkboxes. Meaning that if you click on one, the others automatically get unchecked. You can use `.isChecked( )` to retrieve the checked state of the radiobutton, and the state can be set with `.setChecked( )`. The text and icon can be set with `.setText( )` and `.setIcon( )` respectively. To send a signal when the radiobutton is pressed, `.clicked( )` can be used.

RadioButton:\
<img width="140" alt="Screenshot 2025-10-11 203851" src="https://github.com/user-attachments/assets/67ac9b2e-1f41-4924-9d99-3fa36c574f92" />

Radiobutton, button 1 clicked:\
<img width="142" alt="Screenshot 2025-10-11 203817" src="https://github.com/user-attachments/assets/2a7ac1c6-5b38-4047-aa9d-9fd47fab11b9" />

#### QSlider
`QSlider( )` is used to control a bounded value. The minimum and maximum can be set with `.setMinimum( )` and `.setMaximum( )` respectively, and the step size can be set with `.setSingleStep( )`. The value can be set with `.setValue( )`. The position and number of ticks can be set with `.setTickPosition( )` and `.setTickInterval( )` respectively. To send a signal when the slider is pressed, `.sliderPressed( )` can be used, when the slider is moved, `.sliderMoved( )` can be used, and when the value is changed, `.valueChanged( )` can be used.

Slider, vertical on the right, horizontal on the left:\
<img width="384" alt="Screenshot 2025-10-11 204047" src="https://github.com/user-attachments/assets/772ff8e2-415c-477c-8252-0270669712e8" />

#### QSpinBox
`QSpinBox( )` is used to select between a fixed of numbers of values. `QDoubleSpinBox( )` can be used for decimal numbers. The minimum and maximum can be set with `.setMinimum( )` and `.setMaximum( )` respectively, or at same time with `.setRange( )`. A prefix and suffix can be set with `.setPrefix( )` and `.setSuffix( )` respectively. The value can be set with `.setValue( )` and retrieved as integer or float with `.value( )` or as text with `.text( )`. To send a signal when the value or text is changed, `.valueChanged( )` and `.textChanged( )` can be used respectively.

SpinBox:\
<img width="77" alt="Screenshot 2025-10-11 204139" src="https://github.com/user-attachments/assets/34616479-6baf-44bc-89fa-868fb11656f2" />

DoubleSpinBox:\
<img width="75" alt="Screenshot 2025-10-11 204155" src="https://github.com/user-attachments/assets/ceb03d17-953c-41c6-adf8-44599c82387f" />

#### QTextEdit
`QTextEdit( )` is a multiline text input widget. Text can be set `.setPlainText( )` or inserted with `.insertPlainText( )`, and can be retrieved with `.toPlainText( )`. To send a signal when the text has been changed, `.textChanged( )` can be used.

TextEdit:\
<img width="375" alt="Screenshot 2025-10-11 204252" src="https://github.com/user-attachments/assets/125fc7d7-16f7-4a65-8bb0-04e750895075" />

#### QSpacerItem
`QSpacerItem( )`s are items used to space out things. The size can be set with `.changeSize( )`. The size policy can be set with `.sizePolicy( )`, this can be `QSizePolicy.Fixed`, `QSizePolicy.Minimum`, `QSizePolicy.Maximum`, `QSizePolicy.Preferred`, `QSizePolicy.Expanding`, `QSizePolicy.MinimumExpanding`, or `QSizePolicy.Ignored`.

Spacer items as shown in QtDesigner (In a normal window they are invisible), vertical spacer on the left and horizontal spacer on the right:\
<img width="378" alt="Screenshot 2025-10-11 202646" src="https://github.com/user-attachments/assets/f0531083-e143-4f67-9dd9-197741e10f33" />

#### QStackedWidget
`QStackedWidget( )` is used when you want multiple pages in the same window that are not directly navigable by the user. Pages can be added with `.addWidget( )` or `.insertWidget( )` and can be removed with `.removeWidget( )`. These can be navigated with `.setCurrentIndex( )`.

StackedWidget as shown in QtDesigner (Invisible in a normal window):\
<img width="351" alt="Screenshot 2025-10-11 204455" src="https://github.com/user-attachments/assets/18b708c9-520f-4b27-b264-761d1e329803" />

#### QTabWidget
`QTabWidget( )` is used when you want multiple user navigable pages in the same window. Pages can be added with `.addTab( )` or `.insertTab( )`. They can be navigated using `.setCurrentIndex( )`. To send a signal when the tab is changed, `.currentChanged( )` can be used. Tabs can be enabled or disabled with `.setTabEnabled( )`.

TabWidget:\
<img width="340" alt="Screenshot 2025-10-11 204345" src="https://github.com/user-attachments/assets/798f3313-ca4a-43fa-aa5e-32fb034c76f2" />



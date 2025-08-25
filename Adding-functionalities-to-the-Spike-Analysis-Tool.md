---Under construction---


This is a guide intended to show how you can add functionalities to the Spike Analysis Tool.


## Code structure
The code is structured in a way to make it easier to add new functionalities to the tool. This structure consists out of a main file that acts as an overarching loop, named main.py and is located in the main folder. This file is used to run the program and it should not be necessary to edit this file. The other files are located in the modules subfolder, which contains the GUI and the analysis subfolders. Within the analysis subfolder, the file SpikeFunctions.py can be found. This file contains the functions that directly import or modify the neurophysiology data. Located within the GUI subfolder are the Python files GUIFunctions.py, GUIMain.py, QtMplCanvas.py and Ui_SpikeAnalysis.py.
* GUIFunctions.py contains functions that control the plotting of the data and call the analysis functions.
* GUIMain.py contains the GUI class and the function to launch the GUI. The GUI class contains all the variables which hold the imported data and the functions controlling the base functionalities of the GUI.
* QtMplCanvas.py contains two classes which create a custom widget. This file should not be edited.
* Ui_SpikeAnalysis.py contains a class for the UI of the GUI.

Within all these files is a hierarchy that should be kept for easier modifications and reducing the amount of bugs. At the top of the hierarchy is the main.py file. Below this is the file GUIMain.py, which is followed by the files Ui_SpikeAnalysis.py and GUIFunctions.py on the next layer. Ui_SpikeAnalysis.py is followed by QtMplCanvas.py and GUIFunctions.py is followed by SpikeFunctions.py.

--Image--


## Adding GUI elements
GUI elements can be added via either code or the Qt Designer app, see [Creating a GUI with PyQt5][PyQt] for how to install and use the Qt Designer app and for how to create a GUI via code.

When using the Qt Designer app, you will get a full file complete with imports. However, the imports in the Ui_SpikeAnalysis.py file have been modified and some code has been added that allows the file to be ran standalone so that you can make sure that the UI looks as intended. This means that when copying the modified UI code, only the class itself should be copied and overwritten into Ui_SpikeAnalysis.py. The imports and a few lines of code at the end of the file should be left intact.

--Code snippets--

--Batch analysis example--

## Adding functions
The main files for functions are GUIFunctions.py and SpikeFunctions.py. These files are located in the folders modules/GUI and modules/analysis respectively. The functions that modify the data or create new data should be kept free from any GUI elements and should be placed within SpikeFunctions.py. The functions that plot, reorganise, and/or call the functions from SpikeFunctions.py should be kept free from any modifications directly to the GUI elements that is not plotting and should be placed within GUIFunctions.py. It is advised to keep these files organised, so that functions can be easier found. The current organisational structure is the order in which the functions are being called during a full spike analysis procedure.

--Batch analysis example--


## Connecting functions to GUI elements
To connect the new functions to the GUI, the GUIMain.py file should be modified by adding new functions in the class. These functions should disable/enable the elements of the GUI that should not be called while the function is running and call the appropriate (new) functions located within the GUIFunctions.py file.

--Batch analysis example--



[PyQt]: https://github.com/LukSullock/SpikeAnalysis/wiki/Intro-to-Python#creating-a-gui-with-pyqt5
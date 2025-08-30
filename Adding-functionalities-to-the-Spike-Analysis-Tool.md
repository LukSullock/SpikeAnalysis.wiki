---Under construction---


This is a guide intended to show how you can add functionalities to the Spike Analysis Tool.


## Code structure
The code is structured in a way to make it easier to add new functionalities to the tool. This structure consists out of a main file that acts as an overarching loop, named main.py and is located in the main folder. This file is used to run the program and it should not be necessary to edit this file. The other files are located in the modules subfolder, which contains the GUI and the analysis subfolders. Within the analysis subfolder, the file SpikeFunctions.py can be found. This file contains the functions that directly import or modify the neurophysiology data. Located within the GUI subfolder are the Python files GUIFunctions.py, GUIMain.py, QtMplCanvas.py and Ui_SpikeAnalysis.py.
* GUIFunctions.py contains functions that control the plotting of the data and call the analysis functions.
* GUIMain.py contains the GUI class and the function to launch the GUI. The GUI class contains all the variables which hold the imported data and the functions controlling the base functionalities of the GUI.
* QtMplCanvas.py contains two classes which create a custom widget. This file should not be edited.
* Ui_SpikeAnalysis.py contains a class for the UI of the GUI.

Within all these files is a hierarchy that should be kept. A file higher in the hierarchy only imports functions from the files directly below it, this is for easier modifications and reducing the amount of bugs. At the top of the hierarchy is the main.py file. Below this is the file GUIMain.py, which is followed by the files Ui_SpikeAnalysis.py and GUIFunctions.py on the next layer. Ui_SpikeAnalysis.py is followed by QtMplCanvas.py and GUIFunctions.py is followed by SpikeFunctions.py.

<img width="650" height="695" alt="Screenshot 2025-08-30 165558" src="https://github.com/user-attachments/assets/bf4b2d0c-6ad8-4e08-b6c8-eef7e84314f5" />



## Adding GUI elements
GUI elements can be added via either code or the Qt Designer app, see [Creating a GUI with PyQt5][PyQt] for how to install and use the Qt Designer app and for how to create a GUI via code. UI elements are generally added within the Ui_SpikeAnalysis.py file. An exception is when a part is required to be dynamic without a default state. In the case of that exception, the code for adding to the UI should be in either GUIMain.py or GUIFunctions.py, wherever it fits the best.

When using the Qt Designer app, you will get a full file, complete with imports. However, the imports in the Ui_SpikeAnalysis.py file have been modified and some code has been added that allows the file to be ran standalone so that you can make sure that the UI looks as intended. This means that when copying the modified UI code, only the class itself should be copied and overwritten into Ui_SpikeAnalysis.py. The imports and a few lines of code at the end of the file should be left intact, with only the imports being edited if there are more or less imports required by edits to the UI.


The default code for the imports:

    from PyQt5.QtCore import (QCoreApplication, QMetaObject, QRect)
    from PyQt5.QtWidgets import (QApplication, QCheckBox, QComboBox, QDoubleSpinBox,
        QFormLayout, QGridLayout, QLabel, QLineEdit,
        QMainWindow, QMenu, QMenuBar, QPushButton,
        QScrollArea, QSizePolicy, QSpacerItem, QSpinBox,
        QTabWidget, QVBoxLayout, QWidget, QAction)
    if __name__=="__main__":
        import os
        import sys
        curdir=os.path.dirname(os.path.abspath(__file__))
        pardir=os.path.dirname(os.path.dirname(curdir))
        sys.path.append(pardir)
    from modules.GUI.QtMplCanvas import QtCanvas


The code at the end of the file:

    if __name__=="__main__":
        app=QApplication(sys.argv)
        Main=QMainWindow()
        ui=Ui_MainWindow()
        ui.setupUi(Main)
        Main.show()
        sys.exit(app.exec())


#### Batch analysis feature example
As an example, a batch analysis feature will be added to the Spike Analysis Tool in this guide. For the UI part this will be pretty straightforward.


To add a new feature, we first add another tab. This is easily done within the Qt Designer app by first opening the UiSpikeSorter.ui file. In the Object Inspector in the top right, look for the tabWidget object. Then click on it.

<img width="1280" height="690" alt="Screenshot 2025-08-30 173501" src="https://github.com/user-attachments/assets/7c4ac58e-d31c-4aba-b0d5-6f6069c8ee24" />

First, in the created UI, select the tab before or after which you want to insert the new tab. In this case we will place it after the Spike sorting tab. Then right click on the tabWidget object in the Object Inspector, and hover your mouse over Insert Page. Then click on After Current Page.

<img width="1280" height="690" alt="Screenshot 2025-08-30 173850" src="https://github.com/user-attachments/assets/9b38711a-cddb-4117-8eb2-ee3cacf30dda" />

This will create a new blank page. In the Object Inspector, this will create a new object under the tabWidget object named tab. Double clicking on it allows you to set the object name, which makes it easier to find it within the code. For this example it has been renamed to Tab_BatchAnalysis. To change the tab name from Page to Batch Analysis, click on the Page tab, then in the Property Editor, located below the Object Inspector, as indicated with 2, scroll down until you find the currentTabText option, as indicated with 3. Click on Page in the Propery Editor and then rename the tab to Batch Analysis.

<img width="1280" height="690" alt="Screenshot 2025-08-30 175426" src="https://github.com/user-attachments/assets/4afd408f-c7cc-4fac-a92e-a1225c2c29ad" />

Before creating the UI for the new feature, the requirements for the new feature should be thought out. For a batch analysis, we want to be able to do several things. Firstly is selecting the files we want to analyse, secondly is selecting which analyses will be performed, and lastly is to set the parameters for the analyses. Since files need to be visually inspected up until at least Spike Sorting, we don't have to include Spike Sorting and earlier analysis tools into the batch analysis, only those that come after Spike Sorting. Which includes Average Waveform, Interspike Interval, Amplitude Distribution, Auto-correlation and Cross-correlation. From these, the only ones that have parameters to be set are Auto-correlation Cross-correlation.

For file selection, the easiest way is to add a dynamic row of checkboxes. Each checkbox is for each detected file within the data subfolder and a button should be added to update this list. The analyses to be performed can then be added as columns of checkboxes. For this example we will keep it relatively simple and have it so that the column headers will be the checkboxes, while the intersections of rows and columns will be the input fields for parameters.\
For the Cross-correlation, the parameters are a bit problematic. The main reason for this is that the parameters require the cluster names that are to be compared to each other. The problem arises in that the program needs to have the data imported to be able to know which clusters are available. Solutions to this could be:\
1. Import every dataset one by one.
2. Have the user type in the cluster name.
3. Iterate over all possible combination of cluster when running the batch analysis.

The downsides to these solutions are that with solution 1, it will significantly slow down the program when there are a lot of files. For solution 2, the problem is that it will be very prone to typing mistakes. And for solution 3 is that it will perform a lot of unnecessary analyses, which slows down the program, and produces a lot of unnecessary graphs.\
For this example we will go with solution 1, and make it so that this update only happens when the button for updating the file list is pressed.

To summarise, what we want is a dynamic row of checkboxes for file selection, where the column headers are checkboxes for analysis selection. There are 5 analyses that we want to include in the selection and the intersections will be for setting parameters. We will also need to add a button to update the file list.

Knowing this, it is time to create the UI for the Batch Analysis. To begin, drag the widgets needed from the Widget Box on the left, indicated with 1, to their approximate location. The widgets for the rows will not be added yet, since the default will be 0 rows. The addition and deletion of rows will be performed via code in a later chapter of this guide. Then add a Vertical Spacer to the bottom.\
Lastly, give the widgets proper object names, and appearance names. Appearance names for push buttons and checkboxes can be set by double clicking on the widget.\
After all the object and appearance names have been set, click on the Batch Analysis tab, indicated with 4, then click on the 3x3 grid in the toolbar, indicated with 5. This will organise the widgets in the tab into a grid.

Note that all the widgets should be dragged within the appropriate area, outlined in blue!

<img width="1280" height="690" alt="Screenshot 2025-08-30 184726" src="https://github.com/user-attachments/assets/97faed03-b4ca-4fdd-a242-22740587354d" />

Now go to the Open Recording tab. This can be done by selecting the Tab_Recording object in the Object Inspector, by scrolling over the tab selection area, or by clicking on the tab. Then save the UiSpikeSorter.ui file, then click on Form, indicated with 1, and then on View Python Code..., indicated with 2. This will open a new window in which you should select everything from the line indicated with 3:
    class Ui_MainWindow(object):

Once you have selected everything, right click on the selected text, then click on Copy.

<img width="1280" height="690" alt="Screenshot 2025-08-30 192722" src="https://github.com/user-attachments/assets/dfa8b7e2-9a47-4fe9-92d8-50813eaa8613" />

Go to the Ui_SpikeAnalysis.py file, and select everything from the line

    class Ui_MainWindow(object):

which is by default line 28. Up until the line

    # retranslateUi

at the very bottom. Then paste the copied code.\
You can now run the Ui_SpikeAnalysis.py or main.py file, to check if the layout is correct. If it is, head on to the next part of this guide.


## Adding functions
The main files for functions are GUIFunctions.py and SpikeFunctions.py. These files are located in the folders modules/GUI and modules/analysis respectively. The functions that modify the data, create new data or import data should be kept free from any GUI elements and should be placed within SpikeFunctions.py. The functions that plot, reorganise, and/or call the functions from SpikeFunctions.py should be kept free from any modifications directly to the GUI elements that is not plotting and should be placed within GUIFunctions.py. It is advised to keep these files organised, so that functions can be easier found. The current organisational structure is the order in which the functions are being called during a full spike analysis procedure.

#### Batch analysis feature example
For the batch analysis, we do need to iterate over several files to import them and then analyse them with the given parameters. This requires mostly connecting existing functions to each other. We do not need any new functions that modify, create or import data, therefor, we do not need to add anything in SpikeFunctions.py. We do need to plot and save images. While the current functions already have a feature to plot the figures, there is not a function to automatically save the plots, so that should be added to GUIFunctions.py.

To save a Matplotlib figure, you can use the following function to save a figure stored in the variable fig as a .png file:

    fig.savefig("figure.png")

"figure.png" is the file path, and should be adapted to the file location. To save it in the subfolder saved, you can change it to "saved/figure.png". And lastly, to make the file name dynamic, you can use a f-string. An f-string can take a variable in curly brackets { }, and turn that into string. For example:

    data_name = "Strijder.wav"
    fig.savefig("saved/{data_name[:-4]}.png")

This will save the figure fig as a .png image in the subfolder saved under the name Strijder.png.

To create the function necessary, we will first need to think which variables are required. For this function, we would like it to save the images created. If we are going to make use of the existing functions, it would be the best if we save the figures after every file. This means that we would need the variables that hold the figures and we need to know which figures to save. So we need the self parameter, which gives access to all the variables stored within the GUI class, and we need a parameter which indicates which plots are to be saved, which will be named saveplots in this guide.\
That leaves us with the following function:

    def BatchAnalysis(self, saveplots):
        """
        Function save the necessary figures.
    
        Parameters
        ----------
        saveplots : list
            List of booleans indicating which plots need to be saved.
            In order:   Average waveform,
                        Interspike interval,
                        Amplitude distribution,
                        Auto-correlation,
                        Cross-correlation
    
        """
        pass

Now we need to add the code for saving the figures. All the canvasses, which hold the figures and axes, are contained in variables starting with self.cnvs. Note that the average waveform and auto-correlation variables start with self.cnvss, which has been done intentionally to indicate that those are variables which hold a list of canvasses, instead of just one canvas. The full list for the relevant canvasses is:

    self.cnvss_averagewave
    self.cnvs_isi
    self.cnvs_amplitudedis
    self.cnvss_autocorr
    self.cnvs_crosscorr


These variables contain all the canvasses that need to be saved. Combining this with the savefig function, it gives the following code:

    def BatchAnalysis(self, saveplots):
        """
        Function save the necessary figures.
    
        Parameters
        ----------
        saveplots : list
            List of booleans indicating which plots need to be saved.
            In order:   Average waveform,
                        Interspike interval,
                        Amplitude distribution,
                        Auto-correlation,
                        Cross-correlation
    
        """
        if saveplots[0]:
            for cnvs, ii in enumerate(self.cnvss_averagewave):
                cnvs.fig.savefig("saved/{self.filename[:-4]}_avgwave_{ii+1}.png")
        if saveplots[1]:
            self.cnvs_isi.fig.savefig("saved/{self.filename[:-4]}_isi.png")
        if saveplots[2]:
            self.cnvs_amplitudedis.fig.savefig("saved/{self.filename[:-4]}_ampdis.png")
        if saveplots[3]:
            for cnvs, ii in enumerate(self.cnvss_autocorr):
                cnvs.fig.savefig("saved/{self.filename[:-4]}_autocorr_{ii+1}.png")
        if saveplots[4]:
            self.cnvs_crosscorr.fig.savefig("saved/{self.filename[:-4]}_crosscorr.png")


## Connecting functions to GUI elements
To connect the new functions to the GUI, the GUIMain.py file should be modified by adding new functions in the class. These functions should disable/enable the elements of the GUI that should not be called while the function is running and call the appropriate (new) functions located within the GUIFunctions.py file.

#### Batch analysis feature example



[PyQt]: https://github.com/LukSullock/SpikeAnalysis/wiki/Intro-to-Python#creating-a-gui-with-pyqt5
---Under construction---\
--Note: the code in this guide has not been extensively tested, so there can be bugs within it--


This is a guide intended to show how you can add features to the Spike Analysis Tool.


## Code structure
The code is structured in a way to make it easier to add new functionalities to the tool. This structure consists out of a main file that acts as an overarching loop, named main.py and is located in the main folder. This file is used to run the program and it should not be necessary to edit this file. The other files are located in the modules subfolder, which contains the GUI and the analysis subfolders. Within the analysis subfolder, the file SpikeFunctions.py can be found. This file contains the functions that directly import or modify the neurophysiology data. Located within the GUI subfolder are the Python files GUIFunctions.py, GUIMain.py, QtMplCanvas.py and Ui_SpikeAnalysis.py.
* GUIFunctions.py contains functions that control the plotting of the data and call the analysis functions.
* GUIMain.py contains the GUI class and the function to launch the GUI. The GUI class contains all the variables which hold the imported data and the functions controlling the base functionalities of the GUI.
* QtMplCanvas.py contains two classes which create a custom widget. This file should not be edited.
* Ui_SpikeAnalysis.py contains a class for the UI of the GUI.

Within all these files is a hierarchy that should be kept. A file higher in the hierarchy only imports functions from the files directly below it, this is for easier modifications and reducing the amount of bugs. At the top of the hierarchy is the main.py file. Below this is the file GUIMain.py, which is followed by the files Ui_SpikeAnalysis.py and GUIFunctions.py on the next layer. Ui_SpikeAnalysis.py is followed by QtMplCanvas.py and GUIFunctions.py is followed by SpikeFunctions.py.

<img width="295" alt="Screenshot 2025-08-30 165558" src="https://github.com/user-attachments/assets/bf4b2d0c-6ad8-4e08-b6c8-eef7e84314f5" />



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

<img width="2560" alt="Screenshot 2025-08-30 173501" src="https://github.com/user-attachments/assets/7c4ac58e-d31c-4aba-b0d5-6f6069c8ee24" />


First, in the created UI, select the tab before or after which you want to insert the new tab. In this case we will place it after the Spike sorting tab. Then right click on the tabWidget object in the Object Inspector, and hover your mouse over Insert Page. Then click on After Current Page.

<img width="2560" alt="Screenshot 2025-08-30 173850" src="https://github.com/user-attachments/assets/9b38711a-cddb-4117-8eb2-ee3cacf30dda" />


This will create a new blank page. In the Object Inspector, this will create a new object under the tabWidget object named tab. Double clicking on it allows you to set the object name, which makes it easier to find it within the code. For this example it has been renamed to Tab_BatchAnalysis. To change the tab name from Page to Batch Analysis, click on the Page tab, then in the Property Editor, located below the Object Inspector, as indicated with 2, scroll down until you find the currentTabText option, as indicated with 3. Click on Page in the Propery Editor and then rename the tab to Batch Analysis.

<img width="2560" alt="Screenshot 2025-08-30 175426" src="https://github.com/user-attachments/assets/4afd408f-c7cc-4fac-a92e-a1225c2c29ad" />


Before creating the UI for the new feature, the requirements for the new feature should be thought out. For a batch analysis, we want to be able to do several things. Firstly is selecting the files we want to analyse, secondly is selecting which analyses will be performed, as well as setting the parameters for the analyses, and lastly a button to run the batch analysis. Since files need to be inspected manually up until at least Spike Sorting, we don't have to include Spike Sorting and earlier analysis tools into the batch analysis, only those that come after Spike Sorting. Which includes average waveform, interspike interval, amplitude distribution, auto-correlation and cross-correlation. From these, the only ones that have parameters to be set are auto-correlation and cross-correlation.

For file selection, the easiest way is to add a dynamic row of checkboxes. Each checkbox is for each detected file within the data subfolder. Furthermore, a button should be added to update this list. The analyses to be performed can then be added as columns. For this example we will keep it relatively simple and have it so that the column headers will be the checkboxes, while the intersections of rows and columns will be the input fields for parameters.\
For the Cross-correlation, the parameters are a bit problematic. The main reason for this is that the parameters require the cluster names that are to be compared to each other. The problem arises in that the program needs to have the data imported to be able to know which clusters are available. Solutions to this could be:\
1. Import every dataset one by one.
2. Have the user type in the cluster name.
3. Iterate over all possible combination of cluster when running the batch analysis.

The downsides to these solutions are that with solution 1, it will significantly slow down the program when there are a lot of files. For solution 2, the problem is that it will be very prone to typing mistakes. And for solution 3 is that it will perform a lot of unnecessary analyses, which slows down the program, and produces a lot of unnecessary graphs.\
For this example we will go with solution 1, and make it so that this update only happens when the button for updating the file list is pressed.

To summarise, what we want is a dynamic row of checkboxes for file selection, where the column headers are checkboxes for analysis selection. There are 5 analyses that we want to include in the selection and the intersections will be for setting parameters. We will also need to add a button to update the file list and a button to run the batch analysis.

Knowing this, it is time to create the UI for the Batch Analysis. To begin, drag the widgets needed from the Widget Box on the left, indicated with 1, to their approximate location. The widgets for the rows will not be added yet, since the default will be 0 rows. The addition and deletion of rows will be performed via code in a later chapter of this guide. Then add a Vertical Spacer to the bottom.\
Lastly, give the widgets proper object names, and appearance names. Appearance names for push buttons and checkboxes can be set by double clicking on the widget.\
After all the object and appearance names have been set, click on the Batch Analysis tab, indicated with 4, then click on the 3x3 grid in the toolbar, indicated with 5. This will organise the widgets in the tab into a grid. Most times, this will structure the widgets in an intended way, if that is not the case, you can drag and drop the widgets to move them. The area you are moving the widget to, will be outlined in either red or blue. Red if it is to an existing cell, blue if it is in between cells, which creates a new row or column.

Note that all the widgets should be dragged within the appropriate area, outlined in blue!\
Also take note of your object names found in the Object Inspector, indicated in the area marked in green.

<img width="2560" alt="Screenshot 2025-08-31 112149" src="https://github.com/user-attachments/assets/5d40f1e0-7bd4-4760-a0d0-45bdb41adb43" />


Now go to the Open Recording tab. This can be done by selecting the Tab_Recording object in the Object Inspector, by scrolling over the tab selection area, or by clicking on the tab. Then save the UiSpikeSorter.ui file, then click on Form, indicated with 1, and then on View Python Code..., indicated with 2. This will open a new window in which you should select everything from the line indicated with 3:
    class Ui_MainWindow(object):

Once you have selected everything, right click on the selected text, then click on Copy. Don't use control + C (command + C on Apple), since this will copy the xml structure, and not the code

<img width="2560" alt="Screenshot 2025-08-31 113447" src="https://github.com/user-attachments/assets/68a47fa2-fedd-4d9a-909d-877bca762b01" />


Go to the Ui_SpikeAnalysis.py file, and select everything from the line `class Ui_MainWindow(object):`, which is by default line 28. Up until the line `# retranslateUi` at the very bottom. Then paste the copied code, overwriting the selected code.\
You can now run the Ui_SpikeAnalysis.py or main.py file, to check if the layout is correct. If it is, head on to the next part of this guide, otherwise retrace your steps. Generally, if the Batch analysis tab is missing, something likely went wrong when pasting or copying in the code or if the layout is not as intended, check your design in the Qt Designer and see if everything is aligned properly. You can also drag the items a bit back and forth, which can solve the problem.


## Adding functions
The main files for functions are `GUIFunctions.py` and `SpikeFunctions.py`. These files are located in the folders modules/GUI and modules/analysis respectively. The functions that modify the data, create new data or import data should be kept free from any GUI elements and should be placed within `SpikeFunctions.py`. The functions that plot, reorganise, and/or call the functions from `SpikeFunctions.py` should be kept free from any modifications directly to the GUI elements that is not plotting and should be placed within `GUIFunctions.py`. It is advised to keep these files organised, so that functions can be easier found. The current organisational structure is the order in which the functions are being called during a full spike analysis procedure.

#### Batch analysis feature example
For the batch analysis, we need to iterate over several files to import them and then analyse them with the given parameters. This requires mostly connecting existing functions to each other. We do not need any new functions that modify, create or import data, therefor, we do not need to add anything in `SpikeFunctions.py`. We do need to plot and save images. While the current functions already have a feature to plot the figures, there is not a function to automatically save the plots, so that should be added to `GUIFunctions.py`.

To save a Matplotlib figure, you can use the savefig method to save a figure stored. You can pass the name of the saved file to this method, with an extension. The extension determines the file type.
<details>
    <summary>The code for this is:</summary>

    fig.savefig("figure.png")

This saves the figure stored in fig under the name figure.png in the current directory. You can also save it as a pdf by changing `"figure.png"` to `"figure.pdf"`.

</details>


`"figure.png"` is the file path, and should be adapted to the file location you intend to save the file in. To save it in the subfolder `saved`, you can change it to `"saved/figure.png"`. And lastly, to make the file name dynamic, you can use an f-string. An f-string can take variables in curly brackets { }, and turn those into a string.

<details>
    <summary>For example:</summary>

    data_name = "Strijder.wav"
    fig.savefig(f"saved/{data_name[:-4]}.png")

This will save the figure fig as a .png image in the subfolder saved under the name `Strijder.png`.

</details>

To create the functions necessary for the batch analysis, we will first need to think which variables are required. For this function, we would like it to save the images created. If we are going to make use of the existing functions, it would be the best if we save the figures after every file. This means that we would need the variables that hold the figures and we need to know which figures to save. So we need the `self` parameter, which gives access to all the variables stored within the GUI class, and we need a parameter which indicates which plots are to be saved, which will be named `saveplots` in this guide.

<details>
    <summary>That leaves us with the following function:</summary>

    def BatchAnalysis(self, saveplots):
        """
        Function to save the necessary figures.
    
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

</details>

Now we need to add the code for saving the figures. All the canvasses, which hold the figures and axes, are contained in variables starting with `self.cnvs_`. Note that the average waveform and auto-correlation variables start with `self.cnvss_`, which has been done intentionally to indicate that those are variables that hold a list of canvasses, instead of just one canvas. You can find the full list of variables that hold canvasses in the `__init__` function in `GUIMain.py`.

<details>
    <summary>The list of the relevant canvas variables is:</summary>

    self.cnvss_averagewave
    self.cnvs_isi
    self.cnvs_amplitudedis
    self.cnvss_autocorr
    self.cnvs_crosscorr

</details>

<details>
    <summary>Combining the variables with the `savefig` function gives the following code:</summary>

    def BatchAnalysis(self, saveplots):
        """
        Function to save the necessary figures.
    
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
            for jj, cnvs in enumerate(self.cnvss_averagewave):
                cnvs.fig.savefig(f"saved/{self.filename[:-4]}_avgwave_{ii+1}.png")
        if saveplots[1]:
            self.cnvs_isi.fig.savefig(f"saved/{self.filename[:-4]}_isi.png")
        if saveplots[2]:
            self.cnvs_amplitudedis.fig.savefig(f"saved/{self.filename[:-4]}_ampdis.png")
        if saveplots[3]:
            for jj, cnvs in enumerate(self.cnvss_autocorr):
                cnvs.fig.savefig(f"saved/{self.filename[:-4]}_autocorr_{ii+1}.png")
        if saveplots[4]:
            self.cnvs_crosscorr.fig.savefig(f"saved/{self.filename[:-4]}_crosscorr.png")

This function saves the current figures that are indicated by the `saveplots` variable. Note that for the average waveform and auto-correlation plots, a for loop is required to iterate over all the figures.
</details>

Now, we still need to import the files. Note that if you would use this exact code, the figures will have no titles. We also need to create the function to update the file list.\
To speed up the import process a bit, we can assume that all the files used for batch analysis will always be files saved with the Spike Analysis Tool. This assumptions is based on the need for cluster data for the analysis we include within the batch analysis, which means that we can ignore all files except those with the `.npz` extension. To list the files in the data subfolder, we can use the `glob` library.
<details>
    <summary>The code for this is:</summary>

    filelist=glob.glob("data/*.npz")

Printing the list this generates gives:

    ['data\\cockroach_leg_filt.npz',
     'data\\cockroach_leg_filt_datasel.npz',
     'data\\cockroach_leg_filt_datasel_spikesort.npz',
     'data\\grasshopper_doublespike_filt.npz',
     'data\\grasshopper_doublespike_filt_datasel.npz',
     'data\\grasshopper_doublespike_filt_datasel_spikesort.npz',
     'data\\Strijder_filt.npz',
     'data\\Strijder_filt_datasel.npz',
     'data\\Strijder_filt_datasel2.npz',
     'data\\Strijder_filt_datasel_spikesort.npz']

You can see that it generates a list containing the relative paths of all the files. We, however, want just the filenames. So we will have to loop over the list, and remove the `data\\` parts.

</details>

<details>
    <summary>In one line, the code will look as follows:</summary>

    filelist=[file[5:] for file in glob.glob("data/*.npz")]

</details>

Now that we have a file list, we can loop over it, and import each file before saving the figures.

<details>
    <summary>The function will then look as follows:</summary>

    def BatchAnalysis(self, saveplots):
        """
        Function to save the necessary figures.
    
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
        filelist=[file[5:] for file in glob.glob("data/*.npz")]
        directory='data'
        
        for ii, file in enumerate(filelist):
            self.data, self.clusters, self.markers, self.time, self.framerate, self.datatype, self.history, self.identifier, self.channels, nomarker = SpikeFunctions.OpenRecording(directory, file)
            
            if saveplots[0]:
                for jj, cnvs in enumerate(self.cnvss_averagewave):
                    cnvs.fig.savefig(f"saved/{file[:-4]}_avgwave_{jj+1}.png")
            if saveplots[1]:
                self.cnvs_isi.fig.savefig(f"saved/{file[:-4]}_isi.png")
            if saveplots[2]:
                self.cnvs_amplitudedis.fig.savefig(f"saved/{file[:-4]}_ampdis.png")
            if saveplots[3]:
                for jj, cnvs in enumerate(self.cnvss_autocorr):
                    cnvs.fig.savefig(f"saved/{file[:-4]}_autocorr_{jj+1}.png")
            if saveplots[4]:
                self.cnvs_crosscorr.fig.savefig(f"saved/{file[:-4]}_crosscorr.png")
    

</details>

In between the data import and saving the figures, we should update the figures. For this we can mostly use the functions already present in `GUIFunctions`.
<details>
    <summary>The functions for updating the figures are:</summary>

    AverageWaveform(self)
    InterSpikeInterval(self)
    AmplitudeDistribution(self)
    AutoCorrelation(self)
    CrossCorrelation(self)

</details>

This is not complete yet, however, since we also need to pass through the parameters for the auto-correlation and cross-correlation. Inspecting the functions for auto- and cross-correlation will show that the parameters are pulled directly from the GUI. This leaves us with two options, the first is to adjust the code so that the parameters will be given as parameters to the function, and the second option is to directly set the parameters in the GUI before the correlations are ran. For this guide, we will go with the second option. To do this, we first need know from which variables we need to pull the parameters.
<details>
    <summary>For the auto-correlation:</summary>
There is only one parameter as input, which is a double spinbox. Mimicking this in the Batch analysis tab will leave us with a single variable that will hold a list of double spinboxes, one for each file. In this guide this variable will be named `self.dsps_batchautotime`.

<details>
    <summary>Implementing this will result in the following code snippet:</summary>

    self.dsp_autotime.setValue(self.dsps_batchautotime[ii].value())

</details>
</details>

<details>
    <summary>For the cross-correlation:</summary>
There are several parameters as input. Mimicking this in the Batch analysis tab will leave us with a variable that will hold a list of double spinboxes, one for each file. In this guide this variable will be named `self.dsps_batchcrosstime`. As well as a total of 4 variables for selecting the channels with clusters or marker. Which will be named `self.cbs_batchcrosscl1`, `self.cbs_batchcrossch1`, `self.cbs_batchcrosscl2`, `self.cbs_batchcrossch2`. Don't forget that you need to disconnect the comboboxes, clear them, and then add the necessary items.

<details>
    <summary>Implementing this will result in the following code snippet:</summary>
    
    self.dsp_crosstime.setValue(self.dsps_batchcrosstime[ii].value())
    
    self.cb_crossch1.currentTextChanged.disconnect()
    self.cb_crossch2.currentTextChanged.disconnect()
    self.cb_crosscl1.clear()
    self.cb_crossch1.clear()
    self.cb_crosscl2.clear()
    self.cb_crossch2.clear()
    
    self.cb_crosscl1.addItem(self.cbs_batchcrosscl1[ii].currentText())
    self.cb_crossch1.addItem(self.cbs_batchcrossch1[ii].currentText())
    self.cb_crosscl2.addItem(self.cbs_batchcrosscl2[ii].currentText())
    self.cb_crossch2.addItem(self.cbs_batchcrossch2[ii].currentText())
    
    self.cb_crossch1.currentTextChanged.connect(self.CrosscorrSelectChange1)
    self.cb_crossch2.currentTextChanged.connect(self.CrosscorrSelectChange2)

</details>
</details>

<details>
    <summary>Implementing all three of these code snippets will result in the following function:</summary>

    def BatchAnalysis(self, saveplots):
        """
        Function to save the necessary figures.
    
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
        filelist=[file[5:] for file in glob.glob("data/*.npz")]
        directory='data'
        
        for ii, file in enumerate(filelist):
            self.data, self.clusters, self.markers, self.time, self.framerate, self.datatype, self.history, self.identifier, self.channels, nomarker = SpikeFunctions.OpenRecording(directory, file)
            
            self.SetFulldata()
            
            self.dsp_autotime.setValue(self.dsps_batchautotime[ii].value())
            self.dsp_crosstime.setValue(self.dsps_batchcrosstime[ii].value())
            
            self.cb_crossch1.currentTextChanged.disconnect()
            self.cb_crossch2.currentTextChanged.disconnect()
            self.cb_crosscl1.clear()
            self.cb_crossch1.clear()
            self.cb_crosscl2.clear()
            self.cb_crossch2.clear()
            
            self.cb_crosscl1.addItem(self.cbs_batchcrosscl1[ii].currentText())
            self.cb_crossch1.addItem(self.cbs_batchcrossch1[ii].currentText())
            self.cb_crosscl2.addItem(self.cbs_batchcrosscl2[ii].currentText())
            self.cb_crossch2.addItem(self.cbs_batchcrossch2[ii].currentText())
            
            self.cb_crossch1.currentTextChanged.connect(self.CrosscorrSelectChange1)
            self.cb_crossch2.currentTextChanged.connect(self.CrosscorrSelectChange2)
            
            AverageWaveform(self)
            InterSpikeInterval(self)
            AmplitudeDistribution(self)
            AutoCorrelation(self)
            CrossCorrelation(self)
            
            if saveplots[0]:
                for jj, cnvs in enumerate(self.cnvss_averagewave):
                    cnvs.fig.savefig(f"saved/{self.filename[:-4]}_avgwave_{jj+1}.png")
            if saveplots[1]:
                self.cnvs_isi.fig.savefig(f"saved/{self.filename[:-4]}_isi.png")
            if saveplots[2]:
                self.cnvs_amplitudedis.fig.savefig(f"saved/{self.filename[:-4]}_ampdis.png")
            if saveplots[3]:
                for jj, cnvs in enumerate(self.cnvss_autocorr):
                    cnvs.fig.savefig(f"saved/{self.filename[:-4]}_autocorr_{jj+1}.png")
            if saveplots[4]:
                self.cnvs_crosscorr.fig.savefig(f"saved/{self.filename[:-4]}_crosscorr.png")

This function is has the minimum amount of functionalities to be able to perform as the image saving function.
</details>

This function is done for now, so we can work on the function that will update the file list. First we need to get the file list.

<details>
    <summary>The function for that will be:</summary>

    def BatchUpdateFiles(self):
        """Function to update the file list in the Batch analysis tab"""
        filelist=[file[5:] for file in glob.glob("data/*.npz")]

</details>

Now that we have the file list, we need to filter the files based on the content, since all our analysis options will require cluster data, we can filter on that.

<details>
    <summary>Code for filtering the file list</summary>

    for ii in reversed(range(len(filelist))):
        self.data, self.clusters, self.markers, self.time, self.framerate, self.datatype, self.history, self.identifier, self.channels, nomarker = SpikeFunctions.OpenRecording("data", filelist[ii])
        if len(self.clusters) == 0:
            filelist.remove(filelist[ii])

</details>

Next we need to add a row with parameter inputs for every file. For this we need to know the variables containing the inputs we used in the previous steps in this guide, and we need to know the positions of the widgets, which can be found in the `Ui_SpikeAnalysis.py` file.
<details>
    <summary>The variable names are:</summary>

            self.dsps_batchautotime
            self.dsps_batchcrosstime
            self.cbs_batchcrosscl1
            self.cbs_batchcrossch1
            self.cbs_batchcrosscl2
            self.cbs_batchcrossch2

Besides these variables, we will also need a variable which holds the checkboxes for the files. We will name it `self.chs_batchfiles`.
</details>

Knowing the variable names, we only need to know where to insert the widgets. Widgets are added via the `addWidget` method. Searching in the `Ui_SpikeAnalysis.py` file will give the positions of the widgets that have been added by default.

<details>
    <summary>The positions</summary>
--Note: if any of the positions or names don't match with what you have, adjust accordingly--\
Searching for the `Tab_BatchAanlysis` object, as named in the part where we created the UI, will show that the grid layout is named `gridLayout_14`. Searching for the widgets that have been added to this, the most important ones to note are `btn_UpdateFiles`, since it is in the upper left corner, and `btn_RunBatch`, which is the widget in the lower right corner. The positions for these are `0, 0, 1, 1`, and `2, 5, 1, 1` respectively. The first number is the row position, the second number the column position, the third number denotes how many rows it occupies, and the fourth number how many columns it occupies.\
Furthermore, it is important to know the position of the vertical spacer, since that one will, together with the `Run batch` button, be moved to the bottom of the file list. The position for the vertical spacer is `1, 2, 1, 1`.
</details>

Knowing these things, we can expand the function to clear the file list and then add a row for every file.

<details>
    <summary>This will result in the following function:</summary>

    def BatchUpdateFiles(self):
        """Function to update the file list in the Batch analysis tab"""
        filelist=[file[5:] for file in glob.glob("data/*.npz")]
        for ii in reversed(range(len(filelist))):
            self.data, self.clusters, self.markers, self.time, self.framerate, self.datatype, self.history, self.identifier, self.channels, nomarker = SpikeFunctions.OpenRecording("data", filelist[ii])
            if len(self.clusters) == 0:
                filelist.remove(filelist[ii])
        for ii in reversed(range(len(self.chs_batchfiles))):
            self.chs_batchfiles[ii].setParent(None)
        self.chs_batchfiles=[QCheckBox(file, self.Tab_BatchAnalysis) for ii, file in enumerate(filelist)]
        self.gridLayout_14.removeWidget(self.btn_RunBatch)
        self.gridLayout_14.removeItem(self.vSp_BatchFiles)
        for ii, file in enumerate(filelist):
            self.gridLayout_14.addWidget(self.chs_batchfiles[ii], ii+1, 0, 1, 1)
        self.gridLayout_14.addWidget(self.btn_RunBatch, ii+3, 5, 1, 1)
        self.gridLayout_14.addItem(self.vSp_BatchFiles, ii+2, 2, 1, 1)

If you want to test the function, you can do so by adding two lines to the `__init__` function in `GUIMain.py`.
<details>
    <summary>These lines are:</summary>

    self.chs_batchfiles=[]
    self.btn_UpdateFiles.clicked.connect(lambda: GUIFunctions.BatchUpdateFiles(self))

</details>
</details>

To finish the rows, we will need to add the parameter input widgets. For this we will slightly modify the previous function so that each row takes up three vertical spaces in the grid layout, which will give the space needed for the cross-correlation inputs. Then we will create the input widgets and assign them to their places.
<details>
    <summary>This will result in the following code:</summary>

    def BatchUpdateFiles(self):
        """Function to update the file list in the Batch analysis tab"""
        filelist=[file[5:] for file in glob.glob("data/*.npz")]
        for ii in reversed(range(len(filelist))):
            self.data, self.clusters, self.markers, self.time, self.framerate, self.datatype, self.history, self.identifier, self.channels, nomarker = SpikeFunctions.OpenRecording("data", filelist[ii])
            if len(self.clusters) == 0:
                filelist.remove(filelist[ii])
        for ii in reversed(range(len(self.chs_batchfiles))):
            self.chs_batchfiles[ii].setParent(None)
        self.chs_batchfiles=[QCheckBox(file, self.Tab_BatchAnalysis) for ii, file in enumerate(filelist)]
        self.gridLayout_14.removeWidget(self.btn_RunBatch)
        self.gridLayout_14.removeItem(self.vSp_BatchFiles)
        self.dsps_batchautotime=[QDoubleSpinBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        [dsps.setDecimals(3) for dsps in self.dsps_batchautotime]
        [dsps.setValue(2.000000000000000) for dsps in self.dsps_batchautotime]
        self.dsps_batchcrosstime=[QDoubleSpinBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        [dsps.setDecimals(3) for dsps in self.dsps_batchcrosstime]
        [dsps.setValue(2.000000000000000) for dsps in self.dsps_batchcrosstime]
        self.cbs_batchcrossch1=[QComboBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        self.cbs_batchcrosscl1=[QComboBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        self.cbs_batchcrossch2=[QComboBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        self.cbs_batchcrosscl2=[QComboBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        for ii, file in enumerate(filelist):
            self.gridLayout_14.addWidget(self.chs_batchfiles[ii], ii*3+1, 0, 1, 1)
            self.gridLayout_14.addWidget(self.dsps_batchautotime[ii], ii*3+1, 4, 1, 1)
            self.gridLayout_14.addWidget(self.dsps_batchcrosstime[ii], ii*3+1, 5, 1, 1)
            self.gridLayout_14.addWidget(self.cbs_batchcrossch1[ii], ii*3+2, 5, 1, 1)
            self.gridLayout_14.addWidget(self.cbs_batchcrosscl1[ii], ii*3+2, 6, 1, 1)
            self.gridLayout_14.addWidget(self.cbs_batchcrossch2[ii], ii*3+3, 5, 1, 1)
            self.gridLayout_14.addWidget(self.cbs_batchcrosscl2[ii], ii*3+3, 6, 1, 1)
        self.gridLayout_14.addWidget(self.btn_RunBatch, ii*3+5, 5, 1, 1)
        self.gridLayout_14.addItem(self.vSp_BatchFiles, ii*3+4, 2, 1, 1)

</details>

Now we need to expand this function with retrieving the channel, cluster and marker data for each file and adding those to the comboboxes. Since changing the channel will recheck the available clusters in the current code for the cross-correlation. We can either follow that, or have the comboboxes have static content. For this guide, we will go with updating the clusters dynamically. To prevent having to reimport the files every time a channel changes, we will store the channels, clusters and markers in a dictionary. This variable will be called `self.batchclusterinfo`. This variable will be initialised in `GUIMain.py`, specifically in the `__init__` function.

<details>
    <summary>Importing the data.</summary>
For the imports, we can use the `OpenRecording` function from `SpikeFunctions.py` again and reuse the for loop we created earlier to also import and later to store and set the data.\
The code for the import will be:

    self.data, self.clusters, self.markers, self.time, self.framerate, self.datatype, self.history, self.identifier, self.channels, nomarker = SpikeFunctions.OpenRecording("data", file)

</details>
<details>
    <summary>Storing the data.</summary>
To store the data we will use the dictionary variable mentioned earlier, named `self.batchclusterinfo`. We will be using the filenames as the keys.\
The code for that will be:

    self.batchclusterinfo[file] = {}
    for jj, chan in enumerate(self.channels):
        self.batchclusterinfo[file][chan] = [f'Cluster {clus[4][0]}' for clus in self.clusters[0]]

</details>
<details>
    <summary>Adding the clusters to the comboboxes</summary>
To add the clusters to the comboboxes, we can do that in the same for loop. The code for that will be:

    self.cbs_batchcrossch1[ii].addItems(self.channels)
    self.cbs_batchcrossch1[ii].addItems([f'Marker {key}' for key in self.markers.keys()])
    self.cbs_batchcrossch2[ii].addItems(self.channels)
    self.cbs_batchcrosscl1[ii].addItems(self.batchclusterinfo[file][self.channels[0]])
    self.cbs_batchcrosscl2[ii].addItems(self.batchclusterinfo[file][self.channels[0]])

</details>

There is one last thing left to do for this function, and that is to update the cluster comboboxes when the channel comboboxes are changed.
<details>
    <summary>Final function for updating the comboboxes</summary>
The code for connecting the text change of the channel comboboxes should be placed near the end or at the end, to prevent it from being ran an unnecessary amount of time. They should also be disconnected at the beginning of the function to prevent them from calling the functions while we are updating the comboboxes.

    def BatchUpdateFiles(self):
        """Function to update the file list in the Batch analysis tab"""
        [self.cbs_batchcrossch1[ii].currentTextChanged.disconnect() for ii in range(len(self.cbs_batchcrossch1))]
        [self.cbs_batchcrossch2[ii].currentTextChanged.disconnect() for ii in range(len(self.cbs_batchcrossch2))]
        filelist=[file[5:] for file in glob.glob("data/*.npz")]
        for ii in reversed(range(len(filelist))):
            self.data, self.clusters, self.markers, self.time, self.framerate, self.datatype, self.history, self.identifier, self.channels, nomarker = SpikeFunctions.OpenRecording("data", filelist[ii])
            if len(self.clusters) == 0:
                filelist.remove(filelist[ii])
        for ii in reversed(range(len(self.chs_batchfiles))):
            self.chs_batchfiles[ii].setParent(None)
        self.chs_batchfiles=[QCheckBox(file, self.Tab_BatchAnalysis) for ii, file in enumerate(filelist)]
        self.gridLayout_14.removeWidget(self.btn_RunBatch)
        self.gridLayout_14.removeItem(self.vSp_BatchFiles)
        self.dsps_batchautotime=[QDoubleSpinBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        [dsps.setDecimals(3) for dsps in self.dsps_batchautotime]
        [dsps.setValue(2.000000000000000) for dsps in self.dsps_batchautotime]
        self.dsps_batchcrosstime=[QDoubleSpinBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        [dsps.setDecimals(3) for dsps in self.dsps_batchcrosstime]
        [dsps.setValue(2.000000000000000) for dsps in self.dsps_batchcrosstime]
        self.cbs_batchcrossch1=[QComboBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        self.cbs_batchcrosscl1=[QComboBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        self.cbs_batchcrossch2=[QComboBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        self.cbs_batchcrosscl2=[QComboBox(self.Tab_BatchAnalysis) for _ in range(len(filelist))]
        for ii, file in enumerate(filelist):
            self.gridLayout_14.addWidget(self.chs_batchfiles[ii], ii*3+1, 0, 1, 1)
            self.gridLayout_14.addWidget(self.dsps_batchautotime[ii], ii*3+1, 4, 1, 1)
            self.gridLayout_14.addWidget(self.dsps_batchcrosstime[ii], ii*3+1, 5, 1, 1)
            self.gridLayout_14.addWidget(self.cbs_batchcrossch1[ii], ii*3+2, 5, 1, 1)
            self.gridLayout_14.addWidget(self.cbs_batchcrosscl1[ii], ii*3+2, 6, 1, 1)
            self.gridLayout_14.addWidget(self.cbs_batchcrossch2[ii], ii*3+3, 5, 1, 1)
            self.gridLayout_14.addWidget(self.cbs_batchcrosscl2[ii], ii*3+3, 6, 1, 1)
            self.data, self.clusters, self.markers, self.time, self.framerate, self.datatype, self.history, self.identifier, self.channels, nomarker = SpikeFunctions.OpenRecording("data", file)
            self.batchclusterinfo[file] = {}
            for jj, chan in enumerate(self.channels):
                self.batchclusterinfo[file][chan] = [f'Cluster {clus[4][0]}' for clus in self.clusters[0]]
            self.cbs_batchcrossch1[ii].addItems(self.channels)
            self.cbs_batchcrossch1[ii].addItems([f'Marker {key}' for key in self.markers.keys()])
            self.cbs_batchcrossch2[ii].addItems(self.channels)
            self.cbs_batchcrosscl1[ii].addItems(self.batchclusterinfo[file][self.channels[0]])
            self.cbs_batchcrosscl2[ii].addItems(self.batchclusterinfo[file][self.channels[0]])
        [self.cbs_batchcrossch1[ii].currentTextChanged.connect(lambda: batchclusterupdate(self)) for ii in range(len(filelist))]
        [self.cbs_batchcrossch2[ii].currentTextChanged.connect(lambda: batchclusterupdate(self)) for ii in range(len(filelist))]
        batchclusterupdate(self)
        self.gridLayout_14.addWidget(self.btn_RunBatch, ii*3+5, 5, 1, 1)
        self.gridLayout_14.addItem(self.vSp_BatchFiles, ii*3+4, 2, 1, 1)

Extra exercise: There are a lot of for loops that iterate over the same range, try to compact them!
</details>

For the last function we make, it should update the cluster comboboxes. To start we should clear the cluster comboboxes.

<details>
    <summary>Clearing the cluster comboboxes</summary>

    def batchclusterupdate(self):
        """Function to update the cluster comboboxes"""
        [self.cbs_batchcrosscl1[ii].clear() for ii in range(len(self.cbs_batchcrosscl1))]
        [self.cbs_batchcrosscl2[ii].clear() for ii in range(len(self.cbs_batchcrosscl2))]

</details>

Next, we should add cluster data based on the selected channel or marker.

<details>
    <summary>Adding cluster data</summary>

    def batchclusterupdate(self):
        """Function to update the cluster comboboxes"""
        [self.cbs_batchcrosscl1[ii].clear() for ii in range(len(self.cbs_batchcrosscl1))]
        [self.cbs_batchcrosscl2[ii].clear() for ii in range(len(self.cbs_batchcrosscl2))]
        for ii in range(len(self.cbs_batchcrossch1)):
            file = self.chs_batchfiles[ii].text()
            channel = self.cbs_batchcrossch1[ii].getCurrentText()
            try:
                clusters = self.batchclusterinfo[file][channel]
            except KeyError:
                clusters = []
            self.cbs_batchcrosscl1[ii].addItems(clusters)
            channel = self.cbs_batchcrossch2[ii].getCurrentText()
            try:
                clusters = self.batchclusterinfo[file][channel]
            except KeyError:
                clusters = []
            self.cbs_batchcrosscl2[ii].addItems(clusters)

</details>

That were all the functions that needed to be made in GUIFunctions.py.

## Connecting functions to GUI elements
To connect the new functions to the GUI, the `GUIMain.py` file should be modified by adding new functions in the class. These functions should disable/enable the elements of the GUI that should not be called while the function is running and call the appropriate (new) functions located within the `GUIFunctions.py` file.

#### Batch analysis feature example
For the batch analysis, there already is an empty function that can be used for it. It is located in `GUIMain.py` around line 220 by default, and is called `BatchAnalysis`. Firstly, we will be adding most of the variables we created in the previous functions to the `__init__` function in `GUIMain.py`.

<details>
    <summary>The variables to add</summary>
The variables that matter are those that have not been set before and are potentially used before they are being set. Although, in most cases even if they are always set before being used, it is good practice to always initialise them in this manner.

    self.chs_batchfiles = []
    self.batchclusterinfo = {}
    self.cbs_batchcrossch1 = []
    self.cbs_batchcrossch2 = []

</details>

Secondly, we will disable the appropriate buttons, for this we need to know which functions will be ran.

<details>
    <summary>Disabling the relevant buttons</summary>
The functions that have been used that connect in some way to a button are:

    SpikeFunctions.OpenRecording() which is connected to all the buttons to save files
    AverageWaveform() which is connected to the average waveform generation
    InterSpikeInterval() which is connected to the interspike interval generation
    AmplitudeDistribution() which is connected to the amplitude distribution generation
    AutoCorrelation() which is connected to the auto-correlation generation
    CrossCorrelation() which is connected to the cross-correlation generation
    BatchAnalysis() which is connected to the batch analysis

However, not all of these functions will be ran always. Since we can select which analyses will be performed over the datasets, we can use the selection method to indicate which buttons should be turned off and which can be left on.

<details>
    <summary>The code to get a list of booleans for which buttons to disable</summary>

    def BatchAnalysis(self):
        """
        Method for batch analysis, not implemented by default.
        See the wiki for how to implement this:
            https://github.com/LukSullock/SpikeAnalysis/wiki/Adding-functionalities-to-the-Spike-Analysis-Tool
        
        """
        batchfuncrun = [self.ch_AvgWave.isChecked(), self.ch_ISI.isChecked(), self.ch_AmpDis.isChecked(), self.ch_AutoCorr.isChecked(), self.ch_CrossCorr.isChecked()]

</details>
Now that we have the list of which analyses will be performed, we can use that list to disable the relevant buttons. Don't forget to add code to reenable all the buttons at the end of the function!

<details>
    <summary>Code to disable the buttons</summary>
Note that for reenabling the buttons, we can do without the if-statements, since it does not matter if we reenable an already enabled button.

    def BatchAnalysis(self):
        """
        Method for batch analysis, not implemented by default.
        See the wiki for how to implement this:
            https://github.com/LukSullock/SpikeAnalysis/wiki/Adding-functionalities-to-the-Spike-Analysis-Tool
        
        """
        batchfuncrun = [self.ch_AvgWave.isChecked(), self.ch_ISI.isChecked(), self.ch_AmpDis.isChecked(), self.ch_AutoCorr.isChecked(), self.ch_CrossCorr.isChecked()]
        self.btn_savefilt.setEnabled(False)
        self.btn_savefilt.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        self.btn_savedatasel.setEnabled(False)
        self.btn_savedatasel.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        self.btn_savespikes.setEnabled(False)
        self.btn_savespikes.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        self.btn_RunBatch.setEnabled(False)
        self.btn_RunBatch.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        if batchfuncrun[0]:
            self.btn_getwaveforms.setEnabled(False)
            self.btn_getwaveforms.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        if batchfuncrun[1]:
            self.btn_getisi.setEnabled(False)
            self.btn_getisi.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        if batchfuncrun[2]:
            self.btn_getamplitude.setEnabled(False)
            self.btn_getamplitude.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        if batchfuncrun[3]:
            self.btn_getautocorr.setEnabled(False)
            self.btn_getautocorr.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        if batchfuncrun[4]:
            self.btn_getcrosscorr.setEnabled(False)
            self.btn_getcrosscorr.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        
        
        
        self.btn_savefilt.setEnabled(True)
        self.btn_savefilt.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_savedatasel.setEnabled(True)
        self.btn_savedatasel.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_savespikes.setEnabled(True)
        self.btn_savespikes.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_RunBatch.setEnabled(True)
        self.btn_RunBatch.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_getwaveforms.setEnabled(True)
        self.btn_getwaveforms.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_getisi.setEnabled(True)
        self.btn_getisi.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_getamplitude.setEnabled(True)
        self.btn_getamplitude.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_getautocorr.setEnabled(True)
        self.btn_getautocorr.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_getcrosscorr.setEnabled(True)
        self.btn_getcrosscorr.setStyleSheet(u"background-color: rgb(0, 255, 0);")

</details>
</details>

Now that the relevant buttons are disabled, we can start adding the functions that need to be called.

<details>
    <summary>Final function in `GUIMain.py`</summary>

    def BatchAnalysis(self):
        """
        Method for batch analysis, not implemented by default.
        See the wiki for how to implement this:
            https://github.com/LukSullock/SpikeAnalysis/wiki/Adding-functionalities-to-the-Spike-Analysis-Tool
        
        """
        batchfuncrun = [self.ch_AvgWave.isChecked(), self.ch_ISI.isChecked(), self.ch_AmpDis.isChecked(), self.ch_AutoCorr.isChecked(), self.ch_CrossCorr.isChecked()]
        self.btn_savefilt.setEnabled(False)
        self.btn_savefilt.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        self.btn_savedatasel.setEnabled(False)
        self.btn_savedatasel.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        self.btn_savespikes.setEnabled(False)
        self.btn_savespikes.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        if batchfuncrun[0]:
            self.btn_getwaveforms.setEnabled(False)
            self.btn_getwaveforms.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        if batchfuncrun[1]:
            self.btn_getisi.setEnabled(False)
            self.btn_getisi.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        if batchfuncrun[2]:
            self.btn_getamplitude.setEnabled(False)
            self.btn_getamplitude.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        if batchfuncrun[3]:
            self.btn_getautocorr.setEnabled(False)
            self.btn_getautocorr.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        if batchfuncrun[4]:
            self.btn_getcrosscorr.setEnabled(False)
            self.btn_getcrosscorr.setStyleSheet(u"background-color: rgb(93, 93, 93);")
        
        GUIFunctions.BatchAnalysis(self, batchfuncrun)
        
        self.btn_savefilt.setEnabled(True)
        self.btn_savefilt.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_savedatasel.setEnabled(True)
        self.btn_savedatasel.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_savespikes.setEnabled(True)
        self.btn_savespikes.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_getwaveforms.setEnabled(True)
        self.btn_getwaveforms.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_getisi.setEnabled(True)
        self.btn_getisi.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_getamplitude.setEnabled(True)
        self.btn_getamplitude.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_getautocorr.setEnabled(True)
        self.btn_getautocorr.setStyleSheet(u"background-color: rgb(0, 255, 0);")
        self.btn_getcrosscorr.setEnabled(True)
        self.btn_getcrosscorr.setStyleSheet(u"background-color: rgb(0, 255, 0);")

</details>

The last thing to do before we are finished with adding the batch analysis, is to connect the batch analysis button to the `BatchAnalysis` function we created in `GUIMain.py`. This should be done in the `__init__` function.

<details>
    <summary>The last line to add</summary>

    self.btn_RunBatch.clicked.connect(self.BatchAnalysis)

</details>

You are now finished with adding the batch analysis to the GUI!\
In the next paragraph, a list of a few challenges varying in difficulty is added if you wish to try coding something extra without a guide.

### Potential extra challenges:
* Code a different method to be able to set parameters for the batch analysis from those mentioned, or think of your own method.
* Expand the Batch analysis to be able to optionally save the cluster data as .csv as well.
* Being able to select for each file individually in the batch analysis which analyses will be performed on it.
* Adjust the file selection in the batch analysis, so that it will only use the latest of a series of data files.
* Speed up the batch analysis by modifying the code so that it no longer plots the figures during the batch analysis, only saving the figures.
* Add the feature to be able to increase or decrease bin sizes for interspike interval, amplitude distribution, auto-correlation and/or cross-correlation.
* Add the feature to be able to set the time before and after the onset individually in cross-correlation.


[PyQt]: https://github.com/LukSullock/SpikeAnalysis/wiki/Intro-to-Python#creating-a-gui-with-pyqt5
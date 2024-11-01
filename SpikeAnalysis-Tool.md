# Installing the Spike Analysis Tool
This tool can be installed by downloading the code as a zip and extracting the file. The tool can be launched by running main.py from a shell, terminal or IDE with python installed.

# Updating the Spike Analysis Tool
The tool can be updated by redownloading the zip file and replacing the old .py files with the new ones.

# Functions of the tool
After running main.py, you will get the following window:
 
![Screenshot 2024-10-31 143615](https://github.com/user-attachments/assets/c53cda7a-5ed7-44be-9566-7f86fd9d55c3)

1. This is the plot window, any plots that are not plotted in an external window will be plotted here with a tab for every plot.
2. This is the settings area. From top to bottom in the middle column:  
   - You can select your file.  
   - You can select the channels you aim to analyse.  
   - Set the condition name.    
     - The name typed here will be appended to the output name.  
   - Set the output name.  
   - Set the minimum distance between peaks.  
   - Set the thresholds.  
     - Hovering over the input line with your mouse, will show a tooltip explaining how it should be filled in.  
   - Set the cut-off threshold.
   - Set the time intervals.
     - Hovering over the input line with you mouse, will show a tooltip explaining how it should be filled in.  
- From top to bottom in the right column:
   - A button to update the listed file list.
   - A button to plot the whole recording.
   - A checkbox to flip the data.
     - This will cause new plots and data to have positive and negative values inverted.
   - A button to plot the thresholds and time frames in the last opened whole recording plot.
3. This area has a list of checkboxes to select which plots are created.
4. This area has a from top to bottom:
   - A checkbox to select if the plots are created in the plot window or in separate windows.
   - A button to run the spike sorting, but not save it.
   - A button to close all currently opened plots.
5. These are the buttons to run the spike and save it, and a button to quit the tool.
6. This is the menu button. It has the following options:
   - Open file...
     - Currently not useable
   - Set filters
     - Currently not useable
   - Batch analysis
     - This will open a new window for a batch analysis.  

      ![image](https://github.com/user-attachments/assets/47ffbbbe-b0ad-48cd-ae41-cbd8b64edd11)
  
     - In this window you will see a line for every time frame selected for every channel. On this line you can see the channel and time frame, followed by an edit field where you can put in the thresholds. In the last column there is a checkbox to enable the cut-off threshold and a spin box to set the cut-off threshold.
     - The buttons on the bottom are from left to right:
       - The button Cancel closes the window.
       - The button Run batch runs the spike sorting for channel and timeframe combination, but does not save it.
       - The button Save and run batch runs the spike sorting for channel and timeframe combination and saves it.
   - Plot selections live
     - Toggling this on will plot the thresholds and timeframes directly well typing
     - Note that this can slow down the tool while editing the lines for thresholds and timeframes.
7. This is the progress bar. Updates on plots will be displayed here.

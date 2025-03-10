This is an overview of the functionality of the tool. A walkthrough can be found here: [Spike Analysis Tool walkthrough][walkthrough]

# Preparing data files
The tool can be used by placing all your datafiles in the data folder located within the extracted zip file. A datafile consists out of an audiofile with the .wav file type and an optional marker file with the .txt filetype. The marker file should have the same name as the audiofile appended with -events.   For example:  
 - Audio file: example.wav
 - Marker file: example-events.txt  
  
The marker file should be in the form of a comma separated list of the marker identifier and the time stamp.

All plots have their own toolbar, which can be used to zoom, pan, configure subplots and subplot axes, and to save the plot.  
# Importing data files
<img width="1280" alt="Screenshot 2025-03-09 173208" src="https://github.com/user-attachments/assets/2283053c-b767-44b2-b40c-d21d83ebfafb" />

Data can be imported by selecting the file within the tool via either pressing the green "Import file" button or the "Import file" action found within the menu. When using the button for this instead of the option in the Menu, this will automatically create plots in the Import data, Filter data, and Data selection tab. Marker files with the correct name are imported automatically, but they can be loaded manually by pressing the button for that in either the Import data or Data selection tab. When importing a .npz, plots in the Spike sorting tab will be created automatically as well, if the data contains spike sorting data.  
Additionally, importing data will result in some file information to be displayed. Namely, the filename, the shape of the data, the framerate, the data type, the signal to noise ratio (SNR), if there are markers loaded, and the identifier.  
 - Filename: name of the file imported
 - Data shape: (rows, columns) of the data, the rows should be the amount of channels, and the columns the datapoints per channel
 - Framerate: framerate in samples per second, can be edited from the GUI
 - Data type: type of the data, for files saved with the Spike Analysis Tool, this is SpikerBox
 - SNR: calculated signal to noise ratio per channel. Ranges from 0 to 1, higher values denote a better signal.
 - Markers: states if markers are loaded or not. Marker time stamps per identifier can be viewed in the Data selection tab.
 - Identifier: identifier of the subject from which the data originated, can be edited in the GUI

# Filtering data
<img width="1280" alt="Screenshot 2025-03-09 173300" src="https://github.com/user-attachments/assets/d7b5074b-e9a4-4196-b8c2-795a1e18f8f8" />

In the Filter data tab, there will be two plots shown after data has been imported, one showing the raw data, and the other shows the Fast Fourier Transform (FFT).  
Filters can be set in the upper left of the tab, and selecting both High pass and Low pass, will result in a Band pass filter. The filters have a MATLAB-style IIR filter design. The orders used for the filters is the 2nd order, and the quality for the notch filter is set to 30. Pressing the button "View filtered data" will show two new plots below the already present plots. One with the filtered signal, and the other with the filtered FFT. Pressing the button "Apply filters" will apply the filters to the imported data.  
Data can be saved by pressing the "Save data" button. This will by default append _filt to the filename of the imported data file.

# Data selection
<img width="1280" alt="Screenshot 2025-03-09 173335" src="https://github.com/user-attachments/assets/8b30df75-7f6f-476a-b51d-4f5e6154be5a" />

In the Data selection tab, the marker time stamps can be viewed per marker identifier. A plot shows the data signal, with the markers. Different marker groups have different colours. Data selection can be done via time frames and channels. Time frames are applied to all selected channels. Setting no time frames will default to the entire recording. Pressing the button "View data selection", will show a preview of the data selected in the plot. Applying the data selection to the data can be done by pressing the "Apply data selection" button.  
Data can be saved by pressing the "Save data" button. This will by default append _datasel to the filename of the imported data file.

# Spike sorting
<img width="1280" alt="Screenshot 2025-03-09 173413" src="https://github.com/user-attachments/assets/a1ecd2ca-0888-4f37-aaa1-d1ae77aa1ec1" />

Spike sorting is done via amplitude thresholds, a cut-off threshold and a proportional lower threshold which needs to be crossed before the tool starts searching for a new spike. There can be any number of thresholds, both negative and positive, and a single cut-off threshold. Spike sorting will result in two plots, both of which show the data, the markers and the spike sorting data. The first plot shows the location with a dot marking a spike above the data, and the second plot on the spike itself. Every cluster has their own colour, which are denoted as a legend in the first plot. Spike sorting data can be saved or exported as a .csv file. Exporting only includes spike timestamps per cluster, and information about the data file.

# Average waveforms
<img width="1280" alt="Screenshot 2025-03-09 173430" src="https://github.com/user-attachments/assets/5a9f99a0-f37e-4708-845f-a3f4c7f1348f" />

Average waveform plots are generated per cluster per channel when pressing the "Average Waveforms" button. Each plot includes the average of all the waveforms in red, and the standard deviation in orange.

# Interspike intervals
<img width="1280" alt="Screenshot 2025-03-09 173448" src="https://github.com/user-attachments/assets/57a233fe-0434-4d8e-95f7-2585a186496c" />

The "Interspike interval" button generates a single plot containing the normalised distribution of intervals on a log scale for each cluster in their own colour. Values are normalised to the whole data set.

# Amplitude distribution
<img width="1280" alt="Screenshot 2025-03-09 173506" src="https://github.com/user-attachments/assets/2297a95f-e74c-431b-92bf-801144325542" />

The "Amplitude distribution" button generates a single plot containing the normalised distribution of amplitudes for each cluster in their own colour. Values are normalised to the whole data set.

# Auto-correlation
<img width="1280" alt="Screenshot 2025-03-09 173525" src="https://github.com/user-attachments/assets/fceca2dc-fd3f-40a4-a0cf-3efa7e5300c2" />

Auto-correlogram plots are generated per cluster per channel when pressing the "Auto-correlation" button. The time window can be edited, and defaults to 2 seconds. The number of spikes at time 0 are set to 0 to make plots more readable, and the total number of spikes is displayed in the plot. Data is clustered per millisecond.

# Cross-correlation
<img width="1280" alt="Screenshot 2025-03-09 173540" src="https://github.com/user-attachments/assets/8268a06f-be60-4164-8819-274f1fa423cc" />

The "Cross-correlation" button generates a plot with the cross-correlation of the selected clusters and/or markers. The time window can be edited and defaults to 2 seconds. Data is clustered per millisecond.

[walkthrough]: https://github.com/LukSullock/SpikeAnalysis/wiki/Spike-Analysis-Tool-walkthrough
# Preparing data files
The tool can be used by placing all your datafiles in the data folder located within the extracted zip file. A datafile consists out of an audiofile with the .wav file type and an optional marker file with the .txt filetype. The marker file should have the same name as the audiofile appended with -events.   For example:  
 - Audio file: example.wav
 - Marker file: example-events.txt  
  
The marker file should be a comma separated list of the marker identifier and the time stamp.

All plots have their own toolbar, which can be used to zoom, pan, configure subplots and subplot axes, and to save the plot.  
# Importing data files
### include picture ###
Data can be imported by selecting the file within the tool. When using the button for this instead of the option in the Menu, this will automatically create plots in the Import data, Filter data, and Data selection tab. Marker files with the correct name are imported automatically, but they can be loaded manually by pressing the button for that in either the Import data or Data selection tab. When importing a .npz, plots in the Spike sorting tab will be created automatically as well, if the data contains spike sorting data.  
Additionally, importing data will result in some file information to be displayed. Namely, the filename, the shape of the data, the framerate, the data type, the signal to noise ratio (SNR), if there are markers loaded, and the identifier.  
 - Filename: name of the file imported
 - Data shape: (rows, columns) of the data, the rows should be the amount of channels, and the columns the datapoints per channel
 - Framerate: framerate in samples per second, can be edited from the GUI
 - Data type: type of the data, for files saved with the Spike Analysis Tool, this is SpikerBox
 - SNR: calculated signal to noise ratio per channel. Ranges from 0 to 1, higher values denote a better signal.
 - Markers: states if markers are loaded or not. Marker time stamps per identifier can be viewed in the Data selection tab.
 - Identifier: identifier of the subject from which the data originated, can be edited in the GUI

# Filtering data
### include picture ###
In the Filter data tab, there will be two plots shown after data has been imported, one showing the raw data, and the other shows the Fast Fourier Transform (FFT).  
Filters can be set in the upper left of the tab, and selecting both High pass and Low pass, will result in a Band pass filter. The filters have a MATLAB-style IIR filter design. The orders used for the filters is the 2nd order, and the quality for the notch filter is set to 30. Pressing the button "View filtered data" will show two new plots below the already present plots. One with the filtered signal, and the other with the filtered FFT. Pressing the button "Apply filters" will apply the filters to the imported data.  
Data can be saved by pressing the "Save data" button. This will by default append _filt to the filename of the imported data file.

# Data selection
### include picture ###
In the Data selection tab, the marker time stamps can be viewed per marker identifier. A plot shows the data signal, with the markers. Different marker groups have different colours. Data selection can be done via time frames and channels. Time frames are applied to all selected channels. Setting no time frames will default to the entire recording. Pressing the button "View data selection", will show a preview of the data selected in the plot. Applying the data selection to the data can be done by pressing the "Apply data selection" button.  
Data can be saved by pressing the "Save data" button. This will by default append _datasel to the filename of the imported data file.

# Spike sorting

# Average waveforms

# Interspike intervals

# Amplitude distribution

# Auto-correlation

# Cross-correlation

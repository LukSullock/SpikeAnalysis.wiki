# Preparing data files
The tool can be used by placing all your datafiles in the data folder located within the extracted zip file. A datafile consists out of an audiofile with the .wav file type and an optional marker file with the .txt filetype. The marker file should have the same name as the audiofile appended with -events.   For example:  
 - Audio file: example.wav
 - Marker file: example-events.txt  
  
Sample data can be found in the saved folder.

# Recording data

# Importing data files
Data can be imported by selecting the file within the tool. This will automatically create a whole recording plot. The vertical lines in this plot denote the marker locations. Next to the button to plot the thresholds and time intervals, a list is now visible with all the marker keys and their timestamps.  

# Filtering data

# Running the tool
After the data is imported and filtered, you can set thresholds and time frames. Pressing the button to set the thresholds and time frames will plot them in the whole recording plot that was last selected. For example:
<img width="1280" alt="Screenshot 2024-10-31 155820" src="https://github.com/user-attachments/assets/c84e349b-6c52-4676-b5bc-eba5585dec2c">
The horizontal lines denote the thresholds, and the red boxes signify the areas of the cut-off threshold and the area outside the chosen time frames.\
Once the channels are selected, and the thresholds and time intervals are filled in, you can select which plots you want to make. Selecting the `Select all` option will select or unselect all options. The available plots are:
1. Raw Recording: A plot of the raw data, without markers, thresholds and time frames.
2. Selected time frames: A plot of the data within the selected time frames, including markers and thresholds.
3. Spike Sorting: A plot showing the data within the selected time frames, including the cut-off threshold, and a row of dots for every cluster denoting the found peaks locations.
4. Average Waveform: multiple plots, one for every cluster in every channel. Every plot shows the average waveform for it's cluster in it's channel, from -5ms relative to the peak to +10ms relative to the peak.
5. Interspike Interval: An histogram showing intervals between peaks.
6. Amplitude distribution: An histogram showing the amplitudes of found peaks.

# Batch run
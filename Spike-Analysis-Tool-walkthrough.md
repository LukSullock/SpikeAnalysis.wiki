This is a guide intended to show you how to use the Spike Analysis Tool.

## Opening the program
After downloading the program, it should be extracted by right clicking on the zip file and then clicking 'extract all'. It is recommended to put your datasets in the data subfolder for easy navigation. Afterwards, it can be started by opening and running the 'main.py' file in the Spyder IDE or similar program or directly running it via a shell. Once ran, the following window will open. Note that the different areas in this image are marked in red.

![Screenshot 2025-06-20 205627](https://github.com/user-attachments/assets/e2fbec01-729c-4e8b-82cd-14ba0c597675)

## Importing data
1. Click 'Import data'
2. In the window that pops up, navigate to the dataset you want to import. In this walkthrough the dataset 'grasshopper_doublespike.wav' located within the data folder will be used.
3. Select the dataset and click on 'Open'. Importing the grasshopper dataset will result in the following data to appear.
    - You can save a plot as an image by clicking on the save icon located above a plot. This will save the plot as it is shown currently.


![Screenshot 2025-06-20 210133](https://github.com/user-attachments/assets/e20f0f10-3088-4754-925d-5b6816e740ba)

The important things to note are that the amplitude is measured in Arbitrary Units (A.U.) and the information in the 'Data information' area. The amplitude measured in A.U. entails that the amplitude of datasets and channels cannot be compared directly to each other, only direct comparisons within a channel are valid. Make sure the filename corresponds to the dataset you wanted to import. The shape is in the format '(channel count, datapoint count)'. The framerate denotes the amount of datapoints per second, for the SpikerBox, this is generally 10,000. The datatype will set to 'SpikerBox' by default. The SNR denotes the Signal to Noise Ratio, and the closer this is to 1, the better the signal is. Next are the markers, if your dataset comes with a marker file, it should automatically import them and display that markers have been imported. If this is not the case, check your file names or import the markers manually by pressing the 'Load from file' button. This dataset does not come with a marker file, so it should say that there are no markers. Lastly, the identifier defaults to '001' and can be changed so that the dataset can be identified, for example using participant number.

    Long import times can be caused by the channels and datapoints having swapped.
    To check if this is the case, restart the program and then click on 'Menu', then 'Import file…' and import the file.
    This way the program imports the data without plotting it, resulting in faster importing times.
    Now check the shape of the datasets. If its shape is incorrect, the data should be transposed manually.

The raw data can be explored using the 'Plot toolbar'. Clicking the magnifying glass, allows you to zoom in by left clicking and dragging over the area you want to zoom into and zooming out can be done by right clicking and dragging over the area you want to zoom out of. Clicking the four outward point arrows allows you to move the view by left clicking and moving you mouse. The current view of the plot can be saved as an image by clicking the save icon in the toolbar. This will open a new window in which you can navigate to the location in which you want to save and name the image. By clicking on the home icon, you go back to the original view of the plot. The sideway arrows allow you to undo and redo zooming and moving.
In this dataset, artifacts appear from approximately 26.7 seconds. Artifacts can be identified by random noise that spikes above the noise layer. The noise layer is identified by the general height in which random noise appears.

## Filtering data
Going to the 'Filters' tab, you get the following screen:

![Screenshot 2025-06-20 214356](https://github.com/user-attachments/assets/3d15d707-cd1d-4c5e-a869-b9b2f1bd9123)

On the left you can see the filter settings, and to the right of those, there are 4 plot areas. The upper left plot shows the raw data, and the upper right plot shows the Fast Fourier Transform (FFT). The FFT shows how prevalent each frequency is in the data. Filtering data is generally needed to reduce noise. Common filters used are a 50Hz notch filter and a 10 to 500Hz bandpass filter. The notch filter is to account for electronical devices, which generally run at a 50Hz alternating current. The bandpass filter is to filter frequencies which tend to be outside the action potential interval range (2-100ms). The grasshopper dataset already shows a dip at 50Hz, since it was recorded with a 50Hz notch filter.

1. Decide if you need filters, generally a 50Hz notch filter is advised. A bandpass filter can be applied by selecting both 'High pass' and 'Low pass'
   - The grasshopper dataset was already filtered with a 50Hz notch filter during recording, so a notch filter won't be necessary.
   - Normally, this dataset would be good enough to continue without filtering. For this walkthrough a low pass filter will be applied anyway.
   - If you decide to not add filters, skip to the 'Selecting data' section.
2. Select the filters you want to apply and set them to the correct value
   - For now a 500Hz low pass filter has been selected.
3. Click on 'View filtered data'
4. The lower left plot now shows the filtered data, and the lower right plot the FFT of the filtered data.
5. Inspecting the filtered data reveals that the spikes are less prominent, and harder to sort based on amplitude compared to the unfiltered data.
   - The data can be inspected by clicking on the magnifying glass above the plot for zooming. Left click and drag to zoom in, right click and drag to zoom out. Panning the plot can be done by clicking on the icon with 4 arrows pointing outward, left of the magnifying glass. Left click and drag to pan.
6. Redoing step 1-5 with a 1000Hz low pass filter, shows filtered data where it is still possible to sort the spikes based on amplitude.
7. Once you got the filters you want to use, click on 'Apply filters'
8. (Optional) It is recommended to save your data by clicking on the 'Save data' button.
9. (Optional) Save the plots by clicking on the save icon located above the respective plot.

After applying the 1000Hz Low pass filter, your window should look like this:

![Screenshot 2025-06-22 162739](https://github.com/user-attachments/assets/e4d44014-851c-4fca-99c3-9e54da3657dc)

    To check if you have correctly applied a tool, click on 'Menu', then 'File history'.
    This will open a pop-up window, detailing everything that has been applied to the loaded data.

## Selecting data
Going to the 'Data selection' tab, you get the following screen:

![Screenshot 2025-06-22 164211](https://github.com/user-attachments/assets/7beff731-1c92-4a9f-a79d-93285bb547cf)

In the lower left area, you can select the time frames. Additional time frames can be added by clicking on the '+' and the latest time frame can be removed by clicking on the '-'. In the area to the right, you can select the Channels, by default all channels are selected. If there are any markers imported, they will appear as the marker name with a list of timestamps after it in the 'Marker list area'. This dataset has no corresponding markers, but markers can be imported manually by clicking on the 'Load markers' button beneath the area. Above these areas, the data is displayed. If you applied filters, this will be the filtered data, otherwise the raw data. If markers are imported, they will show up as vertical lines. Different marker names will have different colours. Channel selection is generally done if you want to focus on a specific channel. For the grasshopper dataset, the focus will be on channel 1. Time frames are generally used to exclude artifacts or focus on the time window in which the experiment was done. As discussed earlier, artifacts appear around 26.7 seconds in the dataset, so a selection from 0 to 26.65 seconds will be made to include as much of the experimental data as possible.

1. Decide if data selection is necessary, it generally used to exclude artifacts, or focus on specific parts of the data.
   - For the grasshopper dataset, a selection will be made from 0 to 26.65 seconds on channel 1.
2. Click on 'View data selection'
3. Verify that you have included all the data you want include.
4. Click on 'Apply data selection'
   - Note that after applying a data selection with time frames, you will no longer be able to filter the data.
5. (Optional) It is recommended to save your data by clicking on the 'Save data' button.
6. (Optional) Save the plot by clicking on the save icon located above the plot.

After applying the 0 to 26.65 seconds on channel 1 data selection, your window should look like this:

![Screenshot 2025-06-22 170321](https://github.com/user-attachments/assets/b00e6abd-47a1-4f19-ba14-40ec60df2360)

## Sorting spikes
Going to the 'Spike sorting' tab will result in the following screen:

![Screenshot 2025-06-22 170823](https://github.com/user-attachments/assets/9e5c529a-9ede-4165-a883-963725e26f46)

This screen contains two plot areas, of which only one displays the loaded data currently. Once spikes have been sorted into clusters, both plot areas will show the loaded data with spikes marked using coloured dots. The plot areas differ in the way these dots are displayed. In plot area 1, all the dots will be above the data, and this plot will contain the legend denoting which cluster has which colour. Plot area 2, on the other hand, will show all the dots on their respective spikes and has the thresholds as horizontal lines. To add a threshold, click on the '+' in the 'threshold selection area'. To remove the last threshold, click on the '-' in this area. One cut-off threshold can be added, in the case this is positive, all spikes above this threshold will be ignored, in the case it is negative, all spike below the threshold will be ignored. The threshold recurrence denotes the fraction of the amplitude below which the signal needs to go, before the program will look for a new spike. It can be changed, but it is recommended to leave it at the default of 0.80.

1. Inspect your data and estimate where your first thresholds should approximately be. You can estimate this by searching for the amplitudes around which the peaks appear to cluster. These do not have to be perfect in the first try, since they will be verified and adjusted as needed.
   - Looking at the dataset, it would be tempting to set the first thresholds at 2000A.U. and 4000A.U., since peaks cluster around
   - The positive and negative peaks imply that these spikes are going in opposite direction. It is not possible to determine in which direction they go. So depending on the hypothesis you are intending to validate, decide if you want both positive and negative thresholds, one of both, or both in separate spike sortings.
2. Fill in the thresholds and click on 'Sort spikes'. After sorting the spikes into the clusters with thresholds 2000A.U. and 4000A.U. you should get the following screen.
   - It does not matter in which order you fill in the thresholds, they are sorted automatically, and duplicates are removed.

![Screenshot 2025-06-22 174442](https://github.com/user-attachments/assets/5fc7265f-4f7a-4e4c-8432-925d0f18775a)

    Note that the legend is currently displayed within the data
    - This can be solved by clicking on the icon the graph and arrow going to the upper right, left of the save icon.
    - A window will pop up with figure options.
    - Under 'Axes' either decrease the 'X-Axis' 'Min' or 'Y-Axis' 'Min', or increase the 'X-Axis' 'Max' or 'Y-Axis' 'Max'.
    - Click on 'Apply'
    - The legend will automatically move to a corner where it is less obstructive.
    - For further screenshots, the 'X-Axis' 'Max' has been increased to make space for the legend on the right side of the plot.

3. In the 'spike sorting plot area 2' you can broadly verify your clusters by checking if the horizontal lines are where you want them.
4. In the 'Spike sorting' tab, adjust the thresholds as necessary, and click on 'Sort spikes'.
5. Repeat step 3 and 4 until they broadly appear correct.
6. Go to the 'Average waveform' tab, the screen should like this:

![Screenshot 2025-06-22 182504](https://github.com/user-attachments/assets/ddc40db2-cb67-4eaa-9175-255550a85752)

In the middle of the screen there is an area for all the average waveforms plots. Every cluster will have one plot for every channel, they will be displayed as a tab widget, showing the plots one at a time.

7. Click on the 'Average waveforms' button.
8. Inspect all the average waveforms plots. Check if the waveforms hold the necessary features of an action potential
   - The opaque red line shows the average waveform, the opaque orange lines show the ±standard deviation. All the normal waveforms are shown as coloured transparent lines.
   - The main features you are looking for is the sharp peak and the hyperpolarisation, with the noise averaging out to 0.
   - Note that the average waveform will not always look perfect, which can happen for a multitude of reasons. For example two different cluster spiking very close to one another.

With the thresholds 2000A.U. and 4000A.U., after clicking on the 'Channel 1 Cluster 2000' tab, the screen will look like this:

![Screenshot 2025-06-22 182921](https://github.com/user-attachments/assets/74d3fd36-02bb-42bc-8f3d-85daae3bc38d)

Note that peak at 0ms appears to be the hyperpolarisation of the peaks at approximately 1ms. This indicates that the threshold set at 2000 does not contain any action potentials, but by looking at the waveform, the threshold could be set to -5000A.U. instead if we want to have both negative and positive thresholds. If we only wanted to have positive thresholds, the threshold 2000 should just be removed.

9. If there is any clear indication to change thresholds, go to step 4, otherwise continue.
   - If there was an indication to change thresholds, but you are not able to properly determine what to change the thresholds to, continue to the next steps. Later steps might be able to give a better indication for new threshold values, and the last step gives potential solutions if it remains unclear.
   - There was a clear indication to change the thresholds, so these have been changed to 4000A.U. and -5000A.U.

10. Go to the 'Interspike interval' tab, it will show the following screen:

![Screenshot 2025-06-22 185328](https://github.com/user-attachments/assets/b5474519-503d-46d9-8fc7-664f29aa8796)

11. Click on the 'Interspike interval' button. With the thresholds 4000A.U. and -5000A.U., you will get the following screen:

![Screenshot 2025-06-22 185739](https://github.com/user-attachments/assets/bf446baf-8d24-4f4a-90f4-db30c182f0f7)

Note that the x-scale is logarithmic. Also note that intervals will be rounded up, so if you have a bar ending at 2.5ms, it means that there are spikes within 2.5ms of each other. You can hover your mouse over a spot in the plot, and in the top right of the plot area, the coordinates of the point you are hovering over will appear.

12. Inspect the interspike interval plot. An indication that you have more than one unit or noise within a cluster could be when you have spikes in a cluster within 2ms of each other.
    - If you have an indication of spikes within 2ms of each other, the following steps might give an indication which clusters should changed or added and the last step will give potential solutions if you do not get a clear indication.

13. Go to the 'Amplitude distribution' tab, it will show you a similar screen to the initial 'Interspike interval' tab, the only difference being that the 'Interspike interval' button is named 'Amplitude distribution' in this screen.
14. Click on the 'Amplitude distribution' button. With the thresholds 4000A.U. and -5000A.U., you will get the following screen:

![Screenshot 2025-06-22 191114](https://github.com/user-attachments/assets/322def9f-a13f-49f8-a277-251535864a2d)

15. Inspect the amplitude distribution plot.
    - It is ideal when your clusters have a binomial distribution, but a skewed distribution is acceptable as well. If you see bimodal, or multimodal distributions, it is a clear indication that a new thresholds should be placed in the middle of the valleys.
    - Note that, especially with clusters that have few spikes, it can be unclear what kind of distribution a cluster has.
16. If there is a clear indication to change thresholds, go to step 4, otherwise, continue.
17. Go to the 'Auto-correlation' tab, you will see the following screen:

![Screenshot 2025-06-22 192131](https://github.com/user-attachments/assets/47c16560-c3e7-4b28-ace7-e15bc120e714)

How many seconds are displayed after the spikes is adjustable with the auto-correlation settings. Just like the 'Average waveform' tab, the 'Auto-correlation' tab has an area for all the auto-correlation plots. Every cluster will have one plot for every channel, they will be displayed as a tab widget, showing the plots one at a time.

18. Set the amount of time in seconds you want to evaluate after each spike.
19. Click on the 'Auto-correlation' button, this will result in the following screen:

![Screenshot 2025-06-22 193127](https://github.com/user-attachments/assets/598a4bdf-10b1-45e2-abbd-d0d0b2d9b443)

N denotes the total amount of spikes within the cluster, not the total amount displayed. Note that intervals will be rounded up, so if you have spikes at 2ms, it means that there are spikes within 2ms from each other.

20. Inspect the auto-correlation plots. Similarly to the interspike interval plots, an indication that you have more than one unit or noise within a cluster could be when you have spikes in a cluster within 2ms of each other.


        -Note that you will not always be able to perfectly split the data in to clusters,
        sometimes it simply is not feasible to split a cluster that has spikes too close to each other.-

21. If there is any indication that you have multiple units in the same cluster, a solution could be to increase or decrease the thresholds surrounding the clusters by relatively small margins, or to add more thresholds. Inspecting the spike sorting plots can help with locating this. Another way to locate which spikes are close to each other is to click on the 'Export as .csv' button in the 'Spike sorting' tab. This will create a .csv file with all the cluster data in it. With the cluster data you can create the interspike intervals in excel, and find out which spikes are too close to each other. Once found, you can determine if it is feasible to split the cluster in two, or to leave it as is. Go to step 4 if you have thresholds to adjust, otherwise continue.


Depending on your system and Excel settings, Excel might not open the .csv file correctly. In one of these cases, Excel does not use the correct column and decimal separators. If this is the case, it is recommended to use Rstudio (or Python) to import the dataset and do further data analysis there. If excel has to be used, here are some steps to open the files correctly.

<details>
    <summary>Excel steps to correctly open files (in Dutch)</summary>

1. Open Excel

2. In instellingen, zet Excel op Amerikaans en decimaalteken op een punt `.`

3. Gegevens -> Gegevens ophalen -> Uit bestand -> Uit tekstbestand/CSV -> Geen gegevens detecteren -> Laden

4. Markers toevoegen aan het excel bestand door te copy-pasten vanuit het tekst bestand

5. Excel op Nederlands zetten

6. Vervang punten met komma's in de eerste twee kolommen via control + F (cmd + F op Macbook) -> alles vervangen
</details>

22. (Optional) It is recommended to save your data after finalising your clusters by clicking on the 'Save data' button in the 'Spike sorting' tab.
23. (Optional) Save the plots by clicking on the save icon above the respective plot.


## Cross-correlation
Going to the 'Cross-correlation' tab, you will get the following screen:

![Screenshot 2025-06-22 195949](https://github.com/user-attachments/assets/cc8769b2-3fc9-435f-aaff-ef067da71265)

In the bottom left, the cross-correlation settings can be adjusted. This includes the time that is displayed before and after each spike and which markers/clusters are correlated. A marker name can be correlated with a cluster, or a cluster can be correlated with another cluster. For cross-correlation, cluster data needs to be loaded, this can be obtained by either importing a dataset that had cluster data when it was saved, or by sorting spikes.

1. Select the clusters/markers you want to cross-correlate and set the time you want to evaluate before and after each spike.
2. Click on the 'Cross-correlation' button. With the correlation between clusters -5000 and 4000A.U., you will get the following screen:

![Screenshot 2025-06-22 200836](https://github.com/user-attachments/assets/4626e9df-5ba2-4bec-94c7-b0f51aaf94f9)

3. (Optional) Save the plot by clicking on the save icon located above the plot
4. Repeat for all the clusters you want to compare.

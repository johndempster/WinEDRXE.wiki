To review a recording after it has been acquired and stored in a data file, select one of the signal viewing options from the View menu. The **Compressed View** option displays the complete recording in compressed into a single window, with the facility to zoom into selected regions. The **Page View** option displays the un-compressed `recording within a single channel as a sequence of lines on page.

## Compressed View

To display the recorded signal in the compressed view, select **View > Compressed View** to open the Compressed View window. 

<img width="857" height="697" alt="Image" src="https://github.com/user-attachments/assets/2d98ad86-7b11-4366-b228-675eea9994fe" />


The display window shows a segment of the recorded signals. The displayed segment can be scrolled through the recorded signals using the display scroll bar or moved to a specific time point within the recorded file by entering a value into the Start Time box and pressing the return key.

<img width="466" height="42" alt="Image" src="https://github.com/user-attachments/assets/306e344b-6f2a-44c7-a126-e5dec7537335" />

The size of the displayed segment can be increased or decreased in duration by clicking the arrow buttons or by entering a specific value and pressing the return key.

<img width="142" height="41" alt="Image" src="https://github.com/user-attachments/assets/8d9a648f-c63d-42b3-877e-b21d95ddb9d0" />



**Vertical Magnification**

The vertical magnification of each plot can be expanded by moving the mouse to the upper limit of the region, pressing the left mouse button, drawing a rectangle to indicate the region and releasing the mouse button. 

<img width="573" height="208" alt="Image" src="https://github.com/user-attachments/assets/f2e504d9-5752-44d0-bbd2-82c44b97e334" />

The vertical magnification and position of the displayed region within the recording can also be adjusted using the

<img width="32" height="65" alt="Image" src="https://github.com/user-attachments/assets/1ec475ca-493c-4d0d-882d-89c3752ba6ef" />
  
buttons at the right edge of each plot. Individual channels can be added/removed from the display by clicking the

<img width="53" height="29" alt="Image" src="https://github.com/user-attachments/assets/7fc68870-9e2b-4c36-a51f-172151eee558" />

button at the left edge of each channel. The vertical area of the display devoted to each channel can be adjusted by dragging the top/left edge of each channel Y axis up or down.

All channels can be set back to minimum magnification by selecting **View Zoom Out (All)**

or set to an optimal magnification ( signal min - 10% to max + 10%) by selecting **View > Zoom In (All)**

**Low & High Pass Display Filters**

Low- and high-pass filtering can be applied to the displayed trace by ticking the Low Pass or High Pass Display Filter options. The half-power cut-off frequency of each filter can be set by entering a value into its cut-off box. Note. Display filtering only affects the display of the signal traces. Recorded signal data points and measurements remain unchanged.

<img width="388" height="79" alt="Image" src="https://github.com/user-attachments/assets/326973f0-d704-42e4-ab50-891ff78d1839" />

## Page View

To view a section of a selected channel within the digitised recording as a series of sequential records on a page, select **View > Page View** to open the window. 

<img width="835" height="592" alt="Image" src="https://github.com/user-attachments/assets/755cf200-48c5-4386-80f3-0d8a4d616e95" />



One channel of the digitised recording is displayed (uncompressed) as a sequence of lines within the display window. Dragging the scroll bar at the bottom of the display shifts the display forwards and backwards throughout the recording, one line at a time. 

The starting time of the displayed sequence of lines within the recording is indicated in the **Start At** field. (Note. Entering a value into **Start At** moves the sequence immediately to that time.)

The channel on display (if there is more than one in the recording) can be changed using the channel selection list 

The number of lines (1-16) per page can be set using **Lines/Page** field and the duration of each line using the **LIne Duration** field. (A maximum of 32768 samples can be displayed per page which limits the number of points per line to 32768/No. Lines).

Tick **Show Line Times** to display the time at which each line occurs within the recording at the beginning of each line. Tick **Show Zero Levels** to display the signal zero level as a horizontal dotted line on each line.

**Vertical Magnification**

The vertical magnification of each line can be expanded by moving the mouse to the upper limit of the region, pressing the left mouse button, drawing a rectangle to indicate the region and releasing the mouse button. 

<img width="647" height="86" alt="Image" src="https://github.com/user-attachments/assets/05d8e9b0-cad2-459d-91fa-6df5812333fe" />

The vertical magnification and position of each line within the recording can also be adjusted using the
  <img width="32" height="65" alt="Image" src="https://github.com/user-attachments/assets/a31fce50-a360-4f89-a10f-07cb43150a3a" /> buttons at the right edge of each plot.

### Printing Records

To print the recorded signals displayed on the screen, select **File > Print** To open the dialog box.

<img width="303" height="321" alt="Image" src="https://github.com/user-attachments/assets/a2b0141e-7a4a-471a-be65-dffec8963ff2" />

You can set the size of the plotted record on the printed page, by adjusting the size of the **Page Margins**.

The type face used to print text can be selected from the **Font Name** list and the type size entered into **Size**. The thickness of the lines used to draw the signal traces can be set using **Line Width**.

Vertical and horizontal calibration bars are added to the plot to indicate the units and scaling of the plotted signals. You can define the size of the bars by entering values into the **Calibration Bars** table.

The position of the zero level for each plotted trace is indicated by a horizontal dotted line. Zero levels can be disabled by un-checking **Show Zero Levels**. Plot labelling can be disabled by un-checking **Show Labels**. The use of colours within the plot can be disabled by un-checking **Use Colour**.

When all plot parameters have been set, click the **OK** button to initiate printing.

### Choosing a Printer

To choose a printer and to select the paper format, select **File > Print Setup** to open the dialog box.

<img width="455" height="329" alt="Image" src="https://github.com/user-attachments/assets/b87d0312-6908-4eac-b092-e44d7ff10e53" />

A printer can be selected from the list of currently installed printers. The orientation of the plot on the page can be selected as either portrait or landscape.

### Copying Records

The displayed signal record(s) can be copied to the Windows clipboard in a variety of formats – a data table, an image, a WinEDR data record

### Copying Data Points

Each signal record consists of an array of digitised sample values. A table of data values for the active display record can be copied to the clipboard by selecting **Edit > Copy Data**

The data is placed on the clipboard as a table, containing the scaled values for each sample in the record, in the measurement units defined for each channel. The table is stored in tab text format, allowing the data to be copied into programs such as spreadsheets and graph plotting packages, using an Edit/Paste command. (Note that due to limitations in the capacity of the Windows clipboard data points may be skipped to keep the size of the copied record within clipboard storage limits.)

### Copying the Displayed Image

The signal record(s) on the display can be copied to the clipboard as a bit mapped image by selecting **Edit > Copy Image**
to open the dialog box. 

<img width="305" height="327" alt="Image" src="https://github.com/user-attachments/assets/f944860c-81ba-42ac-a35b-61b40ec00bf8" />

The dimensions of the bit map, which will hold the image, can be set using the width and height image size boxes. The more pixels used in the bit map the better the quality of the image. Calibration bars, zero levels and text font, size and line thickness can be set in the same way as for a printed image.
When the image parameters have been set, click the **OK** button to copy the image to the clipboard.

### Saving Data to File

The data points of the displayed signal record(s) can be saved to a CSV (comma separated variable) format text file by selecting **Edit > Save Data To File** and entering a file name.

## Editing Signal Data

Errors and artefacts in the signal data stored in the file can be corrected using the Edit Signals dialog box.

<img width="765" height="797" alt="Image" src="https://github.com/user-attachments/assets/c49bb25a-f575-4820-a7f1-0509e6d8e1a9" />

### Deleting Artefacts

To delete a period containing an artefact, error or interference in the signal:

1. Move the readout cursor in View Recording window to the starting point of the segment data to be deleted.
2. Select **Edit > Edit Signals** to open the Edit Signal Data dialog box.
3. Select the **Delete Block** option and enter the size of the block to be deleted in seconds.
4. Click **Edit Data** to delete the block. The signal data within the selected block is overwritten with the zero level for each channel.

### Re-aligning Signal Channels.

If the channel data within a multi-channel data file has become misaligned (e.g. by a sample being missed during data collection) the signal data can be re-aligned with the channels.
 
1. Move the readout cursorS in View Recording window to the starting point at which channels are to be realigned.
2. Select **Edit > Edit Signals** to open the Edit Signal Data dialog box.
3. Select the **Shift Channels** option and enter by how many steps each channel is to be shifted. 
4. Click **Edit Data** to re-align the channel data. Channels are re-aligned from the starting point up to the end of the file.

Note. A backup copy of the original (unedited) signal data is made before editing begins. It can be restored if necessary by clicking **Restore Backup**.
 



## Stimulus Protocol Editor

To create a stimulus protocol, select **Setup >  Stimulus/Recording Protocol Editor** to open the stimulus editor window.

 
<img width="1193" height="681" alt="Image" src="https://github.com/user-attachments/assets/6ed589d6-550e-4e9c-bb97-ad16d468e02a" />

Depending upon the digitiser unit in use, up to 4 voltage waveform output channels (AO0-AO3) are available and 8 TTL digital pulse channels (DO0-DO7). A diagram of the output waveforms appears in the **Waveform** display box.
 

## Analog & Digital Outputs

**Analog Outputs (AO):** Select the number of analog output channels to be used in the analog outputs **No. Channels** list.
For each AO channel defined, select the type of stimulus (Voltage or Current) and the stimulus units in the **Stimulus Type** list.

**Digital Outputs (DO):** Select the number of digital output channels to be used in the digital outputs **No. Channels** list.

To create a stimulus protocol, click the **New Protocol** button to create a blank protocol.

## Adding Waveforms

Select the **Stimulus** page to add stimulus waveforms to the analog or digital output channels.

Waveforms are constructed by dragging waveform step and ramp elements from the **Toolbox** and dropping them into the selected voltage channel (AO 0 - AO 4) or digital (DO 0 – DO 7) channel in the **Protocol** list. A plot of the resulting stimulus protocol for each output channel is shown in the protocol display panel. A stimulus waveform on each output channel can consist of up 10 separate elements. The amplitude and duration for each element is defined in its parameters table which can be made to appear by clicking on the element.
 
## Protocol Settings

Select the **Protocol** tab page to set the number of steps and repeat period of the protocol.

<img width="432" height="343" alt="Image" src="https://github.com/user-attachments/assets/8a2628c8-0fd9-4979-b004-598707c1e381" />

**Stimulus repeat period:** the time interval between successive steps within a protocol.

**No. stimulus increments:** For incremented step waveforms, the number of times a stimulus is incremented within the protocol.

**No. repeats per increment:** For incremented step waveforms, the number of times a stimulus is to be repeated without incrementing the step size.

**Repeat Protocol:** Select the **Repeat Protocol** option to continuously repeat the protocol on completion.

**Link to next protocol:** Select the **Link to next protocol** option to load the specified protocol on completion of the current one.

## Stimulus Waveforms

### Voltage pulse

<img width="44" height="38" alt="Image" src="https://github.com/user-attachments/assets/4d51de2d-0880-4979-ae61-0877d139efff" /> A pulse, which does not vary in amplitude and duration between records. This element can be used to provide series of stimuli of fixed size or, in combination with other elements, to provide fixed pre-conditioning pulses.


**Initial Delay:** Delay (at the holding level) before the pulse begins.

**Amplitude:** Pulse amplitude.

**Duration:** Pulse duration.

### Family of voltage pulses


<img width="43" height="39" alt="Image" src="https://github.com/user-attachments/assets/361dcf61-25c0-457c-814b-724315989803" /> A rectangular voltage pulse whose amplitude is automatically incremented between recording sweeps. This element is typically used to explore the voltage-sensitivity of ionic conductances by generating records containing the whole-cell membrane currents evoked in response to a series of voltage steps to different membrane potentials.

**Initial Delay:** Delay (at the holding level) before the pulse begins.

**Amplitude:** Amplitude of the first pulse in the series.

**Amplitude (increment):** Increment to be added to amplitude between records.

**Duration:** Pulse duration.

### Family of voltage pulses (varying duration)


<img width="41" height="39" alt="Image" src="https://github.com/user-attachments/assets/e8c78fd7-4af3-42b0-b0fd-7b0cd8647d91" /> A rectangular voltage  pulse whose duration is automatically incremented between recording sweeps. This element is most commonly used as a variable duration preconditioning pulse in 2 or 3 step protocols for investigating inactivation kinetics of Hodgkin-Huxley type conductances.

**Initial Delay:** Delay (at the holding level) before the pulse begins.

**Amplitude:** Pulse amplitude.

**Duration:** Pulse duration.

**Duration (increment):** Increment to be added to duration between records.


### Series of voltage pulses


<img width="36" height="37" alt="Image" src="https://github.com/user-attachments/assets/f2a3cb5f-0515-43e2-bae8-7108982fce41" /> A train of rectangular voltage pulses of fixed size. This element can be used to produce a series of stimuli to observe the effect of repeated application of a stimulus at a high rate. It can also be used to produce a train of pre-conditioning stimuli for a subsequent test waveform.

**Initial Delay:** Delay (at the holding level) before the pulse begins.

**Amplitude:** Pulse amplitude. 

**Duration:** Pulse duration.

**Repeat period:** Interval between pulse in train.

**No. repeats:** Number of pulses in train.

### Voltage Ramp


<img width="40" height="41" alt="Image" src="https://github.com/user-attachments/assets/e7e56eb9-32a1-487d-a821-31d7c6b95b80" /> A linear voltage ramp between two voltage levels. Voltage ramps provide a means of rapidly generating the steady state current-voltage relationship for an ionic conductance. (Note that, the ramp generated by the computer is not truly linear, but consists of a staircase of fine steps. These steps can be smoothed out, by low-pass filtering the voltage stimulus signal before it is fed into the patch clamp.)

**Initial Delay:** Delay (at the holding level) before the pulse begins.

**Amplitude:** Amplitude at start of ramp. 

**End Amplitude:** Amplitude at end of ramp.

**Duration:** Ramp duration.

### Digitised analog waveform


<img width="39" height="37" alt="Image" src="https://github.com/user-attachments/assets/2a5e9d94-43de-4acb-85e7-b8a9371d096c" /> A digitised analog waveform loaded from an external data file.

**Initial Delay:** Delay (at the holding level) before the pulse begins.

**File Name:** Name of text file containing digitised waveform.

**D/A update interval:* Time interval between digitised waveform points.

**No. Points:** No. of digitised waveform data points to be used in the stimulus.

**Starting point (increment)** Increment to be added between records to the first data point of the digitised waveform to be used in the stimulus.

Digitised waveforms are loaded into the stimulus protocol from text files containing the digitised data points. The waveform data can be formatted either as a single column of amplitude data or a pair of columns of time (in seconds) and amplitude (in the stimulus units of the output channel to contain the waveform) data points separated by tab characters, i.e.

T0 tab V0 cr lf

T1 tab V1 cr lf

 …etc

To load a digitised waveform from a text file, click the  button next to the File Name table entry and select the file containing the digitised waveform. 
After loading the data, the **No. Points** entry in the parameter tables indicates the number of points loaded from the file. For two column data files which contain time data the D/A update interval is set to the time difference between the first and second rows of data. For single column data files, D/A update interval must be entered by the user.

### Empty analog element

<img width="38" height="37" alt="Image" src="https://github.com/user-attachments/assets/facda631-168b-4b70-8cbf-7511d2831364" /> Empty analog waveform element. Dragging this element on to an analog output list, erases the element it is placed on.


### Digital pulse


<img width="42" height="27" alt="Image" src="https://github.com/user-attachments/assets/1a244de1-f2df-4c97-bc9e-06a2eff34f4f" /> A fixed duration digital pulse. This element can be used to switch open or close valves controlling the flow of solutions over a cell. Multiple digital outputs can be used to simultaneously open one valve while another is closed.

**Initial Delay:** Delay (at the holding level) before the pulse begins.

**State (0=0V,1=5V):** Digital output state during pulse: 0=0V, 1=5V.

**Duration:** Pulse duration.

### Family of digital pulses (varying duration)


<img width="41" height="30" alt="Image" src="https://github.com/user-attachments/assets/748b418b-2e60-4f7c-b8db-1fa45d1ec6fd" /> A digital pulse whose duration is automatically incremented between recording sweeps


**Initial Delay:** Delay (at the holding level) before the pulse begins.

**State (0=0V,1=5V):** Digital output state during pulse: 0=0V, 1=5V.

**Duration:** Pulse duration.

**Duration (increment):** Increment in duration between records.

### Series of digital pulses


<img width="40" height="31" alt="Image" src="https://github.com/user-attachments/assets/6524116b-f7a6-4f42-a329-bcb154b8fb66" /> A train of digital pulses of fixed intervals and of fixed duration. This element can be used to apply a rapid train of stimuli to a cell.


**Initial Delay:** Delay (at the holding level) before the pulse begins.

**State (0=0V,1=5V):** Digital output state during pulse: 0=0V, 1=5V.

**Duration:** Pulse duration.

**Repeat period:** Interval between pulse in train.

**No. repeats:** Number of pulses in train.

### Empty digital element

<img width="33" height="28" alt="Image" src="https://github.com/user-attachments/assets/d1c6690f-3790-4715-894f-146a2eeb6612" /> Empty digital waveform element. Dragging this element on to a digital output list, erases the element it is placed on.


## D/A Update Interval

The D/A Update Interval box displays the D/A converter update interval to be used to produce the analog stimulus waveforms within the protocol.

<img width="300" height="67" alt="Image" src="https://github.com/user-attachments/assets/28d3a375-5d05-45ef-9cdb-3207bf7815d6" />

The interval is normally set to Recording Duration/No. Samples, (see Recording Settings) but may be greater than this if the laboratory interface cannot support this D/A update rate, or less if short duration pulses exist within the protocol. If digitised analog waveform elements exist within the protocol, the update interval is set to to the D/A update interval for these waveforms.

To keep the D/A update interval fixed at a specified value, enter the update interval into the **D/A Update Interval** box, and tick the **Fix Interval** option. (Note. If the laboratory interface cannot support this D/A update rate it will be adjusted to the minimum possible update interval for the interface.)

## Saving/Loading Protocols

When you have created a stimulus protocol, you can save it to a protocol file by clicking the **Save Protocol As** button to open the **Save Stimulus Protocol** dialog box and assigning the protocol a file name. Stimulus protocols are stored as files with .XML file extensions, in the directory, C:\Users\Public\Documents\WinEDR\stim

Protocol files can be re-loaded for editing, by clicking the **Open Protocol** button, and selecting a protocol file from the list presented in the **Load Stimulus Protocol** dialog box.

The folder used to store protocols can be changed by clicking the **Set Protocol Folder** button to open the protocol folder selection dialog box, clicking on a a folder, then clicking the **Open** button.

## Default Output Settings

The default output settings panel sets the default analog and digital output holding levels when a stimulus protocol is NOT in progress.

Select **Setup > Default Output Settings** to open the Default Output Settings control panel

<img width="317" height="233" alt="Image" src="https://github.com/user-attachments/assets/f513eb8a-3c0e-4ec3-9c60-cb26c7e8fca1" />

**Analog Output Holding Levels:**  Sets the default holding level for the analog outputs. (Note. When an amplifier is defined, the default holding level for the command output of that amplifier can also be set by changing the holding level in the Pipette Seal Test window.)

**Digital Outputs:**  Selecting the appropriate On/Off switch, sets the default voltage levels (ON=5V, OFF=0V) to be output on the digital output lines.
Click the **Apply** button to apply the settings to the outputs.












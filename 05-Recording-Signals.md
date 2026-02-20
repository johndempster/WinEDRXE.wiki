## Pipette Seal Test

You can monitor the signals appearing on each channel using the signal monitor/pipette seal test module which provides a real-time oscilloscope display and digital readout of the signal levels on the cell membrane current and voltage channels. A test pulse can also be generated for monitoring pipette resistance in patch clamp experiments.

To open the monitor/seal test module, select **Record > Pipette Seal Test / Signal Monitor**

An oscilloscope trace showing the current signal on each input channel is displayed.

<img width="716" height="697" alt="Image" src="https://github.com/user-attachments/assets/3969fd13-b70d-44e8-81ac-5d663b19c34b" />


**Input Channel Display** 

The number of analogue input channels displayed can be set using the No. Channels box. 

<img width="206" height="60" alt="Image" src="https://github.com/user-attachments/assets/7ec11d96-4dc6-4b68-9125-30bb9802fbcd" />

This is set by default to the number of channels available from each amplifier defined in WinEDR's Input Channels & Amplifiers table.

its current and voltage channels are enabled in the display or all of the available channels can be displayed by ticking the Display All Channels option.

<img width="155" height="31" alt="Image" src="https://github.com/user-attachments/assets/c0b9776b-c81d-4143-8440-e2a10d8ac6be" />

The vertical display magnification is automatically adjusted to maintain a visible image of the test pulse within the display area. Automatic scaling can be disabled by un-checking the Auto scale check box. Auto scale can be toggled on/off using the F6 key.

<img width="98" height="30" alt="Image" src="https://github.com/user-attachments/assets/417e8e93-0a30-4792-abdc-cb1ffa2a14d0" />

 allowing the vertical magnification for each channel to be expanded to a selected region by moving the mouse to the upper limit of the region, pressing the left mouse button, drawing a rectangle to indicate the region and releasing the mouse button. The vertical magnification can also be adjusted using the  + -  buttons at the right edge of each plot.
 
**Amplifiers** 

The Amplifier selection box indicates which amplifier is currently selected for seal test and the current and voltage input channels being monitored. If two or more amplifiers are in use the seal test can be switched between amplifiers by selecting Amplifier #1, #2 etc. (See Amplifiers)

<img width="251" height="237" alt="Image" src="https://github.com/user-attachments/assets/2eb691c7-6f78-413e-a930-7095e53f2877" />

The amplifier voltage- /current-clamp mode is indicated by the **Clamp Mode** options. (When mode telegraphs are operational for the amplifier these indicate the actual state of the amplifier. When telegraph information is not available the **Vclamp** and **Iclamp** buttons must be set by the user to the amplifier clamp mode.)

The amplifier gain (current channel gain in voltage-clamp mode, voltage channel gain in current-clamp mode) is indicated in the **Amplifier Gain** box. When gain telegraphs are operational these indicate the actual state of the amplifier. When telegraph information is not available the current gain setting is entered here by the user.

**Test Pulses**

You can control the holding voltage applied to the cell and the amplitude and duration of a test voltage pulse by selecting one of three available test pulses (Pulse #1, #2, #3). The size of each pulse type is set by entering an appropriate value for holding voltage and pulse amplitude into the **Holding voltage** or **Amplitude** box for each pulse. The width of the pulse is defined by the **Pulse width** box. You can switch between pulses by pressing the function key associated with each pulse (Pulse #1 = F3, Pulse #1 = F4, Pulse #1 = F5).

<img width="201" height="375" alt="Image" src="https://github.com/user-attachments/assets/4d3d5ffb-e151-400b-a0a9-bbdeb842ab0d" />

The analog output channel(s) to which the test pulse is applied is indicated in the **Send Pulse To** list of check boxes. Selecting an amplifier in the Amplifier selection box, automatically selects the output channel connected to the amplifier stimulus command input. The test pulse output can be routed to a different output channel (or to additional channels) by ticking the required channels.

**Current and voltage readouts**

A readout of the cell membrane holding current and voltage, and test pulse amplitude, appears at the bottom of the monitor window. 

<img width="405" height="247" alt="Image" src="https://github.com/user-attachments/assets/e14d9540-a338-4f25-95b6-9fa79040a423" />


During initial formation of a giga-seal, the Pipette option displays pipette resistance, computed from 

Rpipette = Vpulse / Ipulse

where Vpulse and Ipulse are the steady-state voltage and current pulse amplitudes. 

The **Cell (G)** page displays the cell membrane conductance, Gm, capacity, Cm, and access conductance, Ga, and the **Cell (R)** page displays the cell membrane resistance, Rm, (1/Gm) capacity, Cm, and access resistance, Ra, (1/Ga). Gm, Cm, and Ga are computed from 

Ga = Iinit / Vpulse

Gm = Ipulse / ( Vpulse - Ipulse / Ga )

Cm = Tau x ( Ga + Gm )

where **Iinit** is the initial current at the start of the capacity transient and **Tau** is the exponential time constant of decay of the capacitance current (See Gillis, 1995, for details). The **Ga estimate from** options determines how Iinit is estimated - **Peak:** Iinit is estimated from the peak current of the capacity transient. **Exp. Amp.:** Iinit is estimated from amplitude of the fitted exponential at the start of the voltage step.
Note. If Ga, Gm and Cm are to be estimated correctly, the patch clamp’s pipette series resistance compensation and capacity current cancellation features must be turned off.

The **Sweeps Averaged** setting determines the number of test pulse sweeps averaged to calculate the displayed pipette and cell parameters (Rpipette, Rm, Gm, Cm, Ra, Ga) . Values can range from 1 (no averaging) to 10 (averaging of the 10 most recent test pulses). Click the **Reset Avg.** button to manually reset the averaging counter.

Clicking the **Save to Log** button saves the current Pipette or Cell readings to the log file.

**Zap**

Click the **Zap button** to apply a single voltage pulse of amplitude and duration defined in the **Amplitude** and **Pulse Width** boxes. A large zap pulse can be used to perforate the cell membrane in a cell-attached patch to form a whole-cell path.

<img width="102" height="138" alt="Image" src="https://github.com/user-attachments/assets/af716b70-8106-4dff-a3a1-321429be1e61" />

## Recording Signals

To make a recording of signals from your experiment, select **Record > Record to disk** to open the recording window. The display area of the screen acts like a digital oscilloscope, displaying live traces of the incoming analogue signals. 

<img width="888" height="917" alt="Image" src="https://github.com/user-attachments/assets/8d209720-fe52-4f3f-91b1-5fa6d4bbf729" />

The Signal Level box provides a readout of the signal level on each input channel. The duration of the live display window can be adjusted using the Display slider bar at the bottom right of the screen or by entering a duration in the **Display Duration** box.

The vertical magnification for each channel can be expanded to a selected region by moving the mouse to the upper limit of the region, pressing the left mouse button, drawing a rectangle to indicate the region and releasing the mouse button. The vertical magnification can also be adjusted using the  **[+] [-]**  buttons at the right edge of each plot.

Individual channels can be added/removed from the display by ticking/unticking the check box at the left edge of each channel. The vertical area of the display devoted to each channel can be adjusted by dragging the top/left edge of each channel Y axis up or down.

**Low & High Pass Display Filters**

Low- and high-pass filtering can be applied to the displayed trace by ticking the Low Pass or High Pass Display Filter options. The half-power cut-off frequency of each filter can be set by entering a value into its cut-off box. Note. Display filtering only affects the display of the signal traces. Recorded signal data points and measurements remain unchanged.

<img width="388" height="79" alt="Image" src="https://github.com/user-attachments/assets/a347f838-d913-4c7b-a0ce-901c641f3abb" />

## Making a Recording

To make a recording of the incoming signal:

1. Create a new file to hold the recorded data by selecting **File > New Data File** to open the New Data File dialog box. Select the disk and folder into which the file is to be placed and enter the name of the file in the **File name** box. (WinEDR data file names have the extension ".edr")

2. Enter the number of analog channels to be acquired in the **No. Channels** box.

3. Enter the time interval between samples in the **Sampling Interval** box.

4. Select **Continuous** for continuous recording until the **Stop** button is pressed OR select the **Duration** option and enter the required duration of the recording into the **Duration** box and the number of independent sweeps in the **No. Sweeps box**. Select the **New File Per Sweep** option to save each sweep into a separate data file.

5. [Optional] Enter the cell holding potential or current to be used during the recording in the AO 0 Holding Level box.

6. [Optional] Select a stimulus protocol from the Stimulator list.

7. Enter a line of text identifying the purpose of the recording in the **Ident** box. 

8. Set the trigger mode to **Free Run** if the recording is to start immediately or **External Trigger** if it is to be triggered by an external signal (see **Trigger Mode** below for details).

9. Start recording, by clicking the **Record** button.

10. If you want to stop recording in Continuous mode or before the preset duration has been acquired, click the **Stop** button.

## Trigger Modes

There are two trigger modes Free Run and External Trigger.

<img width="184" height="122" alt="Image" src="https://github.com/user-attachments/assets/ad72cbf5-3388-4a18-9404-ea90e1f959d4" />

When the trigger mode is set to **Free Run**, recording starts immediately after the **Record** button is pressed and continues until the required recording duration has been acquired. Choose the free run mode for signals, such as single-channel currents, spontaneous synaptic currents or any signal where synchronisation with an external event is is not possible or required. 

When the trigger mode is set to **External Trigger**, recording only starts after a trigger pulse is received on the External Trigger input of the laboratory interface. External Trigger mode is used when it is necessary to synchronise recording with an external event such as the pulse from a stimulator (ideally so that the sweeps starts shortly before the cell is stimulated). 

If the **5V Trigger Level** option is selected, recording will be triggered by a 0V-to-5V transition on the Ext. Trigger input. If the **0V Trigger Level** option is selected, recording will be triggered by a 5V-to-0V transition. (NOTE. Some laboratory interfaces support only one or other of the two trigger polarities.) 

The **No. Sweeps** box determines the number of externally triggered sweeps to be collected during a recording session.

A wide variety of stimulus voltage or current waveforms can be generated on analog output channels 0 & 1 and 5V TTL digital waveforms on up to 8 TTL digital output channels. 

## Stimulator 

To generate a stimulus waveform, select a stimulus protocol from the Stimulator list and click the **Start** button. Clicking the **Stop** button terminates the stimulus and returns the analog outputs to the holding levels. To start the stimulus protocol automatically when the **Record** button is pressed, select the **Start on Record** option.

<img width="186" height="187" alt="Image" src="https://github.com/user-attachments/assets/cd0d0be5-b7e9-45c5-97d8-ffc9c100c581" />

The holding voltages applied to analog outputs can be changed by entering a new voltage then pressing the Enter key. (Note. Stimulus voltages waveforms generated during a voltage protocol are added to the existing holding voltages.)

Stimulus protocols can consist of a series of one or more pulses, incremented in amplitude or duration to create a family of pulses. Complex stimulus waveforms can be produced, including series of rectangular steps, ramps, and digitised analogue signals. Individual protocols can also be linked together to automatically apply a series of different protocols during an experiment. Protocols are created using the Stimulus Protocol Editor and stored as protocol files (*.xml files). 

## Ident Line / Comments

A line of of text identifying the purpose of the recording can be entered into the **Ident** box at the top of the recording window. This line is stored in the data file. When the Return key is pressed the contents of the line is written to the log file.

<img width="449" height="46" alt="Image" src="https://github.com/user-attachments/assets/c052dff8-a178-4833-beea-c3aece9ce1d2" />



Short tags (up to 8 characters) can be associated with each record by entering text into the **Marker** box and clicking the **Add** button.

<img width="96" height="76" alt="Image" src="https://github.com/user-attachments/assets/9be90b5f-48ec-48d9-a747-651583a85119" />

### Log File

A log file of the operations initiated by the user is updated during the course of recording or analysing an experiment. Select **File Inspect Log File to display the experimental log:

<img width="545" height="466" alt="Image" src="https://github.com/user-attachments/assets/1447f93c-1ca6-46cb-8f95-20fec3e9b75b" />

The names of data files created or loaded, comments entered, stimulus programs used, and other events are stored along with the time that the event occurred. The log file can be used like an experimenter's notebook to keep a written record of the experiment. A new log file is opened on a daily basis with a name in the form dd-mm-yy.log and stored in the folder **c:\Users\Public\Public Documents\WinEDR**.

 
Additional notes can be added to the log file by entering text into the **Add Note** box and clicking the **Add** button.

## Amplifier Gain

The amplifier gain (current channel gain in voltage-clamp mode, voltage channel gain in current-clamp mode) is indicated in the Amplifier Gain/Mode box. When gain telegraphs are operational these indicate the actual state of the amplifier. When telegraph information is not available the current gain setting is entered here by the user.(See Amplifiers)

<img width="187" height="137" alt="Image" src="https://github.com/user-attachments/assets/f7a294d3-fe55-492d-83d5-b54bf317780f" />


## Special Modes

WinEDR has a number of special features for processing of FURA-2 fluorescence, cell capacity and real-time event frequency. In these modes of operation certain input channels are computed on-line from the others. To define the input channels and computed results channels click the Config button to open Computed Channels configuration dialog box.

### Cell Fluorescence

In cell fluorescence mode, activated by ticking the Fluorescence option, intracellular ion concentration can be computed from the ratio of two input channels. Four channels are required, two fluorescent input channels, the computed ratio of these two channels, and computed ion concentration.

<img width="386" height="392" alt="Image" src="https://github.com/user-attachments/assets/a9f12fff-05d3-4629-b00f-80b81a09ee33" />

To configure a ratio and (optional) ion concentration calculation:

1. Select the input channels to be ratio-ed from the numerator and denominator channel lists in the **Input channels** box.

2. Select the channel to contain the computed ratio  from the list in the **Ratio Channel** box and define the upper limit of the computed ratio range in the **Display Range** field. Tick the box beside the channel list to enable the computation.

3. If the the ionic concentration is to be computed, select the channel to contain the concentration from the list in the **Ion Conc. Channel** box and define the upper limit of the range in the **Display Range** field. Tick the box beside the channel to enable the concentration computation. Enter the name of the ion being monitored, the concentration units (uM,mM,M) and the **R.Max**, **R.Min** and **K.Eff** ratio fluophore calibration values into the the **Ion Conc. Equation** fields.

### Cell Capacity

In cell capacity mode, activated by ticking the **Capacity** option, real and imaginary admittance signals from a patch clamp with a phase detector can be decoded to produce a continuous measure of cell capacity, membrane and access conductance.

<img width="384" height="388" alt="Image" src="https://github.com/user-attachments/assets/27ab23bd-e028-48d3-8124-41653a46221d" />


A total of 8 channels are required, four input channels, real admittance (Greal), imaginary admittance (Gimag), membrane current (Im), membrane potential (Vm), 3 computed results channels, membrane conductance (Gm) access conductance (Ga) and membrane capacity (Cm).

### Event Frequency

Selecting the **Event Frequency** special option opens a display window showing the frequency of occurrence of signals from a selected input channel. Signals are detected using a threshold-based event detector which is configured on the Event Frequency page of the Computed Channels dialog box. 

<img width="379" height="385" alt="Image" src="https://github.com/user-attachments/assets/7558109b-05bb-46eb-a30a-8bf752a4b994" />

To configure event detection:

1. Select the input channel on which the signals are to be detected from the **Detect events on** channel list.
2. Set the threshold which the signal must exceed to be detected in the **Detection threshold** box 
3. Set the averaging interval for the threshold baseline level in the **Running mean** baseline box.
4. Set the time after detection of an event within which detection is disabled in the **Dead time** interval box to exceed the duration of a signals to be detected.

The period over which events are counted to produce the event frequency is set by the **Count Interval** box in the **Event Frequency** display window.

<img width="970" height="654" alt="Image" src="https://github.com/user-attachments/assets/0199cc87-6b77-4b35-a527-e9049e53748a" />

### Resistance

Selecting the **Resistance** special option opens a display window showing cell resistance or conductance obtained from a voltage test pulse applied to the cell. 

<img width="380" height="388" alt="Image" src="https://github.com/user-attachments/assets/b22e9fe6-9755-4e64-9ae0-7db6f1516621" />


The test pulse properties and the selected current and voltage channels are configured on the Resistance page of the Computed Channels dialog box. 


To configure the resistance plot:
1. Select the input channel on which the current signals are to be detected from the **Current** channel list.
2. Select the input channel on which the voltage signals are to be detected from the **Voltage** channel list.
3. Set the amplitude of the test pulse in the **Amplitude** box.
4. Set the duration of the test pulse in the **Duration** box.
5. Set the interval between pulses in the **Interval** box.
6. Select the type of plot to be produced from the **Plot** list. Plots of cell resistance, conductance, steady state pulse current and voltage can be produced.

<img width="1020" height="714" alt="Image" src="https://github.com/user-attachments/assets/900f2605-c28f-4335-ba21-b1f10b53cd2d" />











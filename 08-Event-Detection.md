WinEDR’s event detection module can be used to locate individual transient signals (e.g. miniature synaptic signals, actions potentials) occurring within a continuous recording, measure each waveform and determine the frequency of occurrence and inter-event time intervals. Detected signals can also be exported in a WCP format data file for more detailed analysis using WinEDR (a program in the Strathclyde Electrophysiology Software series designed for the analysis of transient signals).

To scan a recording for signals, select **Analysis > Detect Events** to open the Event Detection module. 

<img width="732" height="664" alt="Image" src="https://github.com/user-attachments/assets/a4a7b8da-6075-416c-8e90-61e3eb3ab335" />


The module is split into 5 pages

**Detect Events:** Setting up and running an event detection scan of the continuous recording. 

**Review/Edit Events:** Visual inspection of detected events and the manual insertion or deletion of events.

**X/Y Plot:** Plots graphs of event detection times, inter-event intervals and frequency.

**Histogram:** Plots histograms of event detection times, inter-event intervals and frequency distributions.

**Average:** Computes averages of detected event waveforms.

## Detecting Events

To detect events within a continuous record, select the **Detect Events** page. The recording to be scanned is displayed in the upper panel and the detection criterion derived from it is displayed in the lower. Three different types of event detection method are supported: 

To scan a segment of the continuous digitised recording for event:

1. Select the **Whole File** option to scan the complete file, or select **Range** and enter a time interval defining the section of the recording to be scanned. If there is more one channel within the recording, select the channel to be scanned for signals, from the **Channel** list.

2. Select the event detection method:

### Threshold

The amplitude threshold method uses a baseline-tracking amplitude threshold algorithm, the detection criteria being that the signal exceeds the threshold level for more than a predetermined period of time. The signal baseline level is computed from a running average used to automatically adjust the threshold for slow changes in baseline level.

<img width="209" height="200" alt="Image" src="https://github.com/user-attachments/assets/50ee9498-2eae-419a-8dd9-a4abab9ff1a2" />

Set the level which the signal detection criterion has to cross for an event to be detected in the **Amplitude** field  (or adjust the threshold cursor in the Det. Criterion display). (Note. The **Set to S.D. x** button can be used to set the amplitude threshold to a fixed multiple (positive or negative) of the standard deviation computed from the displayed signal. Select a section of recording containing no events when using this feature.).

Set the period of time which the signal has to remain above the amplitude threshold before detection is accepted in the **Time** field. Set the period of time over which the baseline tracking average is computed in the Baseline Tracking **Avg. Interval** field. (The smaller the time period, the faster the tracking rate of the baseline.). Baseline tracking can be disabled by un-selecting the **Enable Tracking** option 

### Rate of Rise

The rate of rise method uses a signal detection criterion based upon the signal rate of change computed using a 5-point Savitsky-Golay differentiation algorithm. 

<img width="209" height="204" alt="Image" src="https://github.com/user-attachments/assets/3e0f1492-a269-489b-9814-bff9743d71bd" />

Set the level which the signal detection criterion has to cross for an event to be detected in the **Amplitude** field (or adjust the threshold cursor in the Det. Criterion display).

### Template

The template matching method is an implementation of the optimal template matching algorithm developed by Clements & Bekkers (1997) An exponentially decaying waveform template defined by the equation

Y(t) = A x (1- exp(-t/Tau.rise)) x exp(-t/Tau.decay) + C

is slid point-by point along the digitised signal, its amplitude, A, and offset, C, being adjusted at each step using least squares methods to obtain the best fit. The ratio between best fit template amplitude and residual sum of squares is used as a detection criterion. See Clements & Bekkers (1997) for details of the method. The rate of rise and threshold methods are applicable to any shape of signal while the template matching method is specifically designed for decaying exponential signals such as postsynaptic currents or potentials.

<img width="213" height="286" alt="Image" src="https://github.com/user-attachments/assets/5a0b71ac-86ae-4fba-b4b5-1a5553d0dd72" />

Set the level which the signal detection criterion has to cross for an event to be detected in the **Amplitude** field (or adjust the threshold cursor in the Det. Criterion display). Enter the rising and decaying time constants which define the shape and duration of the template waveform into the **Tau(rise)** and **Tau(decay)** field. (Suitable values can be obtained by detecting a typical signals using one of the other detection methods, exporting the record to WinEDR and fitting an MEPC curve to it.). 

3. **Event Alignment:** Select the averaging alignment point for detected event. Events can be aligned by their maximum rate of rise, by the mid-point of their rising edge, or at point at which the event crossed the detection threshold.

4. **Dead Time:** To avoid repeated detection of the same signal, set the time period before another signal can be detected in the **Dead Time** field. (Usually set equal to the expected duration of the longest signals being detected.) Note. The **Dead Time** value also defines the size of the window around the detection point which is searched to locate the mid-point of the rising edge for setting the event alignment point.

5. Click **Detect Events** to begin the event detection process. 

## Reviewing/Editing Events

After a list of detected events has been created, each event can be inspected on the  Review/Edit Events page. 

<img width="833" height="894" alt="Image" src="https://github.com/user-attachments/assets/5801b5c7-b762-4565-a948-32b60904f247" />


The detected event is displayed in the upper panel with the detection point displayed as a vertical red line in the lower panel. The displayed signal channel can be selected in the **Channel** list and each detected event can be selected for display using the event selection scroll bar or by entering the desired event number into the box. 

<img width="235" height="117" alt="Image" src="https://github.com/user-attachments/assets/70433936-310c-4b73-b5b4-db929d9fe563" />

Regions before and after the event can be inspected by shifting the display window using the scroll bar at the bottom of the display. The period of time displayed around the detected event can be set by entering a value into the display Width box. The position of the detected event within the display window can be adjusted by setting the Pre-detection percentage. 

<img width="298" height="33" alt="Image" src="https://github.com/user-attachments/assets/aedc1221-b50b-452b-a66f-e7b3d463366d" />

Note. When measurements are being made, the display width should be adjusted to display one event only.

### Event Analysis

The **Event Analysis** box displays a set of waveform measurements, computed by analysing the signal waveform within the display window. The following options configure the waveform analysis:

**Analysis Region:** The pair of vertical cursors (a0 and a1) define the region within the event display window containing the waveform to be analysed. This region should be adjusted to exclude stimulus artefacts from the waveform analysis.

**Event Polarity:** Set the **Polarity** option to determine whether the signals are to be treated as positive- or negative-going waveforms.

**Baseline Level:** Select the **At Start** option to use the average of a series of sample points at the start of the event detection window as the baseline level for relative amplitude measurements or the **At Event** option to use a block of points immediately preceding the event. The number of samples to be averaged is defined by **Pnts Avgd.**. To shift the points used to compute the zero level away from the start or event, enter a non-zero number of points in **Gap**. 

Select the **Subt. Baseline Trend** option to subtract any upward or downward trends caused by drifting of the baseline on which the detected signals are superimposed. (A cubic spline interpolation between signal baseline estimates obtained from the average of 10 samples immediately preceding each event is subtracted from the each event waveform.

**T(X) Decay Time:** Select **% Peak** to measure the time to decay by a percentage of the waveform peak amplitude or **Level** to measure the time to decay to a specific absolute signal  level. Enter the required decay time %/level in **Decay By/To**. Select the Peak **option** to measure the decay from the peak of the signal, the **50% rise** option to measure from the mid-point of the signal rising phase, or the **a0 cursor** option to measure from the position of the a0 cursor.

Measurements include:

• Detected At: The time at which the event was detected.

• Peak (rel): The peak amplitude (positive or negative depending upon the setting of the Polarity option) of the event relative to the pre-signal baseline (within the region defined by the (a0-a1) analysis cursors).

• Peak (abs): The peak amplitude (positive or negative depending upon the setting of the Polarity option) of the event (relative to the channel zero level defined by the (green or red) horizontal cursor).

• Area: The integral of the event waveform within the region defined by the (a0-a1) analysis cursors.

• Baseline: The absolute level ((relative to the channel zero level) of the pre-event signal. 

• T(rise): The 10%-90% rise time of the event.

• T(X): The time to decay by a user set percentage (0-100%) of the peak value or to a specified absolute signal level.

• Tau(decay): The time constant of exponential decay.

• Duration: The total duration of the signal from 10% of the rising phase till it decays by 90%.

### Editing Events

The currently displayed event can be removed from the event list by clicking the Delete Event button (or pressing the F2 key). An event can be added to by placing the vertical display cursor over the position of an event and clicking the Insert Event button (or pressing the F1 key).

<img width="214" height="71" alt="Image" src="https://github.com/user-attachments/assets/bded600c-31c6-423a-a49e-ca9c7bfd624f" />

Events can be automatically deleted from the detected event list using a set of filter criteria based upon the event analysis measurements. 

To delete events matching a defined set of criteria :

1. Select the waveform measurement to be used as the Event Rejection Criterion from the list of measurement variables. Enter the limits of the range of values which will result in the rejection of the event in the **Upper** and **Lower** limits boxes. (The example shows a criterion where events with a peak amplitude >= 0.0 pA and <= 0.5pA will be rejected.) Click the **Add to Filter** button to add the criterion to rejection list.

<img width="266" height="90" alt="Image" src="https://github.com/user-attachments/assets/c5230048-5992-46b2-846e-fbb3cc3b9046" />

2. If additional criteria are required, repeat step 1., selecting another variable and limits. Choose the way that the criteria are to be combined, selecting AND if a match to all criteria in the list is required for rejection or OR if a match to any criterion will suffice.

<img width="592" height="106" alt="Image" src="https://github.com/user-attachments/assets/836c154f-98b2-466b-977b-0bbf37705eb7" />
 

3. Click the **Apply** button to remove events matching the defined criteria.


**Saving/Loading detected event lists**

Note. Events are permanently deleted from the event list by the filter. It is prudent to save the original detected event list before applying the filter, so it can be restored if necessary. The list of event detection times can be saved as an ASCII text file by clicking the **Save List** button and entering the name and location of a file into the Save Event List dialog box. A list of event times can be re-loaded (replacing the existing list) by clicking the **Load List** button and entering the name of a file in the Load Event List dialog box.

<img width="209" height="54" alt="Image" src="https://github.com/user-attachments/assets/69bb2def-4ad0-4bc4-b3e2-88ac70786506" />
 



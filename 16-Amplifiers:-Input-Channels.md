In addition to patch or voltage-clamps, WinEDR can also be used with a wide range of single- or multi-channel intra- and extra-cellular amplifiers for EEG, EMG, LFP and similar electrophysiological recording. 

To configure WinEDR for such applications, select **Setup > Input Channels & Amplifiers**, set Amplifiers#1 - #4 to **None**, and enter the signal calibration information for each input channel connected to the amplifier into the Input Channels table.

<img width="533" height="713" alt="Image" src="https://github.com/user-attachments/assets/c9697ef2-c077-4f05-ad6f-8f6949ba2868" />

There are 6 entries in the table for each channel.

**Name:** A 1-4 letter name used to identify the source of the channel (e.g. Vm, Im).

**V/Units:** The scaling factor relating the voltage level at the inputs of the A/D converter (in V) to the actual signal levels in each channel (in the units defined in the Units column). For example, if the membrane voltage output of your amplifier supplies a signal which is 10X the measured membrane potential of the cell, and the units have been defined as mV, then the appropriate V/Units setting is 0.01 (since the amplifier voltage output is 0.01 Volts per mV).

**Units:** The measurement units of the signal (e.g. mV, pA etc.). 

**ADC Ch.:** The physical analog/digital converter input channel from which the signal for this channel is being acquired. Normally these are identical but can be altered by the user if some specific reason exists for using physical analog inputs which differ from the WinEDR channel numbering. (Note. When WinEDR is configured to use certain patch-clamp amplifiers (e.g. Axoclamp 200B) remapping of some ADC channels to signal channel takes place automatically when voltage-current clamp mode switching takes place.)    

**Invert:** The sign of the data samples for a channel can be inverted during acquisition by entering Y into the Invert column.

**Amplifier:** Indicates whether a known patch clamp amplifier type  has been associated with this channel.

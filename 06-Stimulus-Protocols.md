## Stimulus Protocol Editor

To create a stimulus protocol, select **Setup >  Stimulus/Recording Protocol Editor** to open the stimulus editor window.
 

Up to 4 voltage waveform output channels (AO0-AO3) are available and 8 TTL digital pulse channels (DO0-DO7). A diagram of the output waveforms appears in the Waveform display box.
 
To create a stimulus protocol, click the **New Protocol** button to create a blank protocol.

## Analog & Digital Outputs

**Analog Outputs (AO):** Select the number of analog output channels to be used in the analog outputs **No. Channels** list.
For each AO channel defined, select the type of stimulus (Voltage or Current) and the stimulus units in the **Stimulus Type** list.

**Digital Outputs (DO):** Select the number of digital output channels to be used in the digital outputs **No. Channels** list.

(Note, during execution of a stimulus protocol, the analog and digital holding levels override the default holding levels set in the Seal Test or Default Settings windows).

## Protocol Settings

Select the **Protocol** tab page to set the number of steps and repeat period of the protocol.

**Stimulus repeat period:** the time interval between successive steps within a protocol.

**No. stimulus increments:** For incremented step waveforms, the number of times a stimulus is incremented within the protocol.

**No. repeats per increment:** For incremented step waveforms, the number of times a stimulus is to be repeated without incrementing the step size.

**Repeat Protocol:** Select the **Repeat Protocol** option to continuously repeat the protocol on completion.

**Link to next protocol:** Select the **Link to next protocol** option to load the specified protocol on completion of the current one.

## Adding Waveforms

Select the **Stimulus** page to add stimulus waveforms to the analog or digital output channels.



Waveforms are constructed by dragging waveform step and ramp elements from the **Toolbox** and dropping them into the selected voltage channel (AO 0 - AO 4) or digital (DO 0 – DO 7) output list. A plot of the resulting stimulus protocol for each output channel is shown in the protocol display panel.
A stimulus waveform on each output channel can consist of up 10 separate elements. The amplitude and duration for each element is defined in its parameters table which can be made to appear by clicking on the element.
 








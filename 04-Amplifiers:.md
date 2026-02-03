## Multiclamp 700

https://www.moleculardevices.com/sites/default/files/en/assets/data-sheets/dd/cns/multiclamp-700b-microelectrode-amplifier.pdf

Molecular Devices Multiclamp 700A or 700B patch clamps are controlled via the Multiclamp Commander control panel software supplied with the amplifiers which can be used to set current and voltage channel gain and voltage/current-clamp mode. Each Multiclamp 700 supports two separate amplifiers (Channel 1 and Channel 2) which requires two WinEDR amplifier channels to be defined. 

**Signal Connections**

Make the following signal connections between your Multiclamp 700 and your digitiser.

<img width="716" height="162" alt="Image" src="https://github.com/user-attachments/assets/1792024f-ba1f-44ae-bf36-8e5d9c35808e" />

Note. On the Multiclamp 700A, Primary Output is labelled as Scaled Output and Secondary Output as Raw Output.

Select **Setup > Amplifiers & Input Channels** from WinEDR's main menu and select your Multiclamp amplifier type (Multiclamp 700A or Multiclamp 700B) for both Amplifier #1 and Amplifier #2. (Note. If a second Multiclamp is in use, Amplifier#3 and Amplifier#4 should be  defined similarly.)

<img width="362" height="150" alt="Image" src="https://github.com/user-attachments/assets/5a713641-3ecb-4d6d-961e-a8964563df4c" />

<img width="361" height="155" alt="Image" src="https://github.com/user-attachments/assets/a6d6caed-eb55-4790-8f12-dd754dcdd83c" />

**Multiclamp 700A/B Commander**

The Multiclamp 700A or B is operated from the Multiclamp 700A or B Commander control panel. This software (supplied with the device or downloadable from the Molecular Devices web site) should be installed and executed before configuring WinEDR.

 <img width="358" height="570" alt="Image" src="https://github.com/user-attachments/assets/d3a113ab-9a7d-46c8-bc0d-3b782d38063f" />

A communications link between the Multiclamp Commander control panel and WinWCP is automatically set up after both Multiclamp Commander and WinWCP programs are started, allowing WinWCP to determine current and voltage channel scaling factors and voltage/current-clamp mode for each amplifier channel.

**Resetting the Multiclamp-WinWCP Communications Link**

If Multiclamp Commander is stopped and restarted while WinWCP is running, communications between the programs can be lost. It can be reestablished by selecting **Setup > Reset Multiclamp 700A/B Link** from the WinEDR main menu.

## Axopatch 200

https://www.moleculardevices.com/sites/default/files/en/assets/data-sheets/dd/cns/axon-axopatch-200b-microelectrode-amplifier.pdf

The Axon (now Molecular Devices) Axopatch 200A&B patch clamps provide gain and current-/voltage-clamp operating mode information via gain and mode telegraph outputs on the rear panel of the amplifier. Up to 4 Axopatch 200 patch clamps can be supported.

**Input/Output Connections**

Connections must be made between the Axopatch 200 **Scaled Output**, **10 Vm** and **I Output** signal output channels, **Gain** and **Mode** telegraph channels, and the analogue inputs of the laboratory interface. A connection must also be established between an analogue output and the Axopatch 200 **Command Input**.

<img width="771" height="113" alt="Image" src="https://github.com/user-attachments/assets/e113e568-9b2d-4dc5-9679-8caca23f0671" /> 

Select **Setup > Input Channels & Amplifiers** from WinEDR's main menu and select **Axopatch 200** as Amplifier#1. Ensure that the settings on the VCLAMP and ICLAMP pages are as shown below.

<img width="382" height="576" alt="Image" src="https://github.com/user-attachments/assets/32421170-aa04-4008-864b-d4c8831fdd17" />
<img width="373" height="568" alt="Image" src="https://github.com/user-attachments/assets/5fcc20db-d369-470a-83be-4dee1fdea7db" />

Note. In voltage-clamp mode, the Axopatch **Scaled Output** channel provides the current signal and the **10 Vm** output provides the cell membrane potential. In current-clamp mode, **Scaled Output** switches to membrane potential and the **I Output** output must be monitored for the current. WinEDR's input channel #1 is automatically switched between digitiser channel AI1 and the AI channel selected for I Output (usually AI4) when the Axoclamp is switched between voltage- and current-clamp mode. 

**Multiple Axopatch 200 amplifiers.**

Up to four Axopatch 200 amplifiers can be defined as Amplifiers #1-#4. Note that, due to limitations in the number of available digitiser AI channels it may be necessary to disable software-switching of 10 Vm/I Output and physically switch the cables and/or disable Gain or Mode telegraph channels (by setting the telegraph channel's AI input to  OFF. 

## Axopatch 1D

The Axon (now Molecular Devices) Axopatch 1D patch clamps provide gain and current-/voltage-clamp operating mode information via a gain telegraph output on the rear panel of the amplifier. Up to 4 Axopatch 1D patch clamps can be supported.

<img width="747" height="400" alt="Image" src="https://github.com/user-attachments/assets/84a6f90f-f9e6-407b-8e82-f731d331dc27" />


**Input/Output Connections**

Connections must be made between the Axopatch 1D **Scaled Output** and **10 Vm** and signal output channels, **Gain** telegraph channel, and the analogue inputs of the laboratory interface. A connection must also be established between an analogue output and the Axopatch 1D **Command Input**.

<img width="777" height="112" alt="Image" src="https://github.com/user-attachments/assets/4f3209e5-b8fa-4bc6-a41d-fa7b50298475" />

Select **Setup > Input Channels & Amplifiers** from WinEDR's main menu and select **Axopatch 1D** as Amplifier#1. Ensure that the settings are as shown below.

<img width="533" height="723" alt="Image" src="https://github.com/user-attachments/assets/bea59703-d6bd-4240-a9a6-fcd0b5ee0b9b" />

**Multiple Axopatch 1D amplifiers.**

Up to four Axopatch 1D amplifiers can be defined as Amplifiers #1-#4. Note that, due to limitations in the number of available digitiser AI channels it may be necessary to disable Gain telegraph channels (by setting the telegraph channel's AI input to  OFF). 

The Axon Axoclamp 2B is a switched-mode or continuous, single- or two-electrode voltage clamp.

<img width="1127" height="467" alt="Image" src="https://github.com/user-attachments/assets/2f4306ec-437f-448b-91d8-142355071a69" />

**Input/Output Connections**

Connections must be made between the Axoclamp 2B **Im** and **10 Vm** signal output channels and the analogue inputs of the laboratory interface. Connections must also be established between analogue output AO0 and the Axoclamp 2 **Voltage-Clamp Command Input** and AO1 and  the **Current-Clamp Command Input**.

<img width="915" height="182" alt="Image" src="https://github.com/user-attachments/assets/2f2b54e1-fa89-4b2a-a8cb-aebac3037b1b" />

## Axoclamp 2B

Select **Setup > Input Channels & Amplifiers** from WinEDR's main menu and select as Amplifier#1 the **Axon Axoclamp 2** option for the type of headstage (HS1, HS10, HS0.1) in use.

<img width="532" height="722" alt="Image" src="https://github.com/user-attachments/assets/8154b5d3-502e-45a2-a757-aa1935d313bd" />

## AMS-2400

https://www.a-msystems.com/p-301-model-2400-patch-clamp-amplifier.aspx

The A-M Systems AMS-2400 patch clamps provide gain and current-/voltage-clamp operating mode information via gain and mode telegraph outputs on the rear panel of the amplifier. Up to 4 AMS-2400 patch clamps can be supported.

**Input / Output Connections**

For each AMS-2400 in use, connections must be made between the **Mode Output**, **Fixed Vm** and **Fixed Im** signal output channels, **Gain** and **Mode** telegraph channels, and the analogue inputs of the laboratory interface. A connection must also be established between an analogue output and the AMS-2400 **Command Input**.

<img width="777" height="111" alt="Image" src="https://github.com/user-attachments/assets/e24ba4be-5ec7-4635-990b-25f9509ad84a" />

In voltage-clamp mode, the **Mode Output** channel monitors the current signal and **Fixed Vm** provides the cell membrane potential. In current-clamp mode, the **Mode Output** switches to membrane potential and **Fixed Im** output is monitored for the current. The current- voltage-clamp mode switching between the **Fixed Vm** and **Fixed Im** outputs can be accomplished either by physically changing the signal cable attachments or by reassigning analogue inputs using software.

Select **Setup > Input Channels & Amplifiers** from the WinEDR main menu and select AMS-2400  as the amplifier type on the Amplifier #1 page of the Input Channels & Amplifiers Setup dialog box, as shown below.

<img width="465" height="717" alt="Image" src="https://github.com/user-attachments/assets/c5719be8-c377-4e26-9fe4-6d67fbc73546" />
<img width="472" height="712" alt="Image" src="https://github.com/user-attachments/assets/4b9d6f99-d091-4230-ba75-4e1fe85227ba" />

Note. In voltage-clamp mode, the AMS-2400 **Mode Output** channel provides the current signal and the **Fixed Vm** output provides the cell membrane potential. In current-clamp mode, **Mode Output** switches to membrane potential and the **Fixed Im** output must be monitored for the current. WinEDR's input channel #1 is automatically switched between digitiser channel AI1 and the AI channel selected for **Fixed Im** (usually AI4) when the patch clamp is switched between voltage- and current-clamp mode. 

**Multiple AMS-2400 amplifiers.**

Up to four AMS-2400 amplifiers can be defined as Amplifiers #1-#4. Note that, due to limitations in the number of available digitiser AI channels it may be necessary to disable software-switching of Fixed Vm/Fixed Im and physically switch the cables and/or disable Gain or Mode telegraph channels (by setting the telegraph channel's AI input to  OFF. 

## NPI ELC-03XS

https://www.npielectronic.com/product/elc-03xs/

The NPI ELC-03XS Amplifier provides current and voltage and gain telegraph outputs on the front panel of the amplifier. Up to 4  NPI ELC-03XS amplifiers 
can be supported. 

**Input / Output Connections**

For each  ELC-03XS in use, connections must be made between the **Current Output**, **Potential Output** and **Command Input** signal channels, **Current** and **Potential Gain** telegraph channels, and the analogue inputs of the laboratory interface. Connections must also be established between two analogue outputs and the **Command Input** and **Stimulus Inputs**.

<img width="816" height="126" alt="Image" src="https://github.com/user-attachments/assets/aa794bb3-aba0-4b11-ad4f-fba04c56ae04" />

Select **Setup > Input Channels & Amplifiers** from WinEDR's main menu and select **NPI ELC-03XS**  as the amplifier type on the Amplifier #1 page of the Input Channels & Amplifiers Setup dialog box, as shown below.

<img width="371" height="572" alt="Image" src="https://github.com/user-attachments/assets/640a7082-72f3-4f06-98e1-ed4d682c4b7a" />
<img width="372" height="568" alt="Image" src="https://github.com/user-attachments/assets/46328630-550e-4260-a56e-c93b4362ce57" />

Note. The **Current Output** channel, attached to the WinEDR primary input (Ch.0) monitors the current signal in both voltage- and current-clamp operating modes. In voltage clamp mode, the cell potential, attached to the WinEDR secondary input (Ch.1), is obtained from **Command Input** (attached to AI1) and, in current-clamp mode from the **Potential Output** (attached to AI4). 

**Multiple ELC-03XS amplifiers.**

Up to four amplifiers can be defined as Amplifiers #1-#4. Note that, due to limitations in the number of available digitiser AI channels it may be necessary to disable software-switching of Command Input / Potential Output and physically switch the cables and/or disable Gain or Mode telegraph channels (by setting the telegraph channel's AI input to  OFF. 

## EPC-8 & others

WinEDR supports many of the commonly available patch and voltage-clamps and (when the facility is available) can read the current gain and clamp mode (voltage- or current-clamp) via telegraph channels. 

**Input / Output Connections**

Two digitiser analog input channels (AI0, AI1) are required to digitise the cell membrane current (Im) and voltage (Vm) outputs from the amplifier and an analog output (AO0) is required to supply the voltage- or current-clamp command signal. Additional analogue inputs (usually, AI6, AI7) are required to digitise gain or mode telegraph signals, if the amplifier supports. The required primary and secondary input channel, command voltage output, gain and mode telegraph signals connections for amplifiers currently supported by WinEDR are shown below.

<img width="885" height="892" alt="Image" src="https://github.com/user-attachments/assets/5c2e5bc6-d282-4bd5-88d5-b43eccd05106" />


**Configuring WinEDR Amplifier Support** 

Select **Setup > Input Channels & Amplifiers** from the WinEDR main menu to open the Input Channels & Amplifiers Setup dialog box and select your type of amplifier from as Amplifier#1.

<img width="477" height="712" alt="Image" src="https://github.com/user-attachments/assets/4230eae8-646d-4d3f-ae22-39990a8ff53c" />

If required, the Gain and Voltage/current clamp mode telegraph inputs can be changed to another analog input channel. However, if this is done, the physical connections between the amplifier and the laboratory interface must be adjusted to match. Telegraphs can also be disabled by selecting **Off** as the input channel. When telegraphs are disabled, gain and/or voltage/current clamp mode can be entered manually by the user.

WinEDR automatically sets the Primary and Secondary input channel and command channel scale factors and units in the dialog box for your type of patch clamp. If necessary, these can be altered by the user. This is most likely to be case for the command scaling factors where where a range of division factors are available on most common patch clamp amplifiers. The default settings are set to the most commonly used stimulus scalings (0.02 or 0.1) for the amplifier. In the case of amplifiers where the primary/secondary channels switch output signals in current- or voltage-clamp mode, two different primary and secondary channel scaling factors can be entered, by selecting the ICLAMP or VCLAMP options. 

**Unsupported Amplifiers**

If your patch or voltage-clamp amplifier is not specifically supported by WinEDR, current and voltage scaling information can still be entered manually by the user. To set up a manual amplifier configuration, select **Manual Gain Entry** as the amplifier type.

<img width="470" height="717" alt="Image" src="https://github.com/user-attachments/assets/93a8132b-6a8c-406b-88dc-5cd6003be770" /><

**Primary Channel (Im):** The amplifier membrane current output should be connected to this input channel (AI0 for Amplifier#1). Enter the measurement units of the current (pA, nA, uA, mA, A) into the **Units** box and the amplifier current scaling factor of the amplifier at minimum gain in V/units into the **Scale factor** box. The scaling factor can typically be obtained by reading the minimum gain setting of the rotatable current gain switch, found on most patch-clamp amplifiers (e.g. a minimum gain settings of 1mV/pA is equivalent to a scaling factor of 0.001V/pA.)

**Secondary Channel (Vm):** The amplifier membrane potential output should be connected to this input channel (AI1 for Amplifier#1). Enter the measurement units of the voltage (mV) in the Units box and the amplifier voltage scaling factor, in V/Units, into the Scale factor box. (Most amplifiers have a fixed scaling factor of 0.01 V/mV).

**Voltage-clamp command channel:** Analog output (AO0 for Amplifier#1) should be connected to the amplifier command voltage input. Enter the voltage-clamp command potential scaling factor (membrane potential/command voltage) into the **Scale factor** box. (A label specifying the command voltage scaling factor can usually be found beside the command voltage input socket on the amplifier. (Typical values are 0.1 V/V or 0.02 V/V)

**Current-clamp command channel:** Enter the current-clamp command potential scaling factor (membrane current/command voltage) into the **Scale factor box**. The current clamp command scaling factor can usually be found in the amplifier user manual. Typical values are between 1E-9 A/V and 1E-10 A/V. (Usually the current command signal is applied to the same input on the amplifier as the voltage command (AO0 for Amplifier#1), however on some there may be a separate current command input.)

**Note 3.** The Heka EPC-8 gain and mode telegraphs are TTL digital signals provided via a 50 way IDC ribbon cable on the rear of the EPC-8. The signals in the table below must be connected to the digital inputs of the laboratory interface.

<img width="836" height="132" alt="Image" src="https://github.com/user-attachments/assets/f0b07281-9a44-42a7-b11b-830256ae2da1" />

## Input Channels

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




Note 4. WPI EVC-4000 command voltage input (on rear panel) is common for amplifiers #1-#4 is connected to AO Ch.0























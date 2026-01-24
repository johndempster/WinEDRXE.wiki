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



Note 4. WPI EVC-4000 command voltage input (on rear panel) is common for amplifiers #1-#4 is connected to AO Ch.0








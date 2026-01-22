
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




The Axon (now Molecular Devices) Axopatch 200A&B patch clamps provide gain and current-/voltage-clamp operating mode information via gain and mode telegraph outputs on the rear panel of the amplifier. Up to 4 Axopatch 200 patch clamps can be supported.

<img width="450" height="158" alt="Image" src="https://github.com/user-attachments/assets/a96e62e1-d112-488d-8375-c04887e908a3" />

**Input/Output Connections**

Connections must be made between the Axopatch 200 **Scaled Output**, **10 Vm** and **I Output** signal output channels, **Gain** and **Mode** telegraph channels, and the analogue inputs of the laboratory interface. A connection must also be established between an analogue output and the Axopatch 200 **Command Input**.

<img width="771" height="113" alt="Image" src="https://github.com/user-attachments/assets/e113e568-9b2d-4dc5-9679-8caca23f0671" /> 

Select **Setup > Input Channels & Amplifiers** from WinEDR's main menu and select **Axopatch 200** as Amplifier#1. Ensure that the settings on the VCLAMP and ICLAMP pages are as shown below.

<img width="382" height="576" alt="Image" src="https://github.com/user-attachments/assets/32421170-aa04-4008-864b-d4c8831fdd17" />
<img width="373" height="568" alt="Image" src="https://github.com/user-attachments/assets/5fcc20db-d369-470a-83be-4dee1fdea7db" />

Note. In voltage-clamp mode, the Axopatch **Scaled Output** channel provides the current signal and the **10 Vm** output provides the cell membrane potential. In current-clamp mode, **Scaled Output** switches to membrane potential and the **I Output** output must be monitored for the current. WinEDR's input channel #1 is automatically switched between digitiser channel AI1 and the AI channel selected for I Output (usually AI4) when the Axoclamp is switched between voltage- and current-clamp mode. 

**Multiple Axopatch 200 amplifiers.**

Up to four Axopatch 200 amplifiers can be defined as Amplifiers #1-#4. Note that, due to limitations in the number of available digitiser AI channels it may be necessary to disable software-switching of 10 Vm/I Output and physically switch the cables and/or disable Gain or Mode telegraph channels (by setting the telegraph channel's AI input to  OFF. 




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

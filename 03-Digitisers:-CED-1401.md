## CED 1401 Series

Cambridge Electronic Design Ltd. (www.ced.co.uk)

The CED 1401 series consists of an external microprocessor-controlled programmable laboratory interface units attached to the PC via a digital interface card or USB. There are 4 main types of CED 1401 in common use - CED 1401, CED 1401-plus, CED Micro-1401 and CED Power-1401. They are all fully supported WinEDR with the exception that only 4 analog input channels are available on the Micro1401 and that the maximum sampling rate and number of samples/sweep for the standard CED 1401 is substantially less than the others.

**Software installation**

Before WinEDR can use these interface units, the CED 1401 device driver (CED1401.SYS), support library (USE1432.DLL), and a number of 1401 command files  stored in the directory \1401 must be installed on the computer. The installation procedure is as following, but see CED documentation for details.

1) Install the CED interface card in a PC expansion slot and attach it to the CED 1401 via the ribbon cable supplied or attach to USB port for USB versions.

2) Download the CED 1401 Standard Windows Installer program (WINSUPP.EXE) from the CED web site (http://www.ced.co.uk/upu.shtml) and run it to install the CED1401.SYS device driver and 1401 commands.

3) Ensure that the CED 1401 is switched on, and then reboot your computer.

4) Select **Setup > Laboratory Interface** from the WinEDR main menu. If you have a CED 1401 with standard analog ±5V output voltage range, select **CED 1401 (16bit)(5V)** from the list of laboratory interface options. If you have a CED 1401 with a ±10V output voltage range, select **CED 1401 (16bit)(10V)**.

<img width="339" height="193" alt="Image" src="https://github.com/user-attachments/assets/76a7efeb-5ced-4eef-8bde-64aaa9405a55" />

**Inputs & Outputs**

<img width="687" height="892" alt="Image" src="https://github.com/user-attachments/assets/845328b6-6066-44b0-a966-0d1d6d5dd821" />

Note.1 Standard CED 1401 Only. Events Inputs 2, 3, and 4 must be connected together and connected to DAC Output 2, to synchronise A/D sampling, D/A waveform generation and digital pulse output for WinEDR’s Seal Test option and recording with stimulus pulse protocols.

Note 2. A TTL pulse on the Ext. Sweep Trigger input triggers the start of a recording sweep when Ext Trigger sweep trigger mode has been selected.

Note 3. An active-high TTL pulse on the Ext. Stimulus Trigger input triggers the start a stimulus program which has been set up with the External Stimulus Trigger = Y option.

**Troubleshooting tips**

Verify that the CED 1401 is working correctly, before investigating problems using WinEDR. Use the TRY1401W program to test the CED 1401.

WinEDR uses the commands, ADCMEMI.CMD, MEMDACI.CMD and DIGTIM.CMD with the CED 1401; ADCMEM.GXC, MEMDAC.GXC and DIGTIM.GXC with the CED 1401-plus; and ADCMEM.ARM, MEMDAC.ARM and DIGTIM.ARM with the CED Micro-1401. All three commands must be available within the \1401 directory.

**Power 1401** The digital pattern output command DIGTIM appears to behave differently on different versions of the Power 1401 resulting in the the digital output waveforms in a WinEDR stimulus protocol being produced incorrectly (On/Off levels are inverted and pulse durations are incorrect). This problem can be corrected by setting the CEDPOWER1401DIGTIMCOUNTSHIFT entry in the WinEDR lab interface.xml file in c:\WinEDR to 0.

Stop the WinEDR program (if it is running) and open the file c:\WinEDR\lab interface.xml with the Notepad text editor and search for the entry:

CEDPOWER1401DIGTIMCOUNTSHIFT>1</CEDPOWER1401DIGTIMCOUNTSHIFT

Change it to:

CEDPOWER1401DIGTIMCOUNTSHIFT>0</CEDPOWER1401DIGTIMCOUNTSHIFT

and save the file.

**Standard CED 1401** The performance of the original CED 1401 interface unit is very limited compared to later models. The number of samples/record is limited to a total of 8192 and the achievable sampling rate when stimulus pulses are being generated is limited to a maximum of around 20 kHz divided by the number of channels. In some circumstances, the sampling rate set by WinEDR can exceed the capabilities of the standard 1401, resulting in samples between mixed up between channels. This problem can be resolved by reducing the number of samples per record or by increasing the duration of the recording sweep. The CED 1401 ISA card default I/O port addresses are at 300H. Check that these do not conflict with other cards within the computer. The CED 1401 also makes use of DMA channel 1 and an IRQ channel (IRQ2). These may also conflict with other cards. Some standard 1401 appear to fail the DMA (direct memory access) test in TRY1401W and this also causes problems when running WinEDR. If this error occurs, disable the DMA channel, by clicking on the CED 1401 icon within the Windows Control Panel and un-checking the Enable DMA transfers check box.

## Digidata 1440A-1550B

Molecular Devices Corporation (www.moleculardevices.com)

The Molecular Devices Digidata 1440A - 1550B range of interfaces consists of self-contained, mains-powered digitiser units with BNC I/O sockets attached to the host computer via a USB 2.0 port. They support sampling rates up to 500 kHz (16 bit resolution) on up to 8 channels. They have a fixed input and output voltage range of +/-10V and support 8 analog and 8 digital output channels.

**Software Installation**

WinEDR uses Molecular Device's software libraries (AxDD1550.DLL, AxDD1550B.DLL or AxDD1550A.DLL) and device drivers for the Digidata 1440-1550 Series installed with the **PCLAMP 10.7.0** (or earlier) software package. _(NOTE. Currently (Jan 2026) WinEDR is incompatible with the PCLAMP 11 and later Digidata drivers, resulting in program crashes and failure to detect the Digidata device.)_

1) Download the installation file for PCLAMP 10.7.0 from 

https://support.moleculardevices.com/s/article/Axon-pCLAMP-10-Electrophysiology-Data-Acquisition-Analysis-Software-Download-Page

2) If a different version of PCLAMP is currently installed remove it.

3) Install the PCLAMP 10.7.0   software.

4) Reboot the computer.

5) Attach the Digidata interface unit to a USB port and turn it on.

6) Run WinEDR and select Setup > Laboratory Interface from the main menu to open the Laboratory Interface Setup dialog box. Then select your Digidata device from the Laboratory Interface list: Molecular Devices Digidata 1440, Molecular Devices Digidata 1550B, etc.

<img width="434" height="167" alt="Image" src="https://github.com/user-attachments/assets/4f4cc8d4-ed72-4e7d-a339-7daf4eaeaa94" />

**Input / Output Connections**

Signal input and output connections are made via the BNC sockets on the front of the Digidata 1440A digitiser unit.

<img width="581" height="882" alt="Image" src="https://github.com/user-attachments/assets/66dcbd41-f67b-4596-af83-c82402b8efb1" />

**Notes.**

a) The HumSilencer feature of the Digidata 1550A and B is not currently supported by WinEDR

b) When a recording is sweep manually terminated (by the user clicking the Stop button in the Record to Disk window) while WinEDR is waiting for an external START trigger pulse in the Ext Triggered recording mode, an additional trigger pulse must be applied to the Digidata START input to terminate recording.

c) Support for analog input channel re-mapping (in the AI Ch. column of the Input Channels table in the Input Channels & Amplifier Setup dialog box) is limited. Recording channels can only be remapped to HIGHER analog input numbers. 


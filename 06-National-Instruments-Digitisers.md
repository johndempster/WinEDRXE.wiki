National Instruments Inc. (www.ni.com)

WinEDR is compatible with most National Instruments multifunction data acquisition cards or devices, including M, X, and E series cards. The USB-6341-BNC device is currently recommended. The National Instruments NIDAQ-MX device drivers must be installed before WinEDR can use the interface card. 

Software installation

1) Open the NIDAQ-MX driver download page on the National Instruments web site

https://www.ni.com/en/support/downloads/drivers/download.ni-daq-mx.html

and click DOWNLOAD to download and install the drivers.

2) Run National Instruments > Measurement & Automation Explorer from the Windows Programs menu. You should find the card listed under Devices & Interfaces.  Note the Device number (Dev1, Dev2 etc.) of the card.

<img width="467" height="277" alt="Image" src="https://github.com/user-attachments/assets/44e7b9aa-f045-421b-a123-b8b61d95deec" />

3) Right-click over the device and select **Self Test** to check that the device is functioning correctly. 

4) Select Setup > Laboratory Interface from the WinEDR main menu to open the Laboratory Interface Setup dialog box then select National Instruments (NIDAQ-MX) from the list of labo0ratory interface options. Select the device number of the card listed in the NI Devices & Interfaces list from the Device list (usually Dev1 if only one card is installed).



8)Set the A/D Input mode. If you are using a BNC-2110 or BNC-2090 input/output box, select Differential.  (Note. The SE/DI switches on a BNC 2090 panel must be set to DI ) If you are using a Lab-PC or 1200 series card, set the A/D Input mode to Single Ended (RSE).


Signal input / output connections
Signal input and output from National Instruments PCI cards are made via 68 pin sockets on the rear of the card attached to BNC socket input/output panels (BNC-2110 or BNC-2090 ) or screw terminal panels by appropriate shielded cables available from National Instruments. 
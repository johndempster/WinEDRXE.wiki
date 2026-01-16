Molecular Devices (moldev.com)

<img width="1128" height="431" alt="Image" src="https://github.com/user-attachments/assets/ea378da8-357f-4465-90e1-bda2df4cfcbd" />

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






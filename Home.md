# Arrow USB Programmer   
  One time installation of Quartus support libraries is needed. There are no custom USB drivers needed, WHQL certified Drivers from FTDI Chip are used.


**Table of content**    
* Important Note  
* Download Setup Files
* JTAG Frequency  
* Installing Instruction of the newest version  
     * Windows
     * Linux  
* Revision change history      

**Important Note**    

Modules produced after June 2020 are no longer compatible with the older drivers.

Please install driver version 2.4 or newer

See also driver revision change history: <a href="http://www.google.com/search?q=commonmark&amp;hl=en">Revisionchangehistory</a>    
 

**Download Setup Files**    
* Arrow USB Programmer Setup Libraries     

**JTAG Frequency**

Default JTAG Speed with driver Version 2.4 is 20 MHz.  
| USB controller  | Maximum Frequency  | Other valid frequencies |
| :------------ |:---------------|:-----|
| FT2232D      | 6 MHz | 3 MHz, 2 MHz, 1.5 MHz, 1.2 MHz … 92 Hz|
| FT2232H      | 20 MHz         |15 MHz, 10 MHz, 7.5 MHz, 6 MHz … 460 Hz|   

Change on Linux:

* Change via <a href="http://www.google.com">Quartus Tools</a> or ".arrow_usb_blaster.conf" file, see install instructions    

Change on Windows    

* Change via <a href="http://www.google.com">Quartus Tools</a> or change registry:  
   * Open Registry Editor on section: HKEY_LOCAL_MACHINE\SOFTWARE\   
   * Browse to Altera Corporation\JTAGServer\Hardware_Arrow_USB_Blaster   
   * Change value from TckFrequency    

* See also PDF included in "C:\Program Files\Arrow\Arrow USB Blaster" installation    

**Installing Instruction of the newest version**  

__Windows__        
   1. Install Quartus Software  
   2. Download the appropriate version of Arrow USB Programmer2   
   3. Run Install to install the Arrow USB Programmer.The setup executable installs the programmer DLL and adds some keys to the registry of the PC.   
   4. After connecting  Arrow USB Programmer2 to the PC, two unknown devices might appear in the “Other devices” section of device manager of the PC.   

   5. Windows usually automatically finds the appropriate drivers for these devices. After some time, the “Other devices” section should be empty. Instead, two USB Serial Converters should be listed in the section “USB Serial Bus controllers”. Furthermore, a USB Serial Port should be listed in the “Ports (COM & LPT)” section.   

Note:

* In case Windows does not automatically find the appropriate drivers go to http://www.ftdichip.com/Drivers/D2XX.htm to download the setup executable to install the required drivers.  

Known issues:

 * In case Arrow USB Blaster is selectable on Quartus, but no device can be detected, reinstall FTDI drivers from http://www.ftdichip.com/Drivers/D2XX.htm .    
 * HW server service of quartus request only one time programmer from Arrow DLLs.  In case of dynamically connect/disconnect FTDI programmer or other FTDI based boards it's sometimes needed to restart HW server service of Quartus to link again to the correct FTDI.  

For problems on Windows, please check Troubleshooting Guide and use Diagnostic program, available on <a href="http://www.google.com">Arrow_USB_Programmer Setup Libraries Download Area. </a>  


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


<p align="center"><img src="https://user-images.githubusercontent.com/59302789/73149408-3344ee80-40e7-11ea-8ace-aa5fbcfac81f.png" alt="Windows" width="360" height="200"/> </p>      

<p align="center"><img src="https://user-images.githubusercontent.com/59302789/71541451-29f92280-297f-11ea-8087-c48f3ec2e6f8.jpg" alt="Computers" title="Windows" width="360" height="200" /></p>     

**_Table of Expenses_**   
<table>
   <tr align="center">
     <th> NAME </th>
     <th> MONTH </th>
     <th> EXPENSES </th>
  </tr>
  <tr align="center">
     <td> Raji </td>
     <td> May </td>
     <td> 1000 </td>
  </tr>
  <tr align="center">
     <td> Manasa </td>
     <td> June </td>
     <td> 2000 </td>
  </tr>
  <tr align="center">
     <td> Jhansi </td>
     <td> July </td>
     <td rowspan="3"> 3000 </td>
  </tr>
  <tr align="center">
     <td> Krishna </td>
     <td> August </td>
  </tr>
  <tr align="center">
     <td> Ravi </td>
     <td> September </td>
  </tr>
</table>

**_Side by side Tables_**
<table>
<tr>
   <th> Table 1</th>
   <th> Table 2</th>
</tr>
<tr><td>
  |Table 1|Middle|Table 2|
  |--|--|--|
  |a|not b|and c|
  </td><td>
  |b|1|2|3| 
  |--|--|--|--|
  |a|s|d|f|
 </td>
</tr>
</table>

  
  


  
     


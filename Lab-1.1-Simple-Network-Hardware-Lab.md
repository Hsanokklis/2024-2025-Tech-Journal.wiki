## Network Diagram 

![{650371CD-C3F1-44C5-A801-900BABB08F9F}](https://github.com/user-attachments/assets/4581aead-cd54-416a-b29c-e52e045bfe8e)

## Equiptment

_This lab requires physical hardware!_

* 1841 router 
* 2960 switches (small netgear switches)
* Laptop/Server (Foster workstations booted to Kali Linux thumbdrives)

![{73B663EB-DF9D-435F-8372-9289A60E843F}](https://github.com/user-attachments/assets/c0e436c1-2c04-47a0-b95f-86f59d94dd68)


## Connections 

### Use Ethernet cables to connect gear
* Use ethernet ports on the 1841 (and not the serial ports) 

### Console into the 1841 using a USB console cable and Putty: 
* Plug serial console cable (blue light) into USB port on Workstation 
* Open Device Manager to see what COM port it is using: 

> COM --> Communications port 
>  * a hardware interface on a computer that allows user to conenct external devices and transfer data 
> 
> ![{46091B70-83FB-4805-AE40-B00B6B92B5BA}](https://github.com/user-attachments/assets/a691849c-4d57-414f-85ce-f08c374ec8e3)

* Power on switch (plug it in if not already running) 
* Open Putty on workstation 
* Under Connection - Go to Serial and enter the following: 
   * Serial Line to Connect: _COM port from Step 2_ 
   * Bits per sec: 9600 
   * Data bits: 8
   * Parity: none 
   * Stop bits: 1 
   * Flow control: 1 
* Under session - Select serial and change the COM port to the # from step 2: 
* Click Open - Hit Enter and you have access 

###





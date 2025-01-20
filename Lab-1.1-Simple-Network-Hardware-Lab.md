[Back](https://github.com/Hsanokklis/2024-2025-Tech-Journal/wiki/Module-1---IP-Review)

## Assignment details: 

This is our first time working with physical hardware! The goal of this assignment is to set up a simple network and be able to ping between 2 computers via a switch and router. This lab is taking packet tracer and bringing it to life. 

**Lab Partners:** Matthew Compton and Savannah Ciak

***

<details>
<summary><h2>Network Diagram</h2></summary>

![image](https://github.com/user-attachments/assets/9e81d431-2e08-4520-a72d-70b49a712a26)

_Labeling done by Savannah Ciak_

</details>

<details>
<summary><h2>Physical Hardware Setup and Equipment</h2></summary>

![image](https://github.com/user-attachments/assets/66540d53-a1f4-40d1-9306-0b131e1b5c87)
 
_Diagram by Savannah Ciak_

_This shows the foster switch (on the left) and the skiff switch (on the right) on top of the 1841 router. The router was connected to a Windows machine using a USB console cable, and configured using Putty (see the light purple cable)._

* 1841 router 
* 2960 switches (small netgear switches)
* Laptop/Server (Foster workstations booted to Kali Linux thumbdrives)
* Cabling

> ![{73B663EB-DF9D-435F-8372-9289A60E843F}](https://github.com/user-attachments/assets/c0e436c1-2c04-47a0-b95f-86f59d94dd68)

> ### Important Note about COM ports: 
> * We are not using COM ports for this lab
> * PuTTy calls USB, COM ports. (USB is serial)
> COM POrts are a hardware interface on a computer that allows user to connect external devices and transfer data. The diagram below are the COM ports used on older routers, but our router does not have these ports: 
> 
> ![{46091B70-83FB-4805-AE40-B00B6B92B5BA}](https://github.com/user-attachments/assets/a691849c-4d57-414f-85ce-f08c374ec8e3)


</details>

<details>
<summary><h2>Connections</h2></summary>

### Use Ethernet cables to connect gear
* Use ethernet ports on the 1841 (and not the serial ports) 

### Console into the 1841 using a USB console cable and Putty: 
* Plug serial console cable (blue light) into USB port on Workstation 
* Open `Device Manager` to see what `COM port` it is using: 

![{790DB826-4759-41DB-B243-3B201B96015F}](https://github.com/user-attachments/assets/10014352-0996-4de9-ba27-eba11cdfe590)


</details>

* Power on switch (plug it in if not already running) 
* Open Putty on workstation 
  * `CTRL+Break` used to send a break signal 
* Under Connection - Go to Serial and enter the following: 
   * Serial Line to Connect: _COM port from Step 2_ 
   * Bits per sec: 9600 
   * Data bits: 8
   * Parity: none 
   * Stop bits: 1 
   * Flow control: 1 

![{F1575131-EBFF-428B-9017-784118C83E03}](https://github.com/user-attachments/assets/c780effb-d361-47cd-afdc-9116ca338368)

* Under session - Select serial and change the COM port to the # from step 2: 
* Click Open - Hit Enter and you have access 

![{2965C761-3DA9-41C3-AB36-65DDF8637A9A}](https://github.com/user-attachments/assets/1953975e-5761-4a30-a199-c97902bc275c)

![{08B513DB-685C-4A83-97A9-32E5620ABF60}](https://github.com/user-attachments/assets/28872a0c-f3fe-4a14-9c96-3db3a77834ef)

![{5AD404C6-7524-4B6A-B539-02D32E2EEA00}](https://github.com/user-attachments/assets/cddfea0a-4ffc-4ad1-b7cc-8b81798df864)

> [!NOTE]  
> * Subnet for Foster is 192.168.3.0/24 
> * Subnet for Skiff is 192.168.1.0/24

### Foster and Skiff

![{D51FBBF9-BD83-4433-B5AB-E4BF826678BF}](https://github.com/user-attachments/assets/efa1f681-cc4e-4181-820a-9299bcf56ad4)



![{D72BB04F-7F74-4433-9348-9215D9AA1673}](https://github.com/user-attachments/assets/960498b4-de19-4e2f-9830-806e892395dd)

![{C6CFD029-83E9-4866-A1C7-F36AA4DBA121}](https://github.com/user-attachments/assets/9516753c-799d-46d7-9d94-360137ec45c4)

`show ip interface` 
`no shutdown` - default is down even with an ip address

![{571D9553-0F9D-496C-9774-D205D14CE188}](https://github.com/user-attachments/assets/6b5d6b3c-fa6f-4aa7-ad4c-6de4a38bea0c)




### Configure Appropriate IPs on the router FastEthernet Interfaces 

### Configure appropriate IPs on the Laptop and Server (use Bootable Kali; see below) 

</details>

### Ping server from laptop 

*** 

### Practice Saving Router config 

* Go back Real-Time mode (clock) 
* From Router: Config Tab: Save NVRAM 
* Power Off Router - use power button 
* Power back on - Check router config to make sure Interface IP's are still there 

### Booting Classroom NUSC to Kali Linux 
 
* Plug the USB Thumbdrive into the powered off workstation
* Hit the F10 key during the NUC Splash Screen
* From the Boot Menu – Select UEFI Vendor Product Code 2
* Select “Live System (amd64)” (first option) from the menu
* That will take you into a Live Kali Linux desktop
* If needed:
   * Username: kali
   * Password: kali








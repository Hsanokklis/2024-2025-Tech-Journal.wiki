[Back](https://github.com/Hsanokklis/2024-2025-Tech-Journal/wiki/Module-1---IP-Review)

## Assignment details: 

This is our first time working with physical hardware! The goal of this assignment is to set up a simple network and be able to ping between 2 computers via a switch and router. This lab is taking packet tracer and bringing it to life. 

**Lab Partners:** Matthew Compton and Savannah Ciak

_Lab notes were borrowed from [Savannahs](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Simple-Hardware-Lab) Tech journal entry_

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
<summary><h2>Connections and PuTTY</h2></summary>

### Booting Classroom Workstations to Kali Linux USBs

1. Plug the USB Thumbdrive into the powered off workstation
1. Hit the F10 key during the NUC Splash Screen
1. From the Boot Menu – Select UEFI Vendor Product Code 2
1. Select “Live System (amd64)” (first option) from the menu
1. That will take you into a Live Kali Linux desktop


### Use Ethernet cables to connect gear
* Use ethernet ports on the 1841 (and not the serial ports) 

### Console into the 1841 using a USB console cable and Putty: 
* Plug serial console cable (blue light) into USB port on Workstation 
* Open `Device Manager` to see what `COM port` it is using: 

![{790DB826-4759-41DB-B243-3B201B96015F}](https://github.com/user-attachments/assets/10014352-0996-4de9-ba27-eba11cdfe590)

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

## ANSWER NO TO INITIAL CONFIGURATION DIALOG
![{08B513DB-685C-4A83-97A9-32E5620ABF60}](https://github.com/user-attachments/assets/28872a0c-f3fe-4a14-9c96-3db3a77834ef)

### The # means the system is booting up

![{5AD404C6-7524-4B6A-B539-02D32E2EEA00}](https://github.com/user-attachments/assets/cddfea0a-4ffc-4ad1-b7cc-8b81798df864)

* Foster laptop (Savannah’s Kali) is on the 192.168.3.0/24 network.
   * The fast ethernet port on the router was assigned as fa0/0 192.168.3.1/24 (aka default gateway), and the foster laptop was assigned 192.168.3.2/24
* Skiff server (Matt’s Kali) is on the 192.168.1.0/24 network.
  * The fast ethernet port on the router was assigned as fa0/1 192.168.1.1/24 (aka default gateway), and the skiff server was assigned 192.168.1.2/24.

### Ip Configurations on Router

```
enable
config
interface fastethernet 0/0
ip address 192.168.3.1 255.255.255.0
exit
interface fastethernet 0/1
ip address 192.168.1.1 255.255.255.0
exit 
end
```

### Ip Configurations on Kali 

Configure Kali IP settings in `nmtui` 

![image](https://github.com/user-attachments/assets/bfa2af5e-f52c-44db-8c9b-223e5462756b)

* run `sudo systemctl restart network`
* Use `ip a` and `ipconfig` to check that changes have been saved


</details>

<details>
<summary><h2>Ping server from laptop </h2></summary>

Once the Kali machines have been configured, they should be able to ping one another (via IP address only since we do not have a DNS setup).

![image](https://github.com/user-attachments/assets/0178dcf1-822a-4c9f-af69-026d262a95d9)

Successful ping: 
* Foster Laptop (192.168.3.2)
* Foster default gateway (192.168.3.1)
* Skiff default gateway (192.168.1.1)

* Foster Server was able to successfully ping:
* Foster default gateway (192.168.3.1)
* Skiff Server (192.168.1.2)

![image](https://github.com/user-attachments/assets/16790c94-522b-463c-83d7-12ace4890210)


</details>

<details>
<summary><h2>Resert Startup to Default</h2></summary>

* From putty, press `ctrl-break` while the router starts booting
* At the ROMMON prompt, type `confreg 0x2142`
* At the ROMMON prompt, type reset to `restart` the router
* When the router offers to go through setup, type `no`
* At the `Router>` prompt, type `enable` to enter the privileged enable mode
* At the `Router` prompt, type copy `running-config startup-config`
* At the `Router# prompt`, type `config t`
* At the config prompt, type `config-register 0x2102`
* Type `exit` to leave config mode
* Type `write memory` to create a configuration
* Type `reload` to reload

</details>






 









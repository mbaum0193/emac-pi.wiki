# About
I've had an old eMac sitting in my closet for the past few years and finally decided to pull it out and do something with it. I've had the idea to pull the guts out and utilize the CRT as a monitor for any computer that I could stuff inside. For this project I will be documenting the process of using a raspberry pi. I have set up the following objectives:

 - Display raspberry pi output on the CRT
 - Control CRT properties (brightness, pinch/width, size, position, etc)
 - Drive the stock speakers from the raspberry pi
 - Expose ports (USB, ethernet, audio, etc) from the side panel for easy access

There are a few projects floating around online that have done something similar. I'm planning on using their notes and expanding on them to make the process more repeatable. I've used the following as sources for the project:

https://web.archive.org/web/20170103170502/http://www.lbodnar.dsl.pipex.com/eServer/
https://en.wikibooks.org/wiki/How_to_modify_an_eMac_to_use_as_an_external_monitor
https://elinux.org/RPi_VerifiedPeripherals#HDMI-.3EVGA_converter_boxes
https://www.tonymacx86.com/threads/i-have-decided-to-hack-emacs-crt-to-work-with-any-standard-motherboard.136358/
https://www.ifixit.com/Device/eMac

### **DO THIS AT YOUR OWN RISK** 
You may break things by disassembling your eMac. Go slow and be careful. Do not touch CRT components as you may get shocked. CRTs can hold charge (at thousands of volts) and shock you even if the eMac is not plugged in. More information can be found [here](https://www.peachpit.com/articles/article.aspx?p=759704&seqNum=2)

# Taking apart the eMac
I followed the Motherboard Assembly removal process on ifixit (https://www.ifixit.com/Guide/eMac+Motherboard+Assembly+Replacement/104242) to start. The process was fairly straightforward, the hardest part was keeping track of all the screws. After completing the tutorial, I remove the motherboard from the framing and replaced it back onto the emac.

Motherboard Out
![eMac Motherboard Out](https://i.imgur.com/SENzVRhh.jpg)

This is the port that the CRT connects to
![eMac CRT Port](https://i.imgur.com/JbYRUAp.jpg)

I removed the connector from the CRT and labeled the cables. I will be soldering the leads onto a female VGA jack
![eMac CRT Cable](https://i.imgur.com/oN3wGv6.jpg)

# Pinout of the IVAD (CRT Interface cable)

Wiring Diagram for the CRT Cable
![Wiring Diagram for CRT Cable](https://upload.wikimedia.org/wikipedia/commons/0/0a/EMacVGA.png)

I'm currently waiting for some parts to come in to continue. In the meantime I'll be looking into how to initialize and control the CRT. Much of this has already been done by here (https://en.wikibooks.org/wiki/How_to_modify_an_eMac_to_use_as_an_external_monitor)

UPDATE: Parts are in!

I ordered two parts:
1. HDMI to VGA Adapter on [eBay](https://www.ebay.com/itm/New-HDMI-to-VGA-Adapter-Converter-Dongle-for-Desktop-PC-Notebook-up-to-1920x1200/163118756362)
2. D-SUB HD15 15-Pin VGA Female Assembly Solder Jack Connector. on [eBay](https://www.ebay.com/itm/5x-D-SUB-HD15-15-Pin-VGA-SVGA-Female-Assembly-Solder-Jack-Connector-Cup-Socket/121850573869)

The HDMI to VGA is necessary for using the raspberry pi. I began to look into using the composite video out but decided the HDMI output would be easier to work with.

I used the D-SUB Connector to provide an interface for the IVAD board (CRT display controller board). The pinout of the IVAD is VGA compatible per the diagram above. I used the diagram as a reference to solder the wires to the jack. 
**NOTE: You should NOT solder the DDE Clock and DDE Data lines. These are used to initialize the display and we will be doing so with an arduino.** The rest of the wires should be soldered as listed.

### IVAD Cables
The cables coming from the IVAD connector aren't all obviously colored. It would be helpful to tag the cables as you disconnect them. Here is a rough idea of the colors if you lose track.

* The large cables colored red green and blue contain two wires each. The black inner wire is that color's ground and the corresponding color is that colors input signal.

* The brown cables are H-Sync and V-Sync. I didn't notice any other identifiable markings so try not to lose track.

* The black wires are grounds.

* The yellow wires are listed as I2C wires on the IVAD pinout. These are used to power and turn the IVAD board on. Both wires need a steady 5v supplied to them. Bringing these wires to ground/floating will switch the IVAD board off.

* The grey cable is DDE data. This will be connected to the Arduino

* The purple cable is DDE clock. This will be connected to the Arduino

### Turning on the display
I decided to use an arduino to turn the display on during this first iteration.
1. Connect **DDE Clock to SCL**, **DDE Data to SDA** and **Ground to Ground** between the IVAD/Arduino
2. Connect the power adapter to the eMac
3. Connect the IVAD I2C wires to a 5v source. You will hear a buzz noise as the CRT turns on
4. Connect the raspberry pi to the newly created VGA jack

### But wait! Nothing is on my display!
Don't panic, there's a little bit more to do.
One of the projects ([see here](https://github.com/qbancoffee/emac_ivad_board_init/)) I based this off of figured out that the computer being used must be set to the correct frequency and resolution. To do so on the raspberry pi you must generate an EDID file and set the appropriate configurations. Fortunately user qbancoffee did this already and I have provided a copy of the edid file on this repository. I have confirmed that this works with the raspberry pi3 B+ model.

### Configuring Display Settings on Raspberry pi
1. Download the edid.dat file from this repository and place it in the /boot directory on the pi
2. Edit /boot/config.txt and add the following lines:

disable_overscan=0  
overscan_left=-200  
overscan_right=50  
overscan_top=50  
overscan_bottom=50  
hdmi_group=2  
hdmi_ignore_edid=0xa5000080  
hdmi_cvt=1152 864 80 1  
hdmi_edid_file=1  
hdmi_force_hotplug=1  
gpu_mem_256=128  
gpu_mem_512=256  
gpu_mem_1024=256  
overscan_scale=1  

3. Reboot the pi and raspberries should appear on the CRT

**More coming soon! Feel free to message me for any help/suggestions**








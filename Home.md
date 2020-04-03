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

# Taking apart the eMac
I followed the Motherboard Assembly removal process on ifixit (https://www.ifixit.com/Guide/eMac+Motherboard+Assembly+Replacement/104242) to start. The process was fairly straightforward, the hardest part was keeping track of all the screws. After completing the tutorial, I remove the motherboard from the framing and replaced it back onto the emac.

Motherboard Out
![eMac Motherboard Out](https://i.imgur.com/SENzVRhh.jpg)

This is the port that the CRT connects to
![eMac CRT Port](https://i.imgur.com/JbYRUAp.jpg)

I removed the connector from the CRT and labeled the cables. I will be soldering the leads onto a female VGA jack
![eMac CRT Cable](https://i.imgur.com/oN3wGv6.jpg)

Wiring Diagram for the CRT Cable
![Wiring Diagram for CRT Cable](https://upload.wikimedia.org/wikipedia/commons/0/0a/EMacVGA.png)

I'm currently waiting for some parts to come in to continue. In the meantime I'll be looking into how to initialize and control the CRT. Much of this has already been done by here (https://en.wikibooks.org/wiki/How_to_modify_an_eMac_to_use_as_an_external_monitor)






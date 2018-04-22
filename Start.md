Developers Guide

If you want to begin right at the beginning this is it. 
Otherwise move to the Assemblers Guide for a Quicker Set-Up Method.

1. Download DietPi
2. Burn to SD card (pre 32GB)
3. Change Dietpi.txt and config.txt file for WaveOS version
4. Your WaveOS SD Card is now ready
* If you're downloading a WaveOS image, this is basically all that it is.
It's just been re-compressed afterwards for faster upload/download

Assemblers Guide

Ensure you have all the parts on the parts list & a working internet connections:
1. Download the WaveOS SD Card Image. Making sure you select the version which matches your internet gateway
2. Burn to the SD Card & insert into the Wave Device (Raspberry Pi 3+)
3. With the Device connected to the internet (via ethernet) boot up/ power-on the device. 
4. After the boot up sequence has completed a Wi-Fi Hotspot will broadcast (SSID: Wave, Wave-Hotspot etc/ default password: makeitwave)
5. Connect to the Hotspot and enter the browser will redirect to the 'Installation Page'
6. It's worth grabbing the UID of the device at this stage, which should be written on the box
7. For retail customers/ shops etc - it's worth completing the installation guide below during assembly (in-house) for instant plug and play for the in-house installer(s) and/ or to make it easier for customers to buy units off the shelf and plug & play themselves when they return to their home/ small business. A typical shop inventory would look something like this:

Quantity   Product Description      Version    Model/Type
 2        Wave Unit(s) (RPI3)       0.0.4     10.0.0.1 - No Operating Mode Configured
 2        Wave Unit(s) (RPI3)       0.0.4     192.168.1.1 - No Operating Mode Configured
 6        Wave Unit(s) (RPI3)       0.0.4     10.0.0.1 - Hotspot Mode!
 5        Wave Unit(s) (RPI3)       0.0.4     192.168.1.1 - Hotspot Mode
 10       Wave Unit(s) (RPI3)       0.0.1     Extender Mode (no Static IP required)

* remote access/ support will be avaliable from initial connection to the internet (the stage where the Hotspot begins broadcasting) - contact our London Office: +442031377118 or email ccu@scottishbay.info if you get stuck!

Installation Guide

1. When the Device is connected to the internet, powered up and you have connected via Wi-Fi the web-browser should re-direct you to the "Installation Page'. 
  - If for any reason this fails, type the UID of the device into your web-browser (it'll be written on the box e.g. if it's 0000099887766 the enter http://0000099887766/ into the web-browser 
  - Or the default IP which is your subnet ending in .10 e.g. 192.168.1.10 or 10.0.0.10
2. On the Installation Page you will be presented with options asking which mode you wish to operate in: 
  - Mode 1: Wave Hotspot
  - Mode 2: Wave Extender (HDMI connection to display required to proceed) 
  - Mode 3: Wave Server (possibly)
3. When you select the operation mode, the Device will begin completing the installation. 
  - Depending on your internet speed this process can take up to an hour, so it's worth grabbing a coffee
  - The Device will re-boot a few times during this final-installation process
4. Once the Device has been configured for the mode of operation 

User Guide (Hotspot Mode)

1. Presuming your device has been set to operate as a Hotspot, you will be able to access the Hotspot with the default password (makeitwave) - and if we've gotten around to making a Client Portal, you'll need to enter the default username: wave
2. In Hotspot mode the Hostname is Wave. Which means typing 'wave' into the web-browser of any connected device will bring up the menu. Again, if we've gotten around to it, there may be a requirement to enter a default username and password in order to access the menu (like with any Hotspot Router). Each App may also offer access control, which will have the default user/pass combo. Once accessed, there will be options to change these credentials. 
3. The basic Hotspot will offer faster internet access as well as a range of other premium apps (which will be accessible for 90 days free of charge). To begin your free 90 trial of the premium apps, you'll need to enter an email address so that we contact you during your trial for a check-in and at the end to offer you the paid subscription. 

* remote access/ support will be avaliable from initial connection to the internet (the stage where the Hotspot begins broadcasting) - contact our London Office: +442031377118 or email ccu@scottishbay.info if you get stuck!

User Guide (Hotspot Mode)

1. Presuming your device has been set to operate as an Extender, your device will connect to the nearest Wave Hotspot automatically and display the Hotspots menu on the display which the Extender has been connected to. 
2. To access display mirroring (required in order to control the Extender), you will need to type 'Wave' into your browser and navigate to the Menu Option Smart Controls>'Display Mirroring', then add the display. 
 - To add the display you wish to control (via the extender) to your Wave Smart Control Menu, you will first need to switch your Smart Control Menu to Settings Mode. Here is where you'll be able to add and customise the Icon for the display, label it e.g. Living-Room-TV - then enter the link to the extender (which is the Hostname /UID of the extenders internal process e.g. 0000099887766 - which should be written on the box it came in). After the extender hostname has been entered, you'll need to follow with the word /guacamole/ e.g. http://0000099887766/guacamole/)
3. Now when you go to http://wave/ and navigate to SmartControl>Display1 you will see what's on Display1 displayed on your mobile/ remote device. Every action you make on your screen will be executed on Display1. The number of displays are unlimited. 

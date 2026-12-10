# SNACBox
Simple Network Access Control Box (SNACBox) is a home gateway that provides child-safe internet access, protects devices, and restricts access based on the user's devices. SNACBox aims to help parents and guardians create a child-safe internet experience.

Check out my website [Web Rated](https://www.web-rated.ie) for more information.

![Device Access](screenshots/SNACBox-DeviceAccess-ScreenShot.png)

![ADGuardHome Dashboard](screenshots/SNACBox-ADGuardHome-ScreenShot.png)

# Open Source Components
<h3>OpenWRT</h3> - https://openwrt.org/<br>
    The OpenWrt Project is a Linux operating system for embedded devices that is used to build a router. <br>
<h3>AdguardHome</h3> - https://github.com/AdguardTeam/AdGuardHome<br>
    Free and open-source, powerful network-wide ads & trackers blocking DNS server.<br>
<h3>Docker</h3> - https://www.docker.com/community/open-source/<br>
    Docker is built for developers, by developers. It enables team collaboration, efficient packaging, and scalable distribution of open-source projects, with a focus on trust and security.<br>
<h3>e2Guardian</h3> - https://github.com/e2guardian/e2guardian<br>
    e2guardian is a content-filtering proxy that can work in explicit and transparent proxy mode or as an ICAP server.<br>
<h3>Unbound</h3> - https://www.nlnetlabs.nl/projects/unbound/about/<br>
    Unbound is a validating, recursive, caching DNS resolver.<br>
<h3>PHP</h3> - https://www.php.net/<br>
    A popular general-purpose scripting language, especially suited to web development. Fast, flexible and pragmatic, PHP powers everything from your blog to the most popular websites in the world.<br>

# Functionality
![SNACBox Design](screenshots/SNACBox-Traffic.png)

# How to Configure SNACBox

## New OpenWRT Setup

[Compatible Hardware](hardware.md)

<h2>Hardware Specifications</h2>
<h3>Min</h3>
CPU: 1GHz 64bit Dual Core Arm Cortex-A53<br>
RAM: 1GB<br>
SSD: 2GB SD Card<br>
1 x Gigabit Ethernet Port<br>
1 x USB A Gigabit Ethernet Dongle<br>
<h3>Recomended</h3>
CPU: 1.5GHz 64bit Quad Core Arm Cortex-A72<br>
RAM: 2GB<br>
SSD: 8GB eMMC<br>
2 x Gigabit Ethernet Port<br>

<h2>Openwrt 25.12+ Supported Firmware</h2>

[FriendlyArm NanoPi R3S](https://github.com/AKrawczyk/SNACBox/releases/download/1.0.0.0/openwrt-25.12.6-nanopi-r3s-resize-ext4-sysupgrade.img) - (Reboot before using.)

[Waveshare Dual Gigabit CM4 Board](https://github.com/AKrawczyk/SNACBox/releases/download/1.0.0.0/openwrt-25.12.6-waveshare-dual-gig-board-rpi-cm4-resize-ext4-factory.img)

[Waveshare USB Gigabit Eth Hat for Pi 4B](https://github.com/AKrawczyk/SNACBox/releases/download/1.0.0.0/openwrt-25.12.6-waveshare-usb-gig-hat-rpi-4-resize-ext4-factory.img)

Click and download the firmware<br>

<h2>Flash SD Card</h2>
Get an SD card (minimum 16 GB) <br>
Download and install Raspberry Pi Imager https://www.raspberrypi.com/software/<br>
Insert the SD card into a computer or adapter<br>
Run Raspberry Pi Imager<br>
<img src="screenshots/RPI-Imager-01.png" alt="Raspberry Pi Imager Step 1" width="400" height="200"/><br>
Click "Select Hardware"
<img src="screenshots/RPI-Imager-02.png" alt="Raspberry Pi Imager Step 2" width="400" height="200"/><br>
Choose Hardware
<img src="screenshots/RPI-Imager-03.png" alt="Raspberry Pi Imager Step 3" width="400" height="200"/><br>
Click "Select OS"
<img src="screenshots/RPI-Imager-04.png" alt="Raspberry Pi Imager Step 4" width="400" height="200"/><br>
Choose "Custom Image"
<img src="screenshots/RPI-Imager-05.png" alt="Raspberry Pi Imager Step 5" width="400" height="200"/><br>
Click "Select Storage"
<img src="screenshots/RPI-Imager-06.png" alt="Raspberry Pi Imager Step 6" width="400" height="200"/><br>
Choose SD Card
<img src="screenshots/RPI-Imager-07.png" alt="Raspberry Pi Imager Step 7" width="400" height="200"/><br>
Click "No" to customise the OS
<img src="screenshots/RPI-Imager-08.png" alt="Raspberry Pi Imager Step 8" width="400" height="200"/><br>
Click "Complete"
<img src="screenshots/RPI-Imager-09.png" alt="Raspberry Pi Imager Step 9" width="400" height="200"/><br>
The SD card is now almost ready for use in the device. < br>
Make sure your device is not connected to a network or power
<h2>Boot OpenWRT 25.12+</h2>
Insert the SD card into the device. < br>
Power on or boot the device. < br>
Connect the LAN port directly to a computer; the device will provide the computer with a new DHCP address. < br>
Open a web browser on the computer and enter http://192.168.1.1 to access OpenWRT<br>
Configure OpenWRT Password<br>
SSH to root@192.168.1.1

```bash
ssh root@192.168.1.1
```

Connect the WAN port to the internet.<br>

<h2>SNACBox Installation</h2>
The SNACBox APK package is built for OpenWRT 25.12+.<br>
This package create SNACBox using a clean, fresh OpenWRT install.<br>
It is not recommended to run this package on an existing OpenWRT installation, as it will overwrite firewall, network and AdGuardHome configurations.<br>
Test the network first:

```bash
nslookup downloads.openwrt.org
apk update
apk add wget-ssl ca-bundle ca-certificates
```

Download the package:

```bash
wget --no-check-certificate https://github.com/AKrawczyk/SNACBox/raw/refs/heads/main/software/luci-app-snacbox-1.1.0-r1.apk
```

Install SNACBox package and reboot

```bash
apk add --allow-untrusted luci-app-snacbox-1.1.0-r1.apk
reboot
clear
```

After the box reboots, log in to https://192.168.12.1 and ssh root@192.168.12.1 to verify and complete the configuration.<br>
The SNACBox is almost ready to be installed on a Home Network Router and provide safe internet.<br>
Before using the SNACBox, make sure you set the system password.<br>
<h2>Set and Configure System Password</h2>
1. Go to 'System' -> 'Administration' -> 'Router Password'
<br>2. Enter a new password
<br>3. Press 'Save'
<br>4. Goto 'Webguard' -> 'AdGuardHome' -> 'Configuration'
<br>5. Press 'Enable Plugin'<br>
<br>SNACBox is ready to be set up for use on a home network.

# Set up SNACBox on Home Network Router
Note: This setup currently requires simple IT skills.<br>
<h2>Step 1</h2>
Connect SNACBox WAN port to Home Router<br>
<img src="screenshots/SNACBox-Conectivity.png" alt="SNACBox Connectivity" width="250" height="375"/>
1. Power on the SNACBox
<br>2. Connect one of the Home Router's network ports to the SNACBox WAN port
<br>3. Connect the SNACBox LAN port to the USB Network Dongle's network port
<br>4. Connect the USB Network Dongle's USB port to Laptop/Tablet/Smart Phone usb port
<br>5. Browse to https://192.168.12.1
<br>6. Login to SNACBox, User = root, Password = xxxxxx
<br>
<h3>Configure Static WAN IP</h3>
Go to Webguard -> Web Access -> 'Configuration'
<br>Click the button 'Perform WAN Static IP Setup'
<br>
<h3>Setup Admin USB Network Dongle</h3>
Go to Webguard -> Web Access -> 'Device Access'
<br>Now set the Rating to '18-Rated' for the admin USB network dongle<br>

![Screenshot](screenshots/SNACBox-DeviceAccess-ScreenShot.png)

<h3>Enable SNACBox on Home Router</h3>
1. Disconnect the USB Network Dongle from Laptop/Tablet/Smart Phone
<br>2. Disconnect the SNACBox LAN port from the USB Network Dongle
<br>
<br><strong>3. Log in to the home router and disable DHCP</strong>
<br>Note: Consult the Home Router supplier's web page for information on how to do this.
<br>Note: DNS configuration may be necessary if the Home Router is set to secure DNS.
<br>
<br>4. Connect the SNACBox LAN port to the Home Router Network port.
<h2>Step 2</h2>
Set up admin devices<br>
Connect at least two wireless devices (Computer, Tablet, Smart Phone) to Home WiFi<br>
If you're using a mobile device (iOS, macOS, or Android) make sure to configure the WiFi connection's Private Wi-Fi Address to 'Fixed'<br>

<img src="screenshots/Apple-MAC-Rand.jpeg" alt="Apple MAC Random" width="200" height="500"/><br>
<img src="screenshots/Apple-MAC-Fixed.jpeg" alt="Apple MAC Fixed" width="200" height="200"/>

Note: These devices will automatically be enrolled into the 'No Access' rating. < br>
<br>
1. Open a web browser and go to http://192.168.12.1<br>
2. Login to SNACBox, User = root, Password = xxxxxx
3. Now set the Rating to '18-Rated' for both admin devices<br>

![Screenshot](screenshots/SNACBox-DeviceAccess-ScreenShot.png)

4. Once the admin devices have been enabled, proceed to step 3 to enable security and set the time.
<h2>Step 3</h2>
<h3>Enable SNACBox security</h3>
Goto Webguard -> Web Access -> 'Configuration'<br>
Tick 'Enable Enhanced Security'<br>
<strong>Note:</strong> Only needed if you wish to completley lock down all new device network access and addition access to the internet. If not ticked G-Rated web access will be available along with full internet access. G-Rated web access can be bypassed on the local device unless the device has been enrolled, while full internet aceess still remains.
<h3>Set Time</h3>
Click on 'System -> System'<br>
Find the 'Timezone' dropdown list<br>
Select the correct timezone<br>

<h2>Device Setup</h2>
Now everything should be set up, and all devices connected to the Home WiFi should be appearing in the 'Device Access' web interface. All devices will automatically be enrolled on the 'No Access' rating. < br> < br>
1. Enable devices on the home network < br>
2. https://192.168.12.1 -> Web Guard -> Web Access -> Device Access<br>
3. All devices trying to access the Home WiFi will have a 'No Access' rating automatically applied to them, but will have a 'Captive Portal' webpage appear showing their IP address.<br>

<img src="screenshots/No-Access-Captive-Portal.jpeg" alt="Captive Portal" width="200" height="500"/><br>

4. Now find that device on the list of devices in 'Device Access' and assign it the necessary access rights (G, PG, 12, 15, 16 or 18).<br>
    The PDF contains detailed information regarding age rated filter configuration <a href="SNACBox%20Age%20Rated%20Filters.pdf">SNACBox Age Rated Filters.pdf</a>

![Device Access](screenshots/SNACBox-DeviceAccess-ScreenShot.png)

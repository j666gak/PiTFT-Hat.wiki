![](http://gd1.alicdn.com/imgextra/i1/13118880/TB2aGnmcVXXXXcdXXXXXXXXXXXX_!!13118880.png)

# Requirements
* Screen (hardware) as pictured above
* Raspberry Pi Model B/2 Model B
* latest version of Raspbian ([Link](https://www.raspberrypi.org/downloads/raspbian/))

# Procedure
## **Step 1 -** Enablement of I2C/SPI Interfaces and TFT at Boot<p>
**Run command** `sudo nano /boot/config.txt`
<p>
Ensure the following settings are un-commented and match as below<p>
`dtparam=i2c_arm=on`<p>
`spi=on`
<p>
Add the following line in to the file
<p>
`dtoverlay=pitft28-resistive,rotate=270,speed=48000000,fps=30`
<p>
**Note:** Rotate can be set to any of the following values 0,90,180,270,360
<p>
<p>
## **Step 2 -** Configure so debugging is displayed on TFT
**Run command** `sudo nano /boot/cmdline.txt`
<p>
Add the following code BEFORE the "rootwait"
<p>
`fbcon=map:10 fbcon=font:VGA8x8`
<p>
<p>
## **Step 3 -** Reboot RPi
**Run command** `sudo reboot`
<p>
<p>
## **Step 4 -** Set output to be displayed on TFT
<p>
**Run command** `sudo cp /usr/share/X11/xorg.conf.d/99–fbturbo.conf ~`<p>
**Run command** `sudo nano ~/.profile`<p>
Add new line`export FRAMEBUFFER=/dev/fb1`
<p>
<p>
## **Step 5 -** Creating device profile
**Run command** `sudo nano 99-pitft.conf` <p>
Replace values with the settings below
<p>
`Section "Device"` <p>
`Identifier "PiTFT"` <p>
`Driver "fbdev"` <p>
`Option-"fbdev" "/dev/FB1"` <p>
`EndSection`
<p>
<p>
## **Step 6 -** Set to automatically run the GUI
**Run command** `sudo raspi-config` <p>
<p>
**Select** `the Enable the Boot to Desktop / Scratch`
<p>**then select**<p>
`Desktop AS log in the User 'PI' AT at The Graphical Desktop `
<p>
<p>
## **Step 7 -** Reboot RPi
**Run command** `sudo reboot`
<p>
<p>
# **Sources** 
http://ukonline2000.com/?p=912
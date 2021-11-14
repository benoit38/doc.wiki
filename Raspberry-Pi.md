# Network
## Ethernet setup:
edit /etc/dhcpcd.conf

## wlan setup:
raspi-config/localization/wifi country=france
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

network={
    ssid="testing"
    psk="testingPassword"
}

wpa_cli -i wlan0 reconfigure (doesn't work?)

https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

# pi zero:
## initial setup
 as an ethernet gadget (OTG on microusb plug, not power plug):config.txtcmdline.txtssh as an empty file (without extension)
https://learn.adafruit.com/turning-your-raspberry-pi-zero-into-a-usb-gadget/ethernet-gadgetCheck in device manager:
!! windows sees it as a serial port (COMx). Right-click on it to update driver and give a disk driver as RNDIS (.inf downloaded from internet since windows 10 doesn't seem to have it? microsoft as manufacturer / network adapter as device type but empty in my case!?
ping raspberrypi.local
ssh raspberrypi.local (using putty)

If nothing works, connect the HDMI console!
## node installation
get latest node version for armv6:
pizero nodejs: https://hassancorrigan.com/blog/install-nodejs-on-a-raspberry-pi-zero/

# Usage
Since the configuration aims to be minimal many things are done through the terminal.

- [Startup, shutdown etc](#startup-shutdown-etc)
- [Changing audio device](#changing-audio-device)
- [Wifi](#connecting-to-wifi)
- [Bluetooth](#connecting-to-a-bluetooth-device)
- [Android](#connecting-an-android-device-via-usb)
- [Brightness](#brightness)


## Startup, shutdown etc.
Upon booting you enter a tty. Login with username and password. Then start Hyprland with `hyprland`. To exit back to the tty use Super Shift Escape.

In order to shutdown the computer open a terminal and do `shutdown now`.

## Changing audio device
Click on the audio section in the bar. A terminal will open, showing the available sinks (outputs) and sources (inputs). Do `wpctl set-default id` where the `id` is the one of the device you want.

## Connecting to Wifi
Open a terminal and do `nmcli radio wifi on` to enable wifi. Then list available networks with
```
nmcli dev wifi list
```
Read off the `network-ssid` of your network and then connect to it with
```
sudo nmcli --ask dev wifi connect network-ssid
```
You'll be prompted to enter the wifi password. Enter it, hit enter, and you should now be connected.

You can see all your saved networks with
```
nmcli con show
```

## Connecting to a bluetooth device
Open a terminal and do `bluetoothctl`. Then do
```
power on
scan on
```
to turn on bluetooth and scan for devices. Now devices will appear, showing hex addresses. When you've spotted yours you can turn off the scan with `scan off`. Next pair your device with
```
pair hexaddress
```
If a device is paired find it with `devices`. Connect to it with
```
connect hexaddress
```

## Connecting an Android device via usb
Plug in the phone, have the screen unlocked. Do
```
simple-mtpfs mountpoint
```
where `mountpoint` is the directory you want your phone to get mounted to. On the phone screen it will ask for permission. Click allow. The mount will fail. Do it again, this time it will work since the phone now has given permission.

To unmount do
```
fusermount -u mountpoint
```

## Brightness
If you have brightness control keys those should work. Otherwise you can increase the backlight brightness with
```
brightnessctl set 10%+
```
and analogously for decreasing it.
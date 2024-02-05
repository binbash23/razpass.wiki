# Download the image and install it on the sdcard

* set hostname to razpass
* enable ssh server

# Prepare WIFI network

Create /etc/NetworkManager/system-connections/Hotspot.nmconnection 
```
nmcli device wifi hotspot ifname wlan0 ssid razpass password PASSWORD
nmcli connection modify Hotspot connection.autoconnect true
```

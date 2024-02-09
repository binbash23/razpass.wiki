# Download the image and install it on the sdcard

Set hostname to razpass
```
hostname razpass
```

Clear /etc/motd
```
echo > /etc/motd
```

Enable ssh server
```
systemctl enable ssh
```

# Prepare WIFI Hotspot network

Create /etc/NetworkManager/system-connections/Hotspot.nmconnection 
```
nmcli device wifi hotspot ifname wlan0 ssid razpass password PASSWORD
nmcli connection modify Hotspot connection.autoconnect true
```

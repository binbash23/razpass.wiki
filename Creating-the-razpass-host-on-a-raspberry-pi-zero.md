# Download the image and install it on the sdcard

* set hostname to razpass
* enable ssh server

# Prepare WIFI network

* create /etc/NetworkManager/system-connections/razpass.nmconnection 
* nmcli connection modify razpass connection.autoconnect true
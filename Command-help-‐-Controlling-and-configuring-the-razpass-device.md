# Useful commands
When you are logged into the razpass device (in the pshell), you can execute some useful commands to control the razpass linux system.
# !addconnection
With !addconnection you can announce a wifi network to the razpass. Razpass will then log into this network prior to starting the razpass Hotspot wifi network.
```
[razpass] pshell> !addconnection <SSID>
```
Example:
```
[razpass] pshell> !addconnection 'Fritz Box 7299'
```
Note that you have to use single ticks or double ticks if your wifi SSID contains spaces.
# !deleteconnection
With !deleteconnection you can remove a wifi connection from the razpasss device
```
[razpass] pshell> !deleteconnection <SSID>
```
Example:
```
[razpass] pshell> !deleteconnection 'Fritz Box 7299'
```
Note that you have to use single ticks or double ticks if your wifi SSID contains spaces.
# !halt
With !halt you stop the razpass device. It will shutdown.
```
[razpass] pshell> !halt
```

# !razpass_update
With this command you can update the raszpass scripts from github to the latest version.
```
[razpass] pshell> !razpass_update
```

# !passwd
With !passwd command you can change the password of the "p" user of your razpass device.
```
[razpass] pshell> !passwd
```

# !reboot
With !reboot you restart the razpass device. It will shutdown and start up again.
```
[razpass] pshell> !reboot
```

# !scanwifi
With !scanwifi you scan the environment for other wifi networks and show them up.
```
[razpass] pshell> !scanwifi
```

# !showconnections
With !showconnections you show all configured network devices of the razpass.
```
[razpass] pshell> !showconnections
```

# !sudo passwd
With this command you can change the password of the "root" user of your razpass device.
```
[razpass] pshell> !sudo passwd
```
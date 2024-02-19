# Useful commands
When you are logged into the razpass device, you can execute some useful commands from the p prompt
# !addconnection
With !addconnection you can announce a wifi network to the razpass. Razpass will then log into this network prior to starting the razpass Hotspot wifi network.
```
[razpass] pshell> !addconnection <SSID>
```

# !deleteconnection
With !deleteconnection you can remove a wifi connection from the razpasss device
```
[razpass] pshell> !deleteconnection <SSID>
```
# !halt
With !halt you stop the razpass device. It will shutdown.
```
[razpass] pshell> !halt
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


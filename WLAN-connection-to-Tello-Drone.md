# nmcli

```shell
# determine WLAN interface
$ nmcli d

# list access points
$ nmcli d wifi list

# connect to Tello Drone access point
$ nmcli d wifi connect TELLO-??????
```

# macOS

```shell
# get service status and WLAN interface
$ networksetup -listnetworkserviceorder

# connect to Tello Drone access point
$ networksetup -setairportnetwork en0 TELLO-??????
```
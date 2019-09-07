## etc/main
Configuration file is plain text file.
The syntax of the `etc/main` is as follows: each line is in based on simple name (parameter key) and value pairs form `name="value"`.

### Wi-Fi operation mode
`wifi="2"`
* 0 - Off
* 1 - Station mode (client)
* 2 - AP mode (access point)
* 3 - Using the combined Station + AP mode, the same wireless channel will be used for both
### Wireless network in station mode
`ssid="LocalNetwork"`
* identifier (name) which network to join

`passwd="Password"`
* password to network
### IP address for station mode
`dhcp="1"`
* 1 - Dynamically obtained through DHCP
* 0 - DHCP disabled
### When disabling DHCP (using a static IP instead) enter your network parameters to
`ipaddr="192.168.1.4"`

`netmask="255.255.255.0"`

`gateway="192.168.1.1"`

`dns="192.168.1.1"`
### Wireless and network settings for AP mode (similar to that described)
`ap_ssid="SmartPower2"`

`ap_passwd="12345678`

`ap_ipaddr="192.168.4.1"`

### Output voltage
`voltage="5.0"`
* Should be between 4.0 and 6.0 volts, or 11.0 and 13.0 volts
### Output power state when input DC connected
`bootpwr="0"`
* 0 - off
* 1 - on
* 2 - last state as before input DC lost

### Your time zone
`time_zone="3"`
* UTC offset -12...+12 in hours

### Wireless transmitter power
`twp="82"`
* from 0 to 82 (100%)

### NTP pool or local network time server
`ntp_pool="pool.ntp.org"`
* use dns name or ip address

### Sync interval for NTP client
`ntp_sync="3600"`
* in seconds, between tries, if equal to zero - disabled 

### Interval between storing current (obtained via NTP) time to flash memory
`time_backup="3600"`
* in seconds, if equal to zero - disabled 

### Save total consumption to flash memory
`store_wh="0"`
* 1 - enabled
* 0 - disabled

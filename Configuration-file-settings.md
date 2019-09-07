Configuration file is plain text file.
The syntax of the `etc/main` is as follows: each line is in based on simple name and value pairs form `parameter="value"`.
## wifi
WiFi mode, 0 - off, 1 - station mode, 2 - softap mode, 3 - combine station and softap mode. 
default: 2
### ssid
Wi-Fi AP name for station mode.
default: MyNetwork
### passwd
Wi-Fi password for station mode.
default: SomePassword
### dhcp
1 - Use DHCP for station mode, 0 - DHCP off.
default: 1
### ipaddr, netmask, gateway, dns
Network settings for station mode (used if DHCP off).
### ap_ssid, ap_passwd, ap_ipaddr
Network settings for ap mode.
### voltage
Output voltage
### bootpwr
Output power state on start 0 - off, 1 - on, 2 - last state.
### login, password
Not used yet
### time_zone
Your time zone -12...+12 hours.
### twp
Wi-Fi power 0 - 82 (100%).
default: 82
### ntp_sync
Interval between time syncs in seconds.
default: 3600 seconds
### ntp_pool
NTP pool or time server dns/ip.
default: pool.ntp.org
### time_backup
Interval between saving clock to flash in seconds.
default: 3600

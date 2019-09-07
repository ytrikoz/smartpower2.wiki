## Manage the wireless network connections.

### Station mode:
`set wifi 1`

`set ssid LocalNetwork`

`set passwd Password`

`set dhcp 1`

`config apply`

### Access point mode:
`set wifi 2`

`set ap_ssid SmartPower2`

`set ap_passwd 12345678`

`set ap_ipaddr 192.168.4.1`

`config apply`

### Combined STA and AP mode:
`set wifi 3`

`set ssid LocalNetwork`

`set passwd Password`

`set dhcp 1`

`set ap_ssid SmartPower2`

`set ap_passwd 12345678`

`set ap_ipaddr 192.168.4.1`

`config apply`

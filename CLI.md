## CLI
### Serial or Telnet connection with terminal
To start cli you should send `Line Feed`, usually to do this press `ENTER`. The cli command prompt should appear on the screen , when done to exit from cli press `ESC` twice.
###  Commands: 
 - **help**
to list available commands, they are: `print`, `rm`, `show`, `set`, `get`, `system`
- **print** *file*
to print contents of the file, for example: `print /cfg/settings.ini`
- **rm** *file*
to delete file 
 - **show** *item*
where item is `ip`, `clients`, `network`, `info`, `config`, `status`, `uptime`
 - **set** *parameter* *value* 
to change configuration parameter with name `wifi` to `1` , your should type `set wifi 1`
 - **get** *parameter*
prints config parameter value
- **system** *action* *[parameter]* 
`save` with parameter `config`, will store your runtime config to flash memory. 
`load` with parameter `config`, to reload early stored config 
`reset` with parameter `config`, to reset the config with "factory defaults"
`restart` to restart device with optional parameter delay in seconds. 
- **power** with value `on` and `off`, switches output power, without param - display power state.

### Syntax
`config [action]`

### action
* `print` - print run-time config to console
* `save` - save run-time config into persistence memory (on-board flash memory)
* `load` - load config from flash (it's will overwrite all unsaved settings)
* `reset` - reset your run-time config settings to the "factory defaults"
* `apply` - save and then restart your device to apply new configuration. Equivalent to the commands `config save`and `system restart`

if no action provided default action is `print`
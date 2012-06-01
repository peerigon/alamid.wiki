alamid has hierarchical configuration-handling for maximum flexibility. 

## Examples

 * ```alamid --port 1234``` : load default-config but overwrite port
 * ```alamid --config /your/path/to/config.json``` : load your own config json
 * ```alamid --config /your/path/to/config.json --port 1234``` : load your own config.json but overwrite the port 

## Different configuration possibilities
You can pass configuration via three different ways: 

- Command-Line-Arguments passed to alamid-start
- ENV-variable set before alamid-start 
- Your own config-file specified as **config** 

## Loading your own config-file 

1. ```alamid --config /your/path/to/config.json```
2. or set **config** as *ENV-var* and simply start alamid 

If you don't pass a config-file alamid looks for it at **APP-FOLDER/config.json**, if there is no config.json, the defaults will be loaded. 

## Hierarchy priority 
You can also combine your own config-file and specific config-attributes set via ARGV or ENV. 
alamid overwrittes those settings according to the following order:

1. ARGV-arguments
2. ENV-vars
3. specified config-file 



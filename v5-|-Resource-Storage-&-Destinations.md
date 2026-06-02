In v5, any resource such as recipes is loaded from user configured destinations.

The configuration of destinations is done within the `/customcrafting/config/resources/resources.conf` file.
> [!note]
> `.conf` files in CustomCrafting use the HOCON format.  
> VSCode and IntelliJ provide an extension for the HOCON format.  
> Alternatively, HOCON is fully compatible with the JSON and JSON5 format.
> 

CustomCrafting comes with a default `resources.conf` file that is configured to:
* load the default recipes from the `customcrafting/resources/default` directory. 
* load custom user created recipes from the `customcrafting/resources/custom` directory.

Any resource loaded from destinations are in the `customcrafting` namespace, the directory, and subdirectory are used to group them instead.

# Destinations
There are currently two types:
* `directory` - Loads resources from a local directory
* `sql` - loads resources from a specified SQL database

### Filters
Each destination can filter the resources it includes. This is used when a resource is saved.

## Directory
`path` = The path to the directory. It can be absolute or relative to `customcrafting/resources` directory.


# Structure

This article is to review the manner in which Mongolar is setup.

## Boot

All the configurations are in YAML format.

### Server
When Mongolar boots it will attempt to load an environement variable to find the
server configuration.  If the environment variable is not set it will default to
/etc/mongolar
The file name is mongolar.yaml

The server config has 3 settings.
Port - The port Mongolar should listen on
SitesDirectory - Where configurations for sites should be located
LogDirectory - Where all logs should be set

### Sites
If the server successfully boots it will then attempt to load all the Site
configurations.

A Site configuration has too many settings to list, but you can view the built 
in fields [here](https://github.com/mongolar/mongolar/blob/master/configs/siteconfigs.go#L26).

You can also add as many custom settings as you wish to retrieve any custom 
controllers you write for Mongolar.  These settings will be available for
marshalling when needed.

### Controllers Map

Mongolar will also build a controller map based on the values you provide 
in the mongolar.go file prior to compiling the program.




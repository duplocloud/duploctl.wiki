Duplo cli subcommand to manage services. 

## Usage

using the `duploctl` command line tool, you can manage services with actions:

```sh
duploctl service <action>
```

## Actions 

### list

List all services in the current subscription.

```sh
duploctl service list
```

### find

Find a service by name.

```sh
duploctl service find <service-name>
```

### update_image  

Update the image of a service.

```sh
duploctl service update_image <service-name> <image-name>
```

### restart  

Restart a service.

```sh
duploctl service restart <service-name>
```
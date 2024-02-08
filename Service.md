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

### bulk_update_image  

Bulk update the image of a services.

```sh
duploctl service bulk_update_image -S <service-name-1> <image-name-1> -S <service-name-2> <image-name-2>
```

### restart  

Restart a service.

```sh
duploctl service restart <service-name>
```

### Stop  

Stop a service.

```sh
duploctl service stop <service-name>
```

### Start  

Start a service.

```sh
duploctl service start <service-name>
```
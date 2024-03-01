Welcome to the py-client wiki!

## Usage 

The basic usage of the client is to create a client object, and then call methods on it.  For example:

```sh
duploctl <service> <action> <parameters>
```

## Configuration

### Global Settings  

The DuploCloud python client will reference these environment variables:  

| Variable | Arg | Description |
| -------- | --- | ----------- |
| DUPLO_HOST | -h | DuploCloud hostname |
| DUPLO_TOKEN | -t | DuploCloud access token |
| DUPLO_TENANT | -n | DuploCloud tenant name |
| DUPLO_HOME | --home-dir | DuploCloud home directory |
| DUPLO_CACHE | --cache-dir | DuploCloud cache directory |
| DUPLO_CONFIG | --config-file | DuploCloud config file |

### Configuration File

The configuration file contains all the settings and a list of contexts to choose from. This where any user specific settings are stored. The default location is `~/.duplo/config`. See the global settings above for the environment variable to change the location.  

```yaml
current-context: myportal
config:
  browser: firefox
contexts:
- name: myportal
  host: https://myportal.duplocloud.net
  token: abc123
- name: interactive-admin
  host: https://myportal.duplocloud.net
  interactive: true
  admin: true
```

### Output

Select Python Formatter for output

default: json

```
duploctl service list -o yaml
```

### Query

JMESPath query for filtering and reformatting the response

```
duploctl lambda list -q "[].FunctionName" -o yaml
duploctl lambda list -q "[].[FunctionName, Handler, PackageType.Value]"
duploctl service list -q "[].[Name, Template.Containers[0].Image]"
```

## Services  

- [Service](Service)
- [Lambda](Lambda)
- [Tenant](Tenant)
- [User](User)
- [Autoscaling Group](Autoscaling)
- [ConfigMap](ConfigMap)
- [CronJob](CronJob)
- [Host](Host)
- [Ingress](Ingress)
- [Jit](Jit)
- [Secret](Secret)
- [System](System)
- [Version](Version)

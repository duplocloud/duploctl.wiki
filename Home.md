Welcome to the py-client wiki!

## Usage 

The basic usage of the client is to create a client object, and then call methods on it.  For example:

```sh
duploctl <service> <action> <parameters>
```

## Parameters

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

## Environment Variables

The DuploCloud python client will reference these environment variables:
```
DUPLO_HOST: https://<hostname>.duplocloud.net
DUPLO_TOKEN: <DuploCloud access token>
DUPLO_TENANT: <DuploCloud tenant name>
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

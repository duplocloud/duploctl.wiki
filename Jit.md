# Duplo Jit

Just in time access for AWS. This will use Duplo credentials to ask a certain Duplo portal for temporary AWS credentials. These credentials will be valid for a certain amount of time and will be used to access AWS resources.

## Usage

using the `duploctl` command line tool, you can manage services with actions:

```sh
duploctl jit <action>
```

## Actions 

### session  

Provides a full sts session with credentials and region.

```sh
duploctl jit session
```

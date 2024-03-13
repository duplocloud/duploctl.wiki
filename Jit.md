# Duplo Jit

Just in time access for AWS. This will use Duplo credentials to ask a certain Duplo portal for temporary AWS credentials. These credentials will be valid for a certain amount of time and will be used to access AWS resources.

## Usage

using the `duploctl` command line tool, you can manage services with actions:

```sh
duploctl jit <action>
```

## Actions 

### aws  

Provides a full sts session with credentials and region. The default return is a valid exec credential for the AWS CLI. 

```sh
duploctl jit aws
```

Here is an example for using the duploctl jit for aws in an AWS CLI config file. 

```toml
[profile myportal]
region=us-west-2
output=json
credential_process=duploctl jit aws --host https://myportal.duplocloud.net --token mytoken
```

Here is an example using a query and env output to create some just in time aws credentials. 

```sh
duploctl jit aws -o env -q '{AWS_ACCESS_KEY_ID: AccessKeyId, AWS_SECRET_ACCESS_KEY: SecretAccessKey, AWS_SESSION_TOKEN: SessionToken, AWS_REGION: Region}'
```

A one liner to export those credentials as environment variables. 
```sh
for i in `duploctl jit aws -q '{AWS_ACCESS_KEY_ID: AccessKeyId, AWS_SECRET_ACCESS_KEY: SecretAccessKey, AWS_SESSION_TOKEN: SessionToken, AWS_REGION: Region}' -o env`; do export $i; done
```

### k8s

Provides a full k8s config file with credentials and context. The default return is a valid kubectl exec credential which is used by kubectl in a `KUBECONFIG` file. 

```sh
duploctl jit k8s --plan myplan
```

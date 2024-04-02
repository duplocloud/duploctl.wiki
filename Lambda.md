Duplo cli subcommand to manage lambdas. 

## Usage

using the `duploctl` command line tool, you can manage lambdas with actions:

```sh
duploctl lambda <action>
```

## Actions 

### list

List all lambdas in the current subscription.

```sh
duploctl lambda list
```

### find

Find a lambda by name.

```sh
duploctl lambda find <lambda-name>
```

### create

Create a new lambda.

```sh
duploctl lambda create -f <lambda-file>
```

### update

Update a lambda from a state in a file.

```sh
duploctl lambda update -f <lambda-file>
```

### delete

Delete a lambda.

```sh
duploctl lambda delete <lambda-name>
```

### update_image  

Update the image of a lambda.

```sh
duploctl lambda update_image <lambda-name> <image-name>
```

### update_s3  

Update a lambda using a zip file from an S3 bucket.

```sh
duploctl lambda update_s3 <lambda-name> <s3-bucket> <s3-key>
```

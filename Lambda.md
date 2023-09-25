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

### update_image  

Update the image of a lambda.

```sh
duploctl lambda update_image <lambda-name> <image-name>
```


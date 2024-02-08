Covers the usage of the user subcommand. 

## Usage

using the `duploctl` command line tool, you can manage users with actions:

```sh
duploctl asg <action>
```

## Actions

### list

List all users in the current subscription.

```sh
duploctl asg list
```

### find

Find a autoscaling group by their resource name.

```sh
duploctl asg find <asg_name>
```

### Scale ASG

Scale up or Scale down a autoscaling group.

```sh
uploctl asg scale <asg_name> -m 1 -M 2
```
- Note: "-m" represents Minimum instances and "-M" represents Maximum instances.
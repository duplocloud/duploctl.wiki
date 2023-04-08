# User Management  

Covers the usage of the user subcommand. Users are admin scope so no `-t` needed. 

## Usage

using the `duploctl` command line tool, you can manage users with actions:

```sh
duploctl user <action>
```

## Actions

### list

List all users in the current subscription.

```sh
duploctl user list
```

### find

Find a user by their username which is almost always their email address. Only service accounts will have anon email username. 

```sh
duploctl user find <user>
```

### add_tenant

Add a tenant to a user. This allows the user to access the tenant and all the resources within it.

```sh
duploctl user add_tenant <user> <tenant>
```

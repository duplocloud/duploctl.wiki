Subcommand to manage tenants. 

## Usage

using the `duploctl` command line tool, you can manage tenants with actions:

```bash
duploctl tenant <action>
```

## Actions

### list

List all tenants in the current subscription.

```bash
duploctl tenant list
```

### find

Find a tenant by name.

```bash
duploctl tenant find <tenant-name>
```

### create

Create a new tenant with a name and a plan.

```bash
duploctl tenant create --cli-input tenant.yaml
```

The `tenant.yaml` file should contain the following:  
```yaml
AccountName: mytenant
PlanID: myplan
TenantBlueprint: None
```

### shutdown  

Shutdown a tenant by name and with a schedule.

```bash
// Below command shutdown the tenant after 5 minutes (default)
duploctl tenant shutdown <tenant-name>
// Below command shutdown the tenant after given time 'minutes'(m), 'hours'(h) and 'day'(d) and it also support overriding the shutdown time.
duploctl tenant shutdown <tenant-name> <time) // Example: 5m, 2h, 1d
```

### logging

Enable or disable logging for a tenant.

```bash
duploctl tenant logging <tenant-name> (default: true) // false not supported
```

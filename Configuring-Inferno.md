# Configuration

## config.yml
The easiest way to configure Inferno is through the [configuration file](https://github.com/siteadmin/inferno/blob/master/config.yml) provided at the root of the project.

### Purge the Database on Reload
The database can be purged upon every reload by setting:

```yml
purge_database_on_reload: true
```

### Disable SSL Verification
SSL Verification can be disabled (at your own risk) by setting:

```yml
disable_verify_peer: true
```

### Set the default scopes
The default scopes can also be set in the configuration file :

```yml
default_scopes: launch launch/patient offline_access openid profile user/*.* patient/*.*
```
### Enable or Disable Logging
Logging can be enabled by setting:

```yml
logging_enabled: true
```

### Logging to file
If enabled, inferno will log to a file named `logs.log`.  Logging to a file can be set by setting:

```yml
log_to_file: true
```

### Set the logging level
The logging level can be configured to one of five levels: `unkown, fatal, error, warn, info, debug`.

It can be set in the config file as:

```yml
log_level: info
```

### Automatically Run the Conformance Statement
Inferno can be instructed to automatically run the conformance statement after being provided the server URL.  The conformance statement provides useful information that is key to running many of the others tests.

It can be set in the config file as:

```yml
autorun_conformance: false
```
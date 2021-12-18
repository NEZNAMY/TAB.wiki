# About
By default, groups and users are stored in separate files. Enabling MySQL will use that as storage instead of the files. The data will, however, not be converted automatically and no conversion is currently available.

# Configuration
Find this section in **config.yml**:
```
mysql:
  enabled: false
  host: 127.0.0.1
  port: 3306
  database: tab
  username: user
  password: password
```
Enabling it will enable MySQL. The other settings are pretty straight forward.
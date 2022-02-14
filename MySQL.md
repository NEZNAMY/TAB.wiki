# About
By default, groups and users are stored in separate files (groups.yml and users.yml). Enabling MySQL will use it as storage instead of the files.  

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

# Data conversion
Data conversion is currently not available, but will be in the next version.
# About
By default, groups and users are stored in separate files (groups.yml and users.yml).  

Enabling MySQL will use it as storage of groups and users instead of the files.  

playerdata.yml file (for toggling scoreboard/bossbar and remembering decision) is not affected and will still be used instead of MySQL. It may be added in the future.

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
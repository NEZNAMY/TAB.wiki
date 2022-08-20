# About
By default, groups and users are stored in separate files (groups.yml and users.yml).  

Enabling MySQL will use it as storage of groups and users instead of the files.  

playerdata.yml file (for toggling scoreboard/bossbar and remembering decision) is not affected and will still be used instead of MySQL. It may be added in the future.  
  
All tables from TAB are prefixed with `tab_`, currently `tab_groups` for groups and `tab_users` for users.  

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
## Downloading from MySQL to files
This can be done using `/tab mysql download` command (permission is `tab.mysql.download`). It will download all data from the MySQL and save into groups.yml / users.yml.  
This command requires the MySQL function enabled.  
Existing data in files will not intentionally be deleted, but may get overwritten.  

## Uploading from files to MySQL
This can be done using `/tab mysql upload` command (permission is `tab.mysql.upload`). It will upload all content from groups.yml and users.yml into MySQL.  
This command requires the MySQL function enabled.  
Existing data in database will not intentionally be deleted, but may get overwritten.  
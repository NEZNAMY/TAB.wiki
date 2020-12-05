# About
No one likes having their console spammed with errors. Fixing errors is the most reliable solution, however that takes time and you usually don't get an update fixing an error the second you report it.  
  
Because of that, TAB will log all plugin errors in a file called **errors.txt**, as well as all misconfiguration issues.  
  
If an error is thrown in a PlaceholderAPI replace call, that error is saved in **PlaceholderAPI.errors.txt** file. It is very unlikely caused by TAB and should be reported to author of expansion that threw it.  
  
Both files have their sizes limited to 1MB to prevent large files of the same error repeating over and over. Each time you look into them and (try to) solve them (fixing user errors and reporting internal errors), delete the file(s) after you're done. An error file will be automatically created when needed.  
  
If **errors.txt** file is found with errors in it, you will get a notification in console on plugin load.
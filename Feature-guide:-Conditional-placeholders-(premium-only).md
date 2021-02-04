# Creating a conditional placeholder
Open **premiumconfig.yml** and find this section:
```
conditions:
  health:
    conditions:
    - '%health%<21'
    - '%health%>15'
    type: AND
    yes: Healthy!
    no: Damaged!
```

### Condition name
Name can be anything you wish to use. In the example above it's `health`.

### conditions
List of sub-conditions to check for. Supported types are:  
`>=`: greater than or equal to (numeric values only)  
`>`: greater than (numeric values only)  
`<=`: less than or equal to (numeric values only)  
`<`: less than (numeric values only)  
`=`: equal to (must match exactly, works for both numbers and text)  
`!=`: not equal to  
`<-`: contains (left side for full text, right side text to contain)  
`permission:<value>`: permission requirement  

### type
In case you are using more than 1 subcondition, you can define if all of them should be met (`AND`) or at least one of them (`OR`).  
If you only use 1 subcondition, you don't need to define the type at all.  

### yes & no
Values to be returned if the condition passes (`yes`) or when it doesn't pass (`no`).

# Usage
You have 2 basic ways to use conditions.  
  
One way is to use `%condition:<name>%`, which will output text defined in `yes` or `no` depending on if condition passes or not.  
  
Another way is to use condition's name in places where a condition is accepted. This includes display conditions for bossbar, scoreboard and layout, for example:  
```
scoreboards:
  MyScoreboard:
    display-condition: MyCondition
```
In these cases yes/no texts are unused, therefore, they do not need to be defined.
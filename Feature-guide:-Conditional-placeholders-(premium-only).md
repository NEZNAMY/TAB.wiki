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
`>=` `>` `<=` `<` `=` `!=` `permission:<name>`  
Placeholder that is checked should be on the left side of condition, checked value on the right side, for example `%health%<20`.

### type
In case you are using more than 1 subcondition, you can define if all of them should be met (`AND`) or at least one of them (`OR`).  
If you only use 1 subcondition, you don't need to define the type at all.  

### yes & no
Values to be returned if the condition passes (`yes`) or when it doesn't pass (`no`).

# Usage
You have 2 basic ways to use conditions.  
  
One way is to use `%condition:<name>%`, which will output text defined in `yes` or `no` depending on if condition passes or not.  
  
Another way is to use condition's name in places where a condition is accepted. As of 2.8.9 there's only one place, and that is in display condition of scoreboard, such as  
```
scoreboards:
  MyScoreboard:
    display-condition: MyCondition
```
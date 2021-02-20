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
  
# Short format
If trying to use a condition on place where it's available (bossbar display condition, scoreboard display condition) where you don't need the yes/no values, you can use a short format instead.  
  
**To use these, you don't even need premium version.** You only need a place where they're accepted. In free version they are only accepted in bossbar, so you can use these there.  

This can be use by simply creating all subconditions and separating them with `;` for `AND` condition type. `OR` is currently not supported.  

### Example
Before:  
```
scoreboards:
  myScoreboard:
    display-condition: myCondition
.
.
.
conditions:
  myCondition:
    conditions:
      - "%my_placeholder%=something"
      - "%money%>1000"
    type: AND
```
  
After:  
```
scoreboards:
  myScoreboard:
    display-condition: %my_placeholder%=something;%money%>1000"
```
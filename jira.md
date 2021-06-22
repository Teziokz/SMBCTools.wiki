# jira

Open up jira cards in a browser, create and store notes about jira cards.

***

### **`jira`**
Open Jira

## 
### **`jira <ref#>`**
Open the Jira card with ref#

## 
### **`jira show`**

Show the current Jira notes

##
### **`jira add <ref#> <description> <?status> <?priority value>`**
Create a Jira note

> The default status will be set to 'In Progress' if none given.
>
> The default priority value will be set to 4 if none given.

##
### **`jira rm <ref#>`**
Removes the Jira note with ref#

## 
### **`jira update <?modifier> <ref#> <value>`**
Updates the data of the Jira note with ref#

> The default data type it will update is **status** if no modifier is given.
>
> Adding a modifier will change the updated data type

**Modifier list:** 

- ```-d``` -- Update description
- ```-n``` -- Update ref#
- ```-p``` -- Update priority

## 
### **`jira priority <ref#> <value>`**
Update the priority of the Jira note with ref#

The priority value can be

- `high` -- will change the description color to red
- `med` -- will change the description color to yellow
- `low` -- will change the description color to green
- any integer -- Only 1(high), 2(med) and 3(low) will change appearance of status

##
### **`jira help`**
Displays this information
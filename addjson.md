# addjson

This command helps to move files between the v2 folder in form-builder-json and the DSL folder of form-builder. Very useful when you wish to test forms that are in development locally

***

### **`addjson -file <file name>`**

Copy a file from form-builder-json to form-builder

> *'file name'* can have file type suffix omitted as it is assumed that all
> files are of type JSON

## 
### **`addjson <?modifier...>`**

addjson updates non UI files in your DSL folder in form builder to match your
V2 folder in form builder json. This will only modify files in DSL, keeping a single point of truth. Files that exist in v2 but not in DSL will not be copied over.

Modifiers are:

 `-p` -- Will perform a fresh pull of form-builder-json before copying files.

 `-e` -- Will also copy the 'Elements' folder

 `-l` -- Will also copy the 'Lookups' folder

 `-f` -- Will set all AddressProviders and StreetProviders to fake inside the DSL
​ after copy has completed

Updates will only be made if files in DSL and v2 are different.

Multiple parameters can be used in a single command, and in any order.

> WARNING: This command will override any changes made to non UI files made in DSL.
>
> WARNING: arguments will execute in the order they were given, so having the
> -p argument after an -l or -e will not result in those folders being updated
> before copied over.
## 
### ```addjson help```

Prints out this documentation
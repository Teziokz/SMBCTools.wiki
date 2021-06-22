# Adding a new javascript command



When you have written a new command in javascript and wish to use it, you must do the following:

Add a reference to your file inside `Node_Resources/commands.js`

```
commandName: require("./commands/myNewCommand")
```

Add a function inside `SMBCScripts.sh`

```
function <commandName>() {
    ARGS="";
    for ELEMENT in "$@"; do
        ARGS+=" \"${ELEMENT}\""
    done
    $NODE_COMMAND 'commandName' $ARGS $WORK_DIR;
}
```
Some things to note are:
- The function name what you input into your terminal to execute your command.
- The value inside the single quotes must match the variable inside `Node_Resources/commands.js`.
- If your command doesn't reference files inside your 'code' directory, you can omit the `$WORK_DIR` argument. 


Restart your terminal and you will be able to execute your new command.
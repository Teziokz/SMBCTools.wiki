# validate

Check if the form's question ids are invalid or missing

***

### **`validate <form-name>`**

Validates the JSON form question ids, checks for:

- Duplicate ids
- Empty ids

**Sample output:**

```
Duplicate ids:  [ 'firstName', 'email' ]
Empty ids:  []
```
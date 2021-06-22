# flow

Generates a diagram of the form's flow.

***

### **`flow <form-name>`**

> **Requires [Typora](https://typora.io/)**

Generate a flow diagram for the current form flow

Will display errors pertaining to:

- Linking to pages that don't exist
- Pages that can't be reached

## 

This command uses [mermaid](https://mermaid-js.github.io/mermaid/#/) to construct the diagram.
A live web editor for mermaid can be found [here](https://mermaid-js.github.io/mermaid-live-editor/). 

### Sample output:

![SampleOutputFlow](https://user-images.githubusercontent.com/20969276/122890618-c2395300-d33b-11eb-969f-b92bec7895b6.PNG)

Here is an example of what happens when the page 'your-name-details' has been removed. A grayed out page signifies that it doesn't exist and an orange page is one that cannot be reached in the form.

![SampleOutputFlowError](https://user-images.githubusercontent.com/20969276/122891095-26f4ad80-d33c-11eb-89f1-47006853535e.PNG)
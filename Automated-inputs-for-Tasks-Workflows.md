Inputs are collected before starting the execution of each Task.

At the beginning of a Task or Workflow execution, user will be prompted to choose Automated/Manual input option. 

It is recommended user to first try Manual input, learn the sequence of inputs entered. 

Prepare a text file with the sequence of inputs one per a line (to fallback to default value for an input field, just create an empty line), create a CloudAdopt Scratchpad with this text file as attachment.

Later on choose Automated input option and supply the above created Scratchpad name and attachment name when prompted.

Example:
If an automated input txt file is created with the below contents, it will have three lines (only first line has non empty input, the other 2 lines are empty. If the second and third fields of the task accept empty values by falling back to a default value, supplying empty lines works; otherwise, the script will break, resulting in unknown errors.) that will be automatically fed as inputs to the first three input fields of a Task or Workflow. If the Task or Workflow has more than three input fields, then manual input prompts get displayed for the remaining fields.

````
CUSTOM  
  
  
````
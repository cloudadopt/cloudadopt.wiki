At the beginning of a task execution or workflow execution, user will be prompted to choose Automated/Manual input option. 

It is recommended user to first try Manual input, learn the sequence of inputs entered. 

Prepare a text file with the sequence of inputs one per a line (to fallback to default value for an input field, just create an empty line), create a cloudadopt scratchpad with this text file attached.

Later on choose Automated input option and supply the above created scratchpad name and attachment name when prompted.

Example:
If an automated input txt file is created with the below contents, it will three lines (only first line has valid input, the other 2 lines are empty. If the 2nd and 3rd fields accept default value then supplying empty lines works otherwise manual input prompt get displayed to the user) that will be automatically fed as inputs to the first three input fields of a task or workflow. If the task or workflow has more than three input fields, then manual input prompts get displayed for additional fields.

````
CUSTOM  
  
  
````
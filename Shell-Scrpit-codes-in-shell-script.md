
***
```
exit code 0   Success
exit code 1   General errors, Miscellaneous errors, such as "divide by zero" and impermissible operations
exit code 2   Misuse of shell builtins (according to Bash documentation)
exit code 126 Command invoked cannot execute
exit code 127 command not found  
```

***

### Sample Script
```
#!/bin/bash

#printing file contents
cat file.txt 

if [ $? -eq 0 ]
then
  echo "The previous command execution successful"
  exit 0
else
  echo "The previous command execution failed" >&2
  exit 1
fi
```

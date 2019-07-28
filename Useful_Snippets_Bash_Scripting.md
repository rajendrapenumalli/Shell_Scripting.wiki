### 1. Printing Script Usage Along with Checking the NUmber of Parameters Passed to Script 

```
#!/bin/bash
#
# sample.sh  {positional_param-1} {positional_param-2} {positional_param-3}.... {positional_param-n}
#

if [ $# -ne n ] ; then
     echo "Opps  Error!!! : All required arguments are not passed. " 
     echo " Usage: $0 {positional_param-1} {positional_param-2} .... {positional_param-n} "
     echo " "
     exit 1
fi
```

### 2. Counting Positional Parameters


### 3. Loading Properties from External File


### 4. Loading Reusable Function Lib from External File
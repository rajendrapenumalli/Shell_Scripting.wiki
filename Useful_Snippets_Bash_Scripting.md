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

### 2. Mapping Positional Parameters

***

**Example Script with 4 Positional Parameters: 
                   $ sample.sh  PARAM-1 PARAM-2 PARAM-3 PARAM-4**

***
```

#!/bin/bash

#set variables
DESCRIPTIVE_NAME_FOR_PARAM-1=$1
DESCRIPTIVE_NAME_FOR_PARAM-2=$1
DESCRIPTIVE_NAME_FOR_PARAM-3=$1
DESCRIPTIVE_NAME_FOR_PARAM-4=$1

```


### 3. Loading Properties from External File
##### UserCase-1: LOad All Properties into Shell 
```
#!/bin/bash
file="/<PATH>/test.properties"

```

##### UserCase-2: Loading a specific Property into Shell 

### 4. Loading Reusable Function Lib from External File
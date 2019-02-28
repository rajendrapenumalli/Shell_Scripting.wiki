```
is_test_case_passed=false

# 
# Code block that needs to perform and set the 
# is_test_case_passed=true if that happens 


if [ "$is_test_case_passed" = true ] ; then
    echo 'Test Case Passed '
else
    echo 'Test Case Failed '

fi
```

### Sample: Checking a greater than b

#!/bin/sh
is_a_gt_b=false
a=10
b=20
if [ $a > $b ]
then
   echo "a is less than  b"
else
   is_a_gt_b=true
   echo "a greater then b"
fi
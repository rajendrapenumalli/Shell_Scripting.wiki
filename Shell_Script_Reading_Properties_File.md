//File : env.config
var1=val1
var2=val2

#Shell Script to Load Properties (file) to Shell
#! /bin/bash
    # Optionally, set default values
    # var1="default value for var1"
    # var1="default value for var2"
. /path/to/some.config
echo "$var1" "$var2"


````
READYAPI_INSTALLER="ReadyAPI-x64-2.2.0.sh"
temp="$(echo $READYAPI_INSTALLER | sed 's/-x64-/_x64_/g')"
temp="$(echo $temp | sed 's/.sh//g')"
READYAPI_HOME_FOLDER=$temp
echo "$READYAPI_HOME_FOLDER"
```
output: ReadyAPI_x64_2.2.0
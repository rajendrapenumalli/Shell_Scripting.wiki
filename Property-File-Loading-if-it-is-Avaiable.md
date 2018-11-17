```
# app.properties
db.uat.user=saple user
db.uat.passwd=secret
```

```
#!/bin/bash
file="./app.properties"

if [ -f "$file" ]
then
    echo "$file found."
    . $file
    echo "User Id " $db.uat.user
    echo "user password =" $db.uat.passwd
else
    echo "$file not found."
fi
```
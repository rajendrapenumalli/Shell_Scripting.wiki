* /dev/null is a simple device
* /dev/null looks empty when you read from it.
* Writing to /dev/null does nothing: data written to this device simply "disappear."

echo "Rajendra" >>/dev/null     # will not print anything

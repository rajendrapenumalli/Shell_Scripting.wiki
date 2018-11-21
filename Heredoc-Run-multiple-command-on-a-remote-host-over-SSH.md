```
$ ssh USER@HOST 'COMMAND1; COMMAND2; COMMAND3'

– or –



$ ssh USER@HOST 'COMMAND1 | COMMAND2 | COMMAND3'

– or –



$ ssh USER@HOST << EOF
   COMMAND1
   COMMAND2
   COMMAND3
EOF
```

* If you want to use both variables then you'll need to leave the heredoc keyword unquoted, so that variable expansion takes place for the locally defined variable, and then escape (with a backslash) the variable that you want to be expanded remotely, i.e.:

```
#!/bin/sh

FOO="foo"
ssh some.remote.host << EOF
 BAR="bar"
 echo "FOO=$FOO"
 echo "BAR=\$BAR"
EOF
```
### To run multiline/multiple command/s and assigning output to a variable
```
output=$( bash <<EOF
      #multiline/multiple command/s
 EOF
)
```
Sample:
```
#!/bin/bash
   output="$( bash <<EOF
   echo first
   echo second
   echo third
EOF
)"
echo "$output"
```

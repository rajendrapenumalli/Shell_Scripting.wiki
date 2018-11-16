* If you want the side-effects of the command list to affect your current shell, use {...}
* If you want to discard any side-effects, use (...)
### * ()
* ( list )
* Placing a list of commands between parentheses causes a subshell environment to be created, and each of the commands in list to be executed in that subshell. Since the list is executed in a subshell, variable assignments do not remain in effect after the subshell completes.
For example, I might use a subshell if I:

want to alter $IFS for a few commands, but I don't want to alter $IFS globally for the current shell
cd somewhere, but I don't want to change the $PWD for the current shell
It's worthwhile to note that parentheses can be used in a function definition:

normal usage: braces: function body executes in current shell; side-effects remain after function completes
exits
```
$ count_tmp() { cd /tmp; files=(*); echo "${#files[@]}"; }
$ pwd; count_tmp; pwd
/home/jackman
11
/tmp
$ echo "${#files[@]}"
11   
exits
``` 

unusual usage: parentheses: function body executes in a subshell; side-effects disappear when subshell exits



### * {}

* { list; }
* Placing a list of commands between curly braces causes the list to be executed in the current shell context. No subshell is created. The semicolon (or newline) following list is required.



```
$ cd ; unset files
$ count_tmp() (cd /tmp; files=(*); echo "${#files[@]}")
$ pwd; count_tmp; pwd
/home/jackman
11
/home/jackman
$ echo "${#files[@]}"
0
exits
```
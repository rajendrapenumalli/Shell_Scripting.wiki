### Variables

<VAR_NAME>=<var_value>

Example: NAME="Rajendra"


### Rules to Define Variables Names

* Variable Must be Start/Begin with Letter
* In Variable space are not allowed
* Instead of spaces we can make use of under_scores
* Special Characters Like @ # are not allowed
* Do not use Hyphen (-)
* Do not Start Variable with Number
* To Pass Commands to Variable use $(Command) Or `Command`
* Define Local variable using local in front of variable (.i.e. local variable)
* Variable must be defined starting for the script, If not local variable.
* Variable are case sensitive


***
### Important Note:
No spaces are allowed after Variable name and before variable value. 

**Examples:**
* MY_NAME="Rajendra Prasad"             --> Correct   There are no spaces after variable name and before vlaue 
* MY_NAME ="Rajendra Prasad"            --> incorrect There is a space after variable name
* MY_NAME= "Rajendra Prasad"            --> incorrect There is a space before variable value
***

### Declaring a Bash Variable
### Syntax:
declare option variablename

Here:  _declare_ is a keyword

option could be:
1.    -r  read only variable
1.    -i  integer variable
1.    -a  array variable
1.    -f  for funtions
1.    -x  declares and export to subsequent commands via the environment.

**Example-1**
```
declare -i age       #declaring integer variable
age=35              # Assigning integer value
```

**Example-2**
```
declare -r pi=3.54  #declaring variable as readonly
pi=4                # after making readonly we cannot set another value for that variable
```

**Example-3**
```
declare -a names    #declaring an array
```

**Example-4**
```
declare -a names    #declaring an array
```

### Variable Scope:


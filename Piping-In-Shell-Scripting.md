* Pipe is used to combine two or more command and in this the output of one command act as input to another command and this command output may act as input to next command and so on
* A pipe is a form of redirection

### Syntax:
command_1 | command_2 | command_3 | .... | command_N 

### Samples
```
sort record.txt | uniq 
ls -lrt|more
ls -lrt|less
ls -lrt|grep raj
cat sample2.txt | head -7 | tail -5
```



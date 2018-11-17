### Sample-1: Via Sed Command
```
echo "   3918912k " | sed 's/ //g'
```

### Sample-2 : via Parameter Expansion
```
s="  3918912k"
echo ${s//[[:blank:]]/}
```
# Selecting only structures that are marked as listed
Every structure has a name, so in this case the tag only exists if the structure is listed.
```
for st, tags in struc.select('__name__'):
    print(st, st.name, tags)
```

# Selecting only structures that you've created
Every structure has (is) a type, so in this case the "__typeinfo__" attribute is used to distinguish whether it's a type you've created or modified with the structure interface. 
```
for st, tags in struc.select('__typeinfo__'):
    print(st, st.name, tags)
```
Likewise, if you want to find structures/unions that have been imported or come exclusively from the type library you can just iterate through it and check.
```
for st in struc.iterate():
    print(st, st.name, st.tag())
```
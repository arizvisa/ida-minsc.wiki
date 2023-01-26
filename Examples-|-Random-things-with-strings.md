# Printing out strings referenced by some function parameter
Sometimes you want all the strings used by some function.

```
ea = ins.op_ref(0)                         # wanted references to the call instruction i have highlighted
func.arg(ea, 1, 'const char*')             # make sure the function has its arg typed
for ref in func.up(ins.op_ref(0)):
    ea = func.x.arg(ref, 1)                # 2nd arg
    if isinstance(ins.op(ea, 0), int):     # only care about ints (which could be a reference)
        target = ins.op_ref(ea, 0)         # hopefully its a "push XXX"
        if str in db.get.type(target):     # if it's a string (pythonic)
            s = db.get.string(target)      # save it
        else:                              # if it isn't
            db.set.undefine(target)        # get rid of whatever it is
            s = db.set.string(target)      # make it a string (and return it)
        print('found:', s)                 # print it
    else:
        print('not sure what this is:', db.disasm(ea))
    continue

# or do it (poorly) in 2 lines
for ref in func.up(ins.op_ref(0)):
    print(db.get(ins.op_ref(func.x.args(ref)[1], 0)) if isinstance(ins.op(func.x.args(ref)[1],0),int) else 'no '+db.disasm(ref))

# prolly a better way (w/ map and functools.partial)
for ref in map(fpartial(func.x.arg, 1), func.up(ins.op_ref(0))):
    consts = ins.ops_constant(ref)
    if all(isinstance(value, int) for value in map(ins.op, consts)): print('\n'.join(map(db.get, map(ins.op_ref, consts))))
    else: print('no',db.disasm(ref))
```
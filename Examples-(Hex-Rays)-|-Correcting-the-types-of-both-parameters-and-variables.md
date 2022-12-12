```
res, err=[], []
for ea in db.functions.iterate(typed=True):
    try:
        items = [(i,ti) for i, ti in enumerate(func.args(ea)) if struc.has(ti)]
    except Exception:
        print('ERR', hex(ea))
        err.append(ea)
        continue
    if any('78738' in struc.by(ti).name for i, ti in items):
        res.extend((ea, i) for i, ti in items if '78738' in struc.by(ti).name)
        print(hex(ea), func.type(ea))
    continue
```

```
def ptrcount(ti, aggro=0):
    if not ti.is_ptr():
        return aggro
    ti = db.types.dereference(ti)
    return ptrcount(ti, aggro + 1)

def ptrmake(ti, aggro=0):
    if aggro <= 0:
        return ti
    ti = db.types.pointer(ti)
    return ptrmake(ti, aggro - 1)
```
```
oseg = struc.by('jsvda::object_OSEG')
items = res
for ea, i in items:
    ti = func.arg(ea, i)
    c = ptrcount(ti)
    newti = ptrmake(oseg, c)
    oldti = func.arg(ea, i, newti)
    print("updated {:#x} ({:d}) : {!s} -> {!s}".format(ea, i, oldti, newti))
```
```
oseg = struc.by('jsvda::object_OSEG')
items = res
for ea, i in items:
    ti = func.arg(ea, i)
    c = ptrcount(ti)
    newti = ptrmake(oseg, c)
    oldti = func.arg(ea, i, newti)
    print("updated {:#x} ({:d}) : {!s} -> {!s}".format(ea, i, oldti, newti))
```

```
res, err = [], []
for ea in db.functions.iterate(decompiled=True):
    try:
        f = hexrays.function(ea)
    except Exception as E:
        print(hex(ea), 'IGNORED')
        err.append(ea)
        continue
    iterable = (hexrays.variable.type(lv) for lv in hexrays.variables.iterate(f))
    items = (struc.by(ti) for ti in iterable if struc.has(ti))
    if any('78738' in st.name for st in items):
        res.append(ea)
        print(hex(ea), func.type(ea))
    continue
```
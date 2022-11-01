This is the same as the `tools.tags.export()` function.
```
savegame = {}
for ea, content in db.select():           # db.select queries the index which contains only "your" notations
    savegame[ea] = content

savegame2 = {}
for funcea in db.functions():             # use db.selectcontents(), if you only want functions you've touched
    f = {}
    for ea, content in func.select(ea):   # use func.iterate() if you just want __everything__
        f[ea] = content
    fr = {}
    for m, content in func.frame(ea).select():    # for just __all__ the members, just use func.frame(ea) w/o the .select()
        fr[m.offset] = content
    savegame2[funcea] = f, fr
```

# send them all to another process

```
import pickle
mysavegame = pickle.dumps((savegame, savegame2))
socket.send(mysavegame)
```
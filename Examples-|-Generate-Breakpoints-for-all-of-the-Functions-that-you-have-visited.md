# (Dumb) windbg breakpoint generator for all the functions you've touched

```
masmformat = lambda item: "@{:s}".format(item.name) if isinstance(item, register_t) else "@rsp+8+{:#x}".format(item.offset)
for ea, tags in db.select('__typeinfo__'):
    if not func.within(ea): continue

    sizes = [ ti.get_size() for ti in func.type.args(ea) ]
    locs = func.type.args.registers(ea) + func.type.args.locations(ea)

    params = [ "({:s}) & {:#x}".format(masmformat(item), pow(2, 8 * size) - 1) for item, size in zip(locs, sizes)]
    formats = [ "%0{:d}x".format(2 * size) for size in sizes ]
    bpstr = ".printf \"{:s} -> {:s}({:s})\\n\"{:s}; gc".format(tags['__typeinfo__'], func.name(ea), ', '.join(formats), ", {:s}".format(', '.join(params)) if params else '')
    db.tag(ea, 'func.entry.breakpoint', bpstr)

    result = func.type.result(ea)
    loc = func.type.result.location(ea)
    bpstr = ".printf \"{:s} -> returned{:s}\\n\"{:s};gc".format(tags['__typeinfo__'], ' %p' if loc else '', ",@{:s}".format(loc.name) if isinstance(loc, register_t) else '')
    for ea in func.bottom(ea):
        db.tag(ea, 'func.exit.breakpoint', bpstr)
    continue
```

Then to actually generate them so you can load them with `$><` or something similar.
```
for f, tags in db.selectcontents(Or=['func.entry.breakpoint', 'func.exit.breakpoint']):
    for ea, tags in func.select(f, Or=['func.entry.breakpoint', 'func.exit.breakpoint']):
        for k, v in tags.items():
            print("bp {:s}+{:#x} \"{:s}\"".format(db.module(), db.offset(ea), custom.windbg.escape(v, 1)))
```

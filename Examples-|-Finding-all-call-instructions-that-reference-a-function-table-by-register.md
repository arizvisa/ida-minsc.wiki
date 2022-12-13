# Check that all of our references to the data aren't anything too crazy
```python
table = db.address('gpf_libIdaTable_3656c0)
for ea in db.up(table):
    if not database.type.code(ea): print(db.disasm(ea), 'is not referencing an instruction')
    elif ins.mnemonic(ea) != 'lea': print(db.disasm(ea), 'is unexpected')
```

# Iterate through all references finding the next call or branch instruction using a register
```python
table = db.address('gpf', 'libIdaTable', 0x3656c0)
for ea in db.x.up(table):

    # continue searching while we're not at a CF_STOP instruction... like an unconditional branch, a return, hlt, etc.
    while_not_sentinel = lambda ea: not ins.type.sentinel(ea)

    # grab all the operands that are being written to, and then filter them for registers
    ops_written_to = ins.ops_write(ea)
    regs_written_to = [op for op in ops_written_to if isinstance(op, register_t)]

    # find the next instruction that executes something using our register
    target = db.nextreg(ea, while_not_sentinel, *regs_written_to, execute=True)

    # tag it so that if we need to correct places where we stopped at a CF_STOP instruction, we can go back and fix things.
    db.tag(target, 'libIdaTable.call', table))
```
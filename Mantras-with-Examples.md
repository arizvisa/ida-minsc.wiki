This plugin tries to follow a couple of mantras and so it might help to share
them with users. Mumble these to yourself quietly as you use this plugin.

* Object-oriented programming and schemas suck due to me having to memorize them along with parameter order.
  Therefore, I will avoid relying on them at all costs and instead prioritize them by their scope (larger-encompassing to smaller-details). 
  * I don't remember how to interact with the first operand of this instruction.
    * I need to change the first operand's type to a stack variable: `instruction.op_stack(0)`
    * I want to find all the other references to this operand: `instruction.op_refs(0)`
    * I want to make this operand a hexadecimal number: `instruction.op_hex(0)`
    * I want to get the hexadecimal number of this operand: `print(instruction.op_hex(0))`
    * What type is this operand again: `print(instruction.op_type(0))`
    * Is this operand being written to: `'w' in instruction.op_state(0)`
    * How is IDA rendering this operand: `print(instruction.op_repr(0))`
  * I want to change the type of a structure member, but I don't remember anything
    about IDA's structure api in order to determine the structure's identifier, or
    even it's complete name.
    * How should I identify a structure that I want to use?
      1. First I'll list them.
         * I don't remember what I have, so I'll list them with: `structure.list()`
         * I know it starts with an underscore, so I'll use: `structure.list('_*')`
         * I have a regex that I remember, so I'll try: `structure.list(regex='_?LIST*')`
      2. Now I can assign it to a variable.
         * I know exactly what I'm looking for: `st = structure.by('_LIST_ENTRY')`
         * I know it's the 5th structure: `st = structure.by(index=5)`
    * I want to display this structure's members in order to locate a particular one.
      * I don't remember what it has defined, so I'll just display it: `print(st.members)`
      * I think it's the member at offset 0x10: `print(st.members.by_offset(0x10))`
      * It's definitely the third member: `print(st.members[3])`
    * I'm pretty sure the member I want has "ptr" somewhere in its name.
      * I'll assign it to a variable: `mem = st.members.by(like='*ptr*')`
    * This member needs some of its attributes to be modified.
      * I'll modify its name by adding a prefix: `mem.name = 'p', mem.name`
      * It needs to be a 3-element array of 32-bit integers, but I have no idea
        what magic spell of flag combinations to use to get IDA to understand me.
        1. I know that 32-bits is 4 bytes in size, so I can use the type: `(int, 4)`
        2. This array has 3 elements, so I can use the list like: `[mytype, 4]`
        3. Now I can change the member type with: `mem.type = [(int, 4), 3]` 
      * I'll change its type to a pointer: `mem.typeinfo = 'void*'`
    * The second instruction operand of the current instruction is actually pointing
      into this member.
      * I'll just tell IDA that the second operand (1) is using this member with:
        `instruction.op_structure(ea, 1, mem)`
      * To display the structure offset of this operand, I'll display it with:
        `print(instruction.op_structure(1))`
* Long modules/namespaces/functions slow down my typing because I don't know how
  to touch-type and have a terrible WPM. Therefore, I will use aliases and shortcuts
  as often as possible.
  * I like to enumerate all the cases for the switches within a function, but
    I don't want to have to type the same code all the time. To avoid this, I'll
    add some code to my `$HOME/.idapythonrc.py` file so that it's always available.
    1. I'll first add a function that dumps a switch to my rcfile.
       * I'll call it "dump_switch": `def dump_switch(switch): print('\n'.join('%#x: %x'% (case, switch.case(case)) for case in switch.cases))`.
    2. Now I'll use that function to define something that dumps all the switches in
       a function.
       * First I'll define it: `def dump_switches(ea):`
       * Next I'll iterate through the switches: `for switch in function.switches(ea):`
       * Now I can call my "dump_switch" function: `dump_switch(switch)`
    3. Now whenever I want to display switches, I can just type: `dump_switches(h())`
       * Better yet, I can map this to a hotkey.

* I want to avoid referring to documentation because I already have hundreds of tabs
  that I need to go through, so I will always keep track of the context that I'm trying to work in.
  Thus I will use this context when considering the namespace for the function that I desire. (Remember: verbs/actions come before types)
  * I want to set a `uint16_t` at an address in the "database".
    * Context is "database"
    * Verb/action is "set"
    * Type is an integral "uint16_t"
    * My function is therefore: `database.set.integer.uint16_t`.
  * I want to get a `single` at an address in the "database".
    * Context is "database"
    * Verb/action is "get"
    * Type is a float of type "single"
    * My function is therefore: `database.get.float.single`.

* I'm not sure which parameter goes where, but I'm currently at a particular
  address or have a basic block selected that should be used.
  * I want to disassemble the current basic block that I've selected in a function.
    * To do this, I can just do `print(function.block.disassemble())`
    * I want to disassemble all of the basic blocks, so I can do:
      `for block in function.blocks(): print(function.block.disassemble(block))`
    * I want to just output their boundaries, so I can do:
      `for left, right in function.blocks(): print(hex(left), hex(right))
  * I want to know the entrypoint address for some function.
    * I only know the function's name, so I can use: `print(function.address(name))`
    * I know an address inside it, so I'll just use: `print(function.address(ea))`

* I know I'll need to recall some list of names when looking at this function, but
  I don't remember what for. Therefore, I'll tag it so that I can query it later
  whenever I remember what that need was.
  * I'm looking at a function that references a bunch of imports within it, and I
    don't want to have to re-decompile to identify them whenever I see it referenced.
    1. First I'll grab the addresses that I'm associating with the function.
       * I'll assign it to a variable: `addresses = [ea_of_import1, ea_of_import2, ea_of_import3]`
    2. Next I'll convert them to import names so they're easy to identify.
       * I'll use a list-comprehension to transform them: `imports = [ database.imports.name(ea) for ea in addresses ]`
    3. Now I can just tag the function with the import names.
       * I'll then type in: `function.tag(ea, 'imports', imports)`

* I will use my database as a notepad for all of my RE tools. This way I can
  treat it as an actual datastore, and ask it for addresses to feed into another tool.
  * I have a great breakpoint into some parser, but the breakpoint is pretty
    complex and is the second set of a bunch of breakpoints that I'm using.
    * First I'll need to tag it.
      1. Let me type in the breakpoint: `value = '.printf "Hit offset: %%x\\n", %#x; .printf "Function name: %s\\n"; g'% (database.offset(), function.name())`
      2. Now I can tag the current address: `database.tag('breakpoint(1)', value)`
    * Now if I want to query the entire database for it.
      1. First I'll need to select all functions that reference the "breakpoint(1)"
         tag in their contents.
         * I can type in: `for fn, found in database.selectcontents('breakpoint(1)'):`
      2. Now I'll need to select the addresses within the function that are tagged with "breakpoint(1)".
         * I can then type: `for ea, tags in function.select(fn, 'breakpoint(1)'):`
      3. Finally I can just print out the breakpoint to copy+paste into my debugger.
         * To include the address: `print('bp %#x "%s"'% (ea, tags['breakpoint(1)']))` 

* I will use keyboard shortcuts and hooks to automate as much of myself as possible.
  * It seems that the second operand of this instruction always references a string
    that points to the current function's actual name.
    * I want to bind this to "Ctrl+A".
      1. First I'll want to create a callable that renames the current function with
         the string pointed to by the second operand.
         * I'll assign it with: `F = lambda: function.name(database.get.string(instruction.op(1).offset)))`
      2. Now I'll map it to my key combination with: `ui.keyboard.map('Ctrl+A', F)`
    * I don't remember what keys I've currently bound:
      * To display my keybindings, I can just type in: `ui.keyboard.list()`
    * I'm done with that keybinding:
      * To unmap my binding I can just use: `ui.keyboard.unmap('Ctrl+A')`
 
* The cost of a (mental) context-switch for development (or similar) is expensive
  and is thus a distraction from my end goals. I will avoid reversing as much as
  possible unless I have to.
  * I want to focus only on functions that make allocations, and include signed
    multiplications.
    * I'll first tag functions that use "malloc".
      1. I can iterate through all the references to an alloc-similar import:
         `for ea in database.xrefs.up(database.imports.search('*malloc*')):`
      2. Now I can tag their function with: `function.tag(ea, 'malloc', 'calls malloc at %x'% ea)`
    * I'll then tag signed multiplications that use "imul" for its mnemonic.
      1. I'll need to iterate through all the functions in my database: `for ea in database.functions():`
      2. Now I'll need to iterate through their instructions: `for ea in function.iterate(ea):`
      3. Next I'll need to check the mnemonic: `if instruction.mnemonic(ea) == 'imul':`
      4. I found one, so I need to tag the function with this knowledge: `function.tag(ea, 'signed-multiply', ea)`
    * Now I can query for any functions that use both.
      1. I can search for combinations with: `for ea, tags in database.select(And=('malloc', 'signed-multiply')):`
      2. Now I can output the address and function name: `print(hex(ea), function.name(ea))`
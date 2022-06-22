# Changes and Updates

The following is a log containing (semi-)official updates. Updates don't happen too often (usually every 3-6 months) as things are only added as they're needed or requested.

***
## June 6, 2022 — [87c34c55c4581f5b211104a8db957d7bf0cd42af](../commits/87c34c55c4581f5b211104a8db957d7bf0cd42af)

* Adds proper support for the type libraries via `database.types` as well as some improvements to `function.type` (inputs and outputs to a function)

* Refactors `instruction.op_structure` (structure offsets) into both the `instruction.op_structure` and `instruction.op_structurepath`
  A structure path lets you adjust a delta when applying it to an offset so that you can reference a particular member. So `ins.op_strucpath` is used for telling IDA the exact member that the operand is relative to and `ins.op_struc` is when you want IDA to figure out itself what member it should reference.

* fixed issue [#156](../issues/156) which corrects the way pointer types are applied by pythonic types (also updating the refinfo)
* added the `location_t` (tuple) for doing arithmetic with a location
* added the `priorityhxevent` class for receiving notifications from hex-rays (internal, and not instantiated automatically)
* added this page to the wiki ([changelog](../Changelog))
* added random snippets page to the wiki ([snippets](../Random-examples-and-snippets))

### module: [instruction](arizvisa.github.io/ida-minsc/modules/instruction.html)
* some minor additions to the register promotion and demotion so that the error message is more clear
* added preliminary support for the condition code type to the AArch32/AArch64 processors
* `op_enumeration` was not returning the previous value when modifying an operand
* split up the `op_structure` logic into `op_struc` and `op_strucpath`. one for referring to a structure, the other for a path that's relative to a member (`op_struc` is the number on the left in the operand, `op_strpath` is the number on the right)

### module: [database](arizvisa.github.io/ida-minsc/modules/database.html)
* introduced the `database.types` namespace for interacting with "local types" (serialization/deserialization) and fully supports matchers, serialization, deserialization, and alternate type libraries (however, it is non-indexed. so if you have 6million types that you want to display at the same time, you better hold on)
* `set.array`, `get.array`, and `set.unknown` now uses the current selection if one wasn't specified
* tweaked `get.switch` to try "harder" when locating a switch for the given address
* modified one of the cases of `get.structure` to enforce more strict typing (when casting)
* added a matcher (`unmangled=`) for querying things via the unmangled symbol name
* the address namespace now uses the current selection when one isn't specified

### module: [function](arizvisa.github.io/ida-minsc/modules/function.html)
* fixed `blocks.graph` so that it supports zero-sized basic-blocks when determining nodes and edges
* `blocks.iterate` now updates the navigation band when iterating and warns when a yielded block is outside the function
* added cases to both `chunk.top` and `chunk.bottom` to allow modifying a chunk's bounds
* added a parameter to `xref.down` to optionally return the instruction that contains the ref
* corrected the offset calculations in the `frame.args`, `frame.lvars`, and `frame.regs` namespaces (relative to `$sp`)
* fixed the documentation in the `function.type` namespace so that it's more clear that it can be used on anything that has a type applied to it
* added some more aliases to the `function.xref` namespace for grabbing refs to parameters
* moved the logic from `frame.regs` into the `function.type` namespace to consolidate prototype stuff in the same place
* the `function.type` namespace has complete support for reading/writing/renaming all function parameter attributes and result types
* the `function.type` namespace has complete support for reading most parameter location types (register, location, scatter)
* tweaked the documentation or the `function.type` namespace in an attempt to make clear that it can be used on anything that has a prototype

### module: [structure](arizvisa.github.io/ida-minsc/modules/structure.html)
* improved support for serialization/deserialization of unions (better error messages when attempting to deserialize a duplicate union)
* added proper tags support (non-indexed) which includes the global `structure.select` and structure-specific `mystruc.select`
* (the implicit tags that are returned for these are similar to the rest in that they only track what the user has modified)
* the (ancient) implementations of `structure.members` and `structure.fragment` now export their information as tags instead of just name and type

### module: [custom](arizvisa.github.io/ida-minsc/modules.html#miscellaneous-modules) and [misc]()
* the `custom.windbg` module had some minor tweaks to better control the way breakpoints are written
* added some additional tools for better scraping things out of Qt widgets to the `ui` module
* added the `ui.message` namespace for displaying modal dialog boxes
* tweaked the `ui.current.symbol` function to return both an identifier and a `register_t`
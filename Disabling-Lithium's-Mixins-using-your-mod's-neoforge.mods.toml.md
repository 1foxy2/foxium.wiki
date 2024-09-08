You can disable lithium's features from your neoforge.mods.toml. The intended use is avoid mod incompatibilities when there is no other way to make the mods work together. To disable a feature you can add a custom tag to your neoforge.mods.toml file (example to disable alloc.composter and alloc.chunk_random). A message about the mod overrides is printed to console on startup.
```
[modproperties.foxium]
disable=["alloc.chunk_random, alloc.composter"]```
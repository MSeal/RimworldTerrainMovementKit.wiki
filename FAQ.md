A list of hopefully useful answers to some common questions:

### What if there's multiple Speed / pathCost assignments to a single terrain (if multiple mods add similar attributes)?

The mod will treat each equally and always choose the path that is the cheapest for a pawn. This means that for each pair of attributes the one with the highest rate of travel will be selected for each terrain tile.

### There's a few things listed in the How-To, do I need all of them?

No. If you don't specify a specialized pathCost the base pathCost will be used. This means you only really need the Speed stat to get basic use out of the library.

### How compatible is this mod?

I've done everything I can to make the mod as compatible as possible, but anything which also tries to rewrite pathing logic will inherently be incompatible. I haven't found any mods that do this so far. Outside of that constraint all the changes should be compatible with other mods. Furthermore even having multiple mods that build different terrain rules on top of the TMK library should be compatible expect in that one mod might make you much quicker on a given terrain than another.

### How are multiple mods using the DLL (not the mod dependency) resolved?

The first mod with the DLL wins. It's recommended you put the mod as a LoadAfter denotation in your About even if you're only using the DLL file directly so fixes are applied retroactively. When loading the mod if an earlier version is detected before a later version of the DLL being used it will Log and Error informing the user that there's a potential load order between the two mods using the same DLL. This makes the assumption that all changes are backwards compatible, which I will attempt to maintain as best as I can. That being said the way modding and assembly loading works in Rimworld / C# there's only so much that can be done. Using the mod dependency reduces these problems, which is why Harmony had to move to being a mod dependency for everyone in the 1.1 release.

## Menu Items

1. Inherit from the most appropriate subclass of `CmdCommand` in the image. For example, if your command works on method(s), you will use `SycMethodCommand`.
2. Use existing commands for inspiration, but two likely methods you'll implement are `#execute` and class-side `#canBeExecutedInContext:`

* NB. Be conscious of situations where multiple items may be selected
* Example: Magritte-GT's `ClyTagInspectorExtensionCommand`
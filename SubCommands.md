Odin was designed to support the concept of subcommands. When a subcommand is registered with the command tree, its name becomes part of the sequence required to execute actions.

The [[Demo Project]] registers a KatasCommand as a subcommand. The KatasCommand is invoked as follows:

```
exe katas <action> <parameters>
```

**How to Register a SubCommand**

```csharp

  var cmd = new RootCommand()
    .RegisterSubCommand(new MyOtherCommand())
    ;

```

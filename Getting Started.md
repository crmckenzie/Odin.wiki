# Getting Started

Create a class that inherits `Command`. Add an `[Action]`. Execute.


** Sample Command **

```csharp
[Description("This is an Odin-Command that provides an implementation of 'hello world'.")]
public class HelloWorldCommand : Command
{
    [Action]
    [Description("The proverbial 'hello world' application.")]
    public int Hello(
      [Description("Override who to say hello to. Defaults to 'World'.")]
      [Alias("w")]
      string who = "World"
    )
    {
        this.Logger.Info($"Hello {who}!\n");
        return 0;
    }
}
```

** Sample Program **

```csharp
class Program
{
    static void Main(string[] args)
    {
        var root = new HelloWorldCommand();
        var result = root.Execute(args);
        Environment.Exit(result);
    }
}
```

The default [[Conventions]] will give you a CLI that accepts input like so:

```
# using the log argument name
program hello --who world

# using the argument alias
program hello -w world

# using positional arguments
program hello world
```

Odin will emit [[Help Documentation]] if no arguments are passed, or if it is unable to resolve arguments to an executable action.

For more sophisticated applications, you can register [[SubCommands]] with your [[Commands]].

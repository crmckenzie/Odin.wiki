# Examples

## Demo

You can always checkout the [[Demo Project]] for a working example of an Odin CLI.

## Commands

* **Provide a Description to a Command**

```csharp
[Description("This is a description of my command.")]
public class MyCommand : Command
{

}
```

* ** Provide an Alias to a Command**

```csharp
[Description("This Command will respond to either FooBar or FredBob")]
[Alias("FredBob")]
public class FooBarCommand : Command
{

}
```

## Actions

* **Define a Default Action for a Command**

```csharp
public class MyCommand : Command
{
    [Action(IsDefault = true)]
    public void MyDefaultAction()
    {

    }
}
```

* **Provide a Description for an action.**

```csharp
public class MyCommand : Command
{
    [Action(IsDefault = true)]
    [Description("This is the default action for MyCommand.")]
    public void MyDefaultAction()
    {

    }
}
```

* **Provide an alias for an action.**

```csharp
public class MyCommand : Command
{
    [Action(IsDefault = true)]
    [Description("This is the default action for MyCommand. It also responds to my or mine")]
    [Alias("mine")]
    public void MyDefaultAction()
    {

    }
}
```

## Parameters

* **Provide a description for a parmeter**

```csharp
public class MyCommand : Command
{
    public void MyAction(
    [Description("I'm going to use input for something.")]
    int input
    )
    {

    }
}
```

* **Provide an alias for a parameter**

```csharp
public class MyCommand : Command
{
    public void MyAction(
    [Description("I'm going to use input for something. It responds to either --input or -i. The hyphens are provided by the convention.")]
    [Alias("i")]
    int input
    )
    {

    }
}
```

* **Provide a custom parser for a parameter**

See [[Implementing a Custom Parser]]

```csharp
public class MyCommand : Command
{
    public void MyAction(
    [Description("The custom parser converts 'yes|no|y|n' to a boolean value.")]
    [Alias("i")]
    [Parser(typeof(YesNoParser))]
    bool input
    )
    {

    }
}
```

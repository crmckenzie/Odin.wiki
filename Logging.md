# Logging

Commands have a built-in method for writing to a Logger. The Default Logger is the `Odin.Logging.ConsoleLogger`. The ConsoleLogger writes messages to the following targets:

|Level|Target|
|---|---|
|Debug|System.Diagnostics.Debug|
|Info|Console|
|Warning|Console|
|Error|StandardError|

## Using a Custom Logger

You can use a custom logger with the root of your command tree as follows:

```csharp
var cmd = new MyCustomCommand()
   .Use(new MyCustomLogger())
   ;

int result = cmd.Execute(args);
Environment.Exit(result);
```

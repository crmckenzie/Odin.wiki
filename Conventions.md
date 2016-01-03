# Conventions

Odin-Commands is conventions-based. Conventions define the way command-line options will be interpreted and parsed.

The built-in conventions are:

* `[[HyphenCaseConvention]]`

|Route component|C# Name|Hyphen-cased Name|
|---|---|---|
|Sub Command|MySubCommand|my-sub|
|Action|MyMethod|my-method|
|Parameter|SomeParameterValue|--some-parameter-value|
|Negative Boolean Parmaeter|Switch|--no-switch|
|Parameter Using Alias|v|-v|

Odin-Commands provides 2 other out-of-the box conventions implementations:

* `SlashColonConvention`

|Route component|C# Name|Hyphen-cased Name|
|---|---|---|
|Sub Command|MySubCommand|MySub|
|Action|MyMethod|MyMethod|
|Parameter|SomeParameterValue|/SomeParameterValue:Value|
|Negative Boolean Parmaeter|Switch|/no-Switch|
|Parameter Using Alias|v|/v:value|

* `SlashEqualsConvention`

|Route component|C# Name|Hyphen-cased Name|
|---|---|---|
|Sub Command|MySubCommand|MySub|
|Action|MyMethod|MyMethod|
|Parameter|SomeParameterValue|/SomeParameterValue=Value|
|Negative Boolean Parmaeter|Switch|/no-Switch|
|Parameter Using Alias|v|/v=value|


## Implementing Custom Conventions

Conventions are defined by 2 interfaces:

 * `Odin.Configuration.IConventions`
 * `Odin.Configuration.IParser`

When you implement a convention, you take complete responsibility for interpreting and parsing the tokens.

## Using an Alternative Convention

 You can configure your the command at the root of your command tree to use an alternative convention.

 **Example**

 ```csharp
 var cmd = new MyCustomCommand()
    .Use(new MyCustomConvention())
    ;

int result = cmd.Execute(args);
Environment.Exit(result);
 ```

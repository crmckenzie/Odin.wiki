# Implementing a Custom Parser

Custom parsers have 2 requirements. They must

1) Implement `Odin.Parsing.IParser`
2) Provide a constructor that takes a single argument of type `Odin.ParameterValue`

## Implementing IParser

The IParser interface is as follows:

```csharp

/// <summary>
/// Interface for parsers.
/// </summary>
public interface IParser
{
    /// <summary>
    /// Returns a  <see cref="ParseResult"/> for a range of tokens beginning at position i.
    /// </summary>
    /// <param name="tokens">The complete list of tokens that initiated the command.</param>
    /// <param name="i">The current parsing position in the tokens list.</param>
    /// <returns></returns>
    ParseResult Parse(string[] tokens, int i);
}

/// <summary>
/// The result of a parameter value parsing attempt.
/// </summary>
public class ParseResult
{
    /// <summary>
    /// Gets or sets the parsed value.
    /// </summary>
    public object Value { get; set; }

    /// <summary>
    /// Gets or sets the number of tokens processed.
    /// </summary>
    public int TokensProcessed { get; set; }
}

```

When implementing the `Parse` method it is important to store the parsed value on the `ParseResult.Value` property. Since the number of tokens that make up a value can be variable, you must also indicate the number of tokens processed.

**Examples**

|Tokens|Value|Tokens Processed|
|---|---|---|
|--switch --nextarg|true|1|
|--arg fredbob --nextarg|fredbob|2|
|--filenames file1 file2 file3 --nextarg|[file1,file2,file3]|4|

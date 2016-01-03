# Testability

The routing and parsing behavior of the command tree can be tested
without invoking commands.

**Example Test from Odin.Tests**

```csharp
[Test]
public void OnlyActionMethodsAreInterpretedAsActions()
{
    // Given
    var args = new[] { "NotAnAction" };

    // When
    var result = this.Subject.GenerateInvocation(args);

    // Then
    result.ShouldNotBeNull();
    result.Name.ShouldBe("do-something");
    result.ParameterValues[0].Value.ShouldBe("NotAnAction");
    result.ParameterValues[1].Value.ShouldBe(Type.Missing);
    result.ParameterValues[2].Value.ShouldBe(Type.Missing);
}
```

## Framework
We use xUnit for test execution: https://xunit.github.io/

## Structure
Unit tests should have these structure (including the comments):

```
// Arrange
[Code]

// Act
[Code]

// Assert
[Code]
```
## Naming
Each test should be named after this schema:

```
[MethodToTest]_[ExpectedBehavior]
```
If you want you can add a third block in between them with your input.
# Code Analyzers
For all projects who are not for tests we have the code analyzes activated with a custom set of rules. You can find the file under https://github.com/MoneyFox/MoneyFox/tree/master/Settings/MoneyFox.ruleset

Please ensure you fixed all warnings it shows you before you submit a pullrequest.

# Resharper
We have a resharper settings file with the style we use for development. You find it here: https://github.com/MoneyFox/MoneyFox/tree/master/Settings/resharper_settings.DotSettings.

# Code Style
We are oriented mostly on the recommended code style for c# who comes setup with Visual Studio.

# Code documentation
We want that all developer can spend as much time as possible on improve the application and as less as possible in reading and trying to understand existing code. To support that we want to have a well structured and well documented code. The rule of thumb is as much documentation as needed, as less as possible.

Our code ruleset requires to have a code documentation on every public endpoint (e.g. methods, classes, etc.).

If you have an Class wo implements an interface and the documentation for the implementation and the interface are the same, you can do it according to this example:

```
/// <summary>
///     Definition of a worker object.
/// </summary>
public interface IWorker
{
    /// <summary>
    ///     This Method will do something.
    /// </summary>
    void DoSomething();
}


/// <inheritdoc />
public class Work : IWorker
{
    /// <inheritdoc />
    public void DoSomething()
    {
        // Do it here
    }
}
```

This reduces duplicated code documentation, enables intellisense support and fulfills the ruleset.

# Documentation
Mostly we will rely on the documentation in the code. If however you introduce a big feature with a lot of changes who is too complex to just document in code, it is much appreciated to have some high level documentation here in our wiki. Again, the rule is: as much as needed, as less as possible
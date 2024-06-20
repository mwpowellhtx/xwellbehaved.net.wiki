_xWellBehaved.net_ allows the passing of example values for the parameters in a scenario method.

This is equivalent to [_Cucumber Scenario Outlines_](https://github.com/cucumber/cucumber/wiki/Scenario-Outlines) and works in a similar manner to _xUnit.net_ `[Theory]` attribute for data driven testing.

```csharp
[Scenario
    , Example(1, 2, 3)
    , Example(2, 3, 5)]
public void Addition(int x, int y, int expected, int actual, Calculator calculator)
{
    $"Given a number {x}".x(() => { });

    $"Given a number {y}".x(() => { });

    $"Given an expected result {expected}".x(() => { });

    "And given calculator".x(() => calculator = new Calculator());

    "When x plus y".x(() => actual = calculator.AssertNotNull().Add(x, y));

    "Then actual equal to expected".x(() => actual.AssertEqual(expected));
}
```

YMMV; all scenarios are committed to source and may be verified independently, [_including output to show for it_](https://github.com/mwpowellhtx/xwellbehaved.net/tree/master/assets/wiki/reports/Test.Xwellbehaved.Samples.dll.WithExamples.html). We ran the following command from the output directory:

```
dotnet ..\..\..\..\packages\xunit.runner.console\2.4.1\tools\netcoreapp2.0\xunit.console.dll Test.Xwellbehaved.Samples.dll -class "Xwellbehaved.DebuggingScenariosWithExamples" -verbose -html Test.Xwellbehaved.Samples.dll.WithExamples.html
```

Results in this output:

![xUnit.net console examples output](https://raw.githubusercontent.com/mwpowellhtx/xwellbehaved.net/master/assets/wiki/images/234ebb9d-df57-4935-a3ce-6ee193ba018b.png)

There are few things to note here:
* Each parameter which does not have a corresponding example value, based purely on number of values/parameters, continues to have its default value passed; `null` for reference types and zero values for value types.
* You are not limited to using only the `[Example]` attribute for providing values. Any attribute which derives from the _xUnit.net_ `DataAttribute` will also work, including xUnit.net's own `[ClassData]` and `[MemberData]`.
* Each `[Example]` decoration effectively generates a new scenario.

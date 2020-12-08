- Ensure you are able to execute [xUnit.net](https://xunit.github.io) tests, in _Visual Studio_ or your environment of choice
- Create a new class library project and add a reference to [xWellBehaved.net](https://nuget.org/packages/Xwellbehaved)
- Add the following code to a class file in your project:

```CSharp
namespace Xwellbehaved
{
    using Xunit;
    using Xunit.Abstractions;

    public class DebuggingScenarios : CalculatorFeature
    {
        public DebuggingScenarios(ITestOutputHelper outputHelper)
            : base(outputHelper)
        {
        }

        [Scenario]
        public virtual void Addition(int x, int y, int expected, int actual, Calculator calculator)
        {
            "Let x equal to 1".x(() => x = 1);

            "Let y equal to 2".x(() => y = 2);

            "Let expected equal to 3".x(() => expected = 3);

            "And given calculator".x(() => calculator = new Calculator());

            "When x plus y".x(() => actual = calculator.AssertNotNull().Add(x, y));

            "Then actual equal to expected".x(() => actual.AssertEqual(expected));
        }
    }
}
```

- Execute the scenario in exactly the same way you would normally execute an xUnit.net `Fact` or `Theory`

[Voilà](https://dictionary.com/browse/voila)! You just wrote and ran your first _xWellBehaved.net_ scenario. You will see that five successful tests will have run: one for each step in the scenario.

For more information, see [[Writing scenarios]] and [[Running scenarios]].
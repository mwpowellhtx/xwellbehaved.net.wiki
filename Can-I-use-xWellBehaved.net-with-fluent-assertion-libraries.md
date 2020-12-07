Of course!

You can use any fluent assertion library you like with _xBehave.net_.

The _xBehave.net_ recommendation is [FluentAssertions](https://github.com/dennisdoomen/FluentAssertions).

```CSharp
using FluentAssertions;

public class CalculatorFeature
{
    [Scenario]
    public void Addition(int x, int y, Calculator calculator, int answer)
    {
        "Given the number 1".x(() => x = 1);

        "And the number 2".x(() => y = 2);

        "And a calculator".x(() => calculator = new Calculator());

        "When I add the numbers together".x(() => answer = calculator.Add(x, y));

        "Then the answer is 3".x(() => answer.Should().Be(3));
    }
}
```

We here with _xWellBehaved.net_ are partial to our own [xunit.fluently.assert](https://nuget.org/packages/xunit.fluently.assert) and [related packages](https://github.com/mwpowellhtx/Xunit.Fluently), since, after all, we wrote them!

```CSharp
public class CalculatorFeature
{
    using Xunit;

    [Scenario]
    public void Addition(int x, int y, Calculator calculator, int answer)
    {
        "Given the number 1".x(() => x = 1);

        "And the number 2".x(() => y = 2);

        "And a calculator".x(() => calculator = new Calculator());

        "When I add the numbers together".x(() => answer = calculator.AssertNotNull().Add(x, y));
        //           String together fluent assertions such as these: ^^^^^^^^^^^^^^^

        "Then the answer is 3".x(() => answer.AssertTrue(x => x > 0).AssertEquals(3));
        //          And more fluent chaining: ^^^^^^^^^^^^^^^^^^^^^^.^^^^^^^^^^^^^^^
    }
}
```

Shameless plug, We think the added benefit of our approach is that we do not beat around any bushes with fluent syntax, we get in, make an assertion, and get out, while also affording an opportunity for you to return the subject under test for subsequent fluent usage. With a few exceptions, assertions involving `object`, for instance, this is predominantly the case. Of course, the examples above are all a bit contrived, and are there illustration only.

However, again, you are free to run with what you know.
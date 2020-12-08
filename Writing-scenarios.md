The vocabulary of an _xWellBehaved.net_ scenario is very similar to a [Cucumber](http://cukes.info) scenario. Their anatomy, however, is rather different. An _xWellBehaved.net_ scenario is contained completely in code.

The basic anatomy of an _xWellBehaved.net_ scenario is:

* A containing assembly
* A containing type (e.g. C# class)
* A scenario (e.g. C# method)
* Some steps (e.g. delegates defined inside a C# method)

A containing assembly contains the tests for the features or specs of your system under test (SUT). For example, if the library you want to test is named `Widgets`, you might create a library named `Widgets.Features` or `Widget.Specs` (see [[What kind of tests can I write using xWellBehaved.net]]). This is the equivalent of creating a test library using _[xUnit.net](https://xunit.net)_ or _[NUnit](https://nunit.org)_.

A containing type groups your scenarios together. For example, if one of your features is a calculator, you might create a class named `CalculatorFeature`. This is the equivalent of creating a test class to contain a set of _[xUnit.net](https://xunit.net)_ facts or _[NUnit](https://nunit.org)_ tests.

The name of your scenario should describe it adequately. For example, if you want to cover the scenario of adding numbers together with your calculator then you might name the scenario `Addition`.

The steps within a scenario contain the code which is executed during the scenario and are typically defined using the vocabulary of [Gherkin](https://github.com/cucumber/cucumber/wiki/Gherkin).

### Example
```CSharp
namespace Widgets
{
    public class Calculator
    {
        public int Add(int x, int y) => x + y;
    }
}
```

```CSharp
namespace Widgets.Features
{
    using Xunit;
    using Xwellbehaved;

    // In order to build complicated widgets
    // As a widget builder
    // I want a calculator for performing basic arithmetic
    public class DebuggingScenarios
    {
        [Scenario]
        public void Addition(int x, int y, int expected, Calculator calculator, int actual)
        {
            // NOTE: This is a simple example. You provide a simple `Action`
            // to the framework, and the framework wires it up for you. All
            // the usual language rules apply as method and class complexity
            // increase. That is entirely up to you to manage that complexity.

            "Given the number 1".x(() => x = 1);

            "And the number 2".x(() => y = 2);

            "And the expected 3".x(() => expected = 3);

            "And a calculator".x(() => calculator = new Calculator());

            "When I add the numbers together".x(() => actual = calculator.AssertNotNull().Add(x, y));

            "Then the answer is 3".x(() => actual.AssertEqual(expected));
        }
    }
}
```

Consider this scenario bit by bit.

### Feature Introduction

```CSharp
// In order to build complicated widgets
// As a widget builder
// I want a calculator for performing basic arithmetic
public class DebuggingScenarios { ... }
//           ^^^^^^^^^^^^^^^^^^
```

As in [Cucumber](https://github.com/cucumber/cucumber/wiki/Feature-Introduction), this is free text which is not parsed. Its purpose is to describe the feature to the reader. The name of the feature is the class name, which is the equivalent of the first line of a Cucumber feature introduction.

### Scenario Name
```CSharp
    [Scenario]
//  ^^^^^^^^^^
    public void Addition(int x, int y, int expected, Calculator calculator, int actual) { ... }
```

The `[Scenario]` attribute marks the method as a scenario and is the equivalent of the [xUnit.net](https://xunit.net) `[Fact]` and [NUnit](https://nunit.org) `[Test]` attributes. The name of the scenario is the method name.

### Parameters

The parameters of the scenario method are simply a convenient way of declaring the variables which will be used within the scenario steps. The method will be invoked with default values passed for each parameter, i.e. `null` for reference types and zero values for value types. You can also supply example values for these parameters for executing scenarios in a data-driven/_spec by example_ manner (see [[Debugging Scenarios with examples]]). If you do not want to declare your variables as parameters in this way, you can declare them within the scenario body instead.

```CSharp
[Scenario]
public void Addition()
{
    var x = 0;
    //  ^
    var y = 0;
    //  ^
    var expected = 0;
    //  ^^^^^^^^
    Calculator calculator = null;
    //         ^^^^^^^^^^
    var actual = 0;
    //  ^^^^^^
    ...
}
```

Which is actually closer to being accurate when you write this:

```CSharp
    int x = default;
//  ^^^     ^^^^^^^
    int y = default;
//  ^^^     ^^^^^^^
    int expected = default;
//  ^^^            ^^^^^^^
    Calculator calculator = default;
//  ^^^^^^^^^^              ^^^^^^^
    int actual = default;
//  ^^^          ^^^^^^^
```

### Steps

Lastly are the steps themselves. In this example, they are directly equivalent to [Cucumber steps](https://github.com/cucumber/cucumber/wiki/Given-When-Then). Like Cucumber, _xWellBehaved.net_ does not distinguish between each type of step. It is up to you to organize them as you see fit. You do not have to use the _Given_, _When_, _Then_ language. The names of the steps themselves are free text and you can choose to use any convention you like (see [[Step names]]). If you do not like the `x` method you can extend _xWellBehaved.net_ with your own methods (see [[Extending xWellBehaved.net]]).

**Warning**: Complexity is the name of the game, or, rather, managing that complexity. The key to writing good _xWellBehaved.net_ based unit test code is to recognize your step entry point as the launching point for any of your scenario test steps. What do we mean by that?

```CSharp
"This is your launching point, or, rather, the System.Action callback there in".x(() => { ... });
//                                                                                ^^^^^^^^^^^^^
```

All the usual language rules apply. So we could just as easily write something like the following.

```CSharp
void OnAnotherLaunchingPoint() { ... }
//   ^^^^^^^^^^^^^^^^^^^^^^^^^
"Another launching point".x(OnAnotherLaunchingPoint);
//                          ^^^^^^^^^^^^^^^^^^^^^^^
```

Accessing code apart from these entry points is dangerous and you will probably sustain access violations or similar rude behavior from the run time environment upon execution.

**Side note**: This guidance is especially accurate when accessing _xUnit.net_ furnished resources such as [`ITestOutputHelper`](https://xunit.net/docs/capturing-output#output-in-tests). It is critical that you do so within the context of the _xWellBehaved.net_ entry points.

We are [open to receiving feedback](https://github.com/mwpowellhtx/xwellbehaved.net/issues) that enhances the overall end user experience using our framework, of course. Feel free to also stop by and [offer us a handshake on Gitter](https://gitter.im/xwellbehaved/xwellbehaved.net).

For an explanation of what happens when you run a scenario, see [[Running scenarios]].
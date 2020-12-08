Since _xWellBehaved.net_ is an extension to _[xUnit.net](https://xunit.net)_, scenarios can be run using any tooling which is capable of running _xUnit.net_ tests.

This includes, but is not restricted to:

* [xUnit.net](https://xunit.github.io) runners
* [Console](https://nuget.org/packages/xunit.runner.console)
* [Visual Studio](https://nuget.org/packages/xunit.runner.visualstudio)
* [MSBuild](https://nuget.org/packages/xunit.runner.msbuild)
* [TestDriven.Net](https://testdriven.net)
* [ReSharper](https://jetbrains.com/resharper)
* [NCrunch](https://ncrunch.net)

When an _xWellBehaved.net_ scenario is executed, an _xUnit.net_ test is generated for each step in the scenario. The scenario only succeeds if every step succeeds.

As soon as one step fails, all remaining steps in the scenario are not executed and are reported as skipped.

### Output

If the example shown in [[Quickstart]] is executed using `xunit.console.exe`, the HTML output is as follows:

YMMV; all scenarios are committed to source and may be verified independently, [including output to show for it](https://github.com/mwpowellhtx/xwellbehaved.net/tree/master/assets/wiki/reports/Test.Xwellbehaved.Samples.dll.DebuggingScenarios.html). We ran the following command from the output directory:

```
dotnet ..\..\..\..\packages\xunit.runner.console\2.4.1\tools\netcoreapp2.0\xunit.console.dll Test.Xwellbehaved.Samples.dll -class "Xwellbehaved.DebuggingScenarios" -verbose -html Test.Xwellbehaved.Samples.dll.DebuggingScenarios.html
```

![xUnit.net console output](https://raw.githubusercontent.com/mwpowellhtx/xwellbehaved.net/master/assets/wiki/images/cd5262f9-9a99-4639-a11a-79b6b79278ba.png)

Depending on how your test runner works, you may have an equivalent output in a GUI or in the _Visual Studio_ console.

The name of each test command consists of the containing type name, scenario name, a number used for ordering the output (see below) and the step description.

### Failure

If a step fails, you will see a message identifying that step and all subsequent steps will be skipped.

YMMV; all scenarios are committed to source and may be verified independently, [including output to show for it](https://github.com/mwpowellhtx/xwellbehaved.net/tree/master/assets/wiki/reports/Test.Xwellbehaved.Samples.dll.IncorrectResult.html). We ran the following command from the output directory:

```
dotnet ..\..\..\..\packages\xunit.runner.console\2.4.1\tools\netcoreapp2.0\xunit.console.dll Test.Xwellbehaved.Samples.dll -class "Xwellbehaved.DebuggingScenariosIncorrectResult" -verbose -html Test.Xwellbehaved.Samples.dll.xunit.html
```

![xUnit.net console output failure](https://raw.githubusercontent.com/mwpowellhtx/xwellbehaved.net/master/assets/wiki/images/c61fdde0-7e36-46df-ac1f-273c0d8d1754;2.png)

### Ordering number

The ordering number is used to order steps in the test output. It starts at `1` and increments for each step in the scenario. It is shown with a single leading zero so that up to 99 steps are ordered correctly within a scenario.
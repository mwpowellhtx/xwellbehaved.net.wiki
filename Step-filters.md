When running a scenario, _xWellBehaved.net_ gathers the definitions of the steps in the scenario and runs them in sequence. To customize this sequence of steps, you have the ability to define custom step filter attributes.

```CSharp
public sealed class MyFilterAttribute : Attribute, IFilter<IStepDefinition>
{
    public IEnumerable<IStepDefinition> Filter(IEnumerable<IStepDefinition> steps) { ... }
}

public class MyFeature
{
    [Scenario, MyFilter]
    public void Scenario()
    {
        "Given something".x(() => ...);

        "When something".x(() => ...);

        "Then something".x(() => ...);
    }
}
```

Before the steps are run, _xWellBehaved.net_ will identify all custom filter attributes which implement `IFilter<IStepDefinition>`. The sequence of steps will be passed through each filter in turn. _xWellBehaved.net_ will then run the sequence of steps returned at the end of this pipeline. You may declare your attributes at the assembly, type or method level. _xWellBehaved.net_ will find them and apply them in that order. If multiple filters are declared at any of those levels, _xWellBehaved.net_ will apply them in the order it finds them in the compiled assembly.

For example, you may want to define a filter which ensures that, after the first step beginning with `"Then ..."` has run, all subsequent steps are always run, regardless of whether a step fails:

```CSharp
public sealed class ContinueAfterThenAttribute : Attribute, IFilter<IStepDefinition>
{
    public IEnumerable<IStepDefinition> Filter(IEnumerable<IStepDefinition> steps)
    {
        foreach (var step in steps)
        {
            if (step.Text.StartsWith("Then ", StringComparison.OrdinalIgnoreCase))
            //                        ^^^^^
            {
                step.OnFailure(RemainingSteps.Run);
                //             ^^^^^^^^^^^^^^^^^^
            }

            yield return step;
        }
    }
}

public class ScenarioWithContinueAfterThen
{
    [Scenario, ContinueAfterThen]
    public void Scenario()
    {
        "Given something".x(() => { });

        "When something".x(() => { });

        "Then something".x(() => throw new InvalidOperationException());
    //   ^^^^^                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

        "And something".x(() => { });

        "And something else".x(() => { });
    }
}
```

In this example, the steps `"And something"` and `"And something else"` will be run, even though `"Then something"` fails, because they are _after_ the first step beginning with `"Then ..."`.
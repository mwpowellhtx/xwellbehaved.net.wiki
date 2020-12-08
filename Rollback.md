**Caveat**: _xBehave.net_ calls these `.Teardown(...)`, however, in order to avoid confusion with the additional `TearDownAttribute`, we here with _xWellBehaved.net_ have chosen to rename these `.Rollback(...)`. Although at core the behavior is still the same.

_xWellBehaved.net_ provides an easy way to ensure the execution of _rollback_, so to speak, state of the unit test after execution of a scenario.

This is done by simply providing a _rollback callback_ to the `.Rollback(...)` extension method. The _callback_ is then registered by _xWellBehaved.net_ for execution immediately after all the steps in the scenario have been executed. _xWellBehaved.net_ also guarantees execution of the callback in the event of unhandled exceptions, rather like _C#_ `using` or `try catch [finally]` blocks.

If you have multiple _callbacks_ registered in a scenario, they will be executed in reverse order, rather like a unwinding series of nested _C#_ `using` or `try catch [finally]` blocks.

For instance, let us imagine our `Calculator` is some bizarre steampunk museum piece which needs careful cooling down after usage.

```CSharp
[Scenario]
public void Addition(int x, int y, Calculator calculator, int answer)
{
    "Given the number 1".x(() => x = 1);

    "And the number 2".x(() => y = 2);

    "And a calculator".x(() => calculator = new Calculator()).Rollback(() => calculator.CoolDown());
    //                                                                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^

    "When I add the numbers together".x(() => answer = calculator.AssertNotNull().Add(x, y));

    "Then the answer is 3".x(() => answer.AssertEqual(3));
}
```
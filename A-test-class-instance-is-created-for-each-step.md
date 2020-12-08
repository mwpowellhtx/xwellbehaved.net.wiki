**This issue affects 1.x versions only. It does not affect versions 2.x and above.**

Note that we mention it here for historial _xBehave.net_ reasons only, since _xWellBehaved.net_ derived from the root project well after this was resolved.

In _xBehave.net_ version 1.x, an instance of the test class (if it is not `static`) is created once before the scenario is executed and all the steps are executed in the context of that instance.

The _xUnit.net_ runner also creates an instance of the test class before each step is executed. These per-step instances are not used for anything and are superfluous.

However, if the construction of your test class induces static side effects, you may experience issues. The recommendation is to use [[Backgrounds]] to create common contexts for your scenarios instead of test class constructors (see also: [An instance of the test class is created for every step](https://github.com/xbehave/xbehave.net/issues/187)).

Thanks to [George Hemmings](https://github.com/georgehemmings) for spotting this issue.
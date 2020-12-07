The package dependencies are as follows:

```
Xwellbehaved
    │
    ├ Xwellbehaved.Core
    │     └ xunit.core
    │
    └ xunit
          ├ xunit.analyzers
          ├ xunit.assert
          ├ xunit.core
          └ ...
```

If you want to use _xWellBehaved.net_ together with everything _xUnit.net_ has to offer (including assertion, analyzers, etc.), install the [Xwellbehaved package](https://nuget.org/packages/Xwellbehaved).

If you want to choose your own assertion package, or your own analyzer, etc, then simply install the [Xwellbehaved.Core package](https://nuget.org/packages/Xwellbehaved.Core).
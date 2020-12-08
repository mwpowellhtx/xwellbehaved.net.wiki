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

![xWellBehaved.net package dependencies](https://raw.githubusercontent.com/mwpowellhtx/xwellbehaved.net/master/assets/wiki/images/0f67f2a2-5e8c-4250-bbc2-9b3ce00fa69c.png)

If you want to use _xWellBehaved.net_ together with everything _xUnit.net_ has to offer (including assertion, analyzers, etc.), install the [Xwellbehaved package](https://nuget.org/packages/Xwellbehaved).

If you want to choose your own assertion package, or your own analyzer, etc, then simply install the [Xwellbehaved.Core package](https://nuget.org/packages/Xwellbehaved.Core).
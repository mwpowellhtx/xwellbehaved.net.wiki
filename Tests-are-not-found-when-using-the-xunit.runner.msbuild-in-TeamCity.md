**This issue affects 2.x versions only. It does not affect versions 1.x and below.**

It has been reported that, when using the [`xunit.runner.msbuild`](https://nuget.org/packages/xunit.runner.msbuild) package, tests written using _xBehave.net_ `v2.0` and above are sometimes not found when building on _[TeamCity](https://jetbrains.com/teamcity)_.

The solution for this is to include an explicit build step to _restore the NuGet packages_ for your solution before building the solution itself.

Note that since _xWellBehaved.net_ derives from the core _xBehave.net_ behavior, we here with _xWellBehaved.net_ have no reason to expect that the experience would be an different.
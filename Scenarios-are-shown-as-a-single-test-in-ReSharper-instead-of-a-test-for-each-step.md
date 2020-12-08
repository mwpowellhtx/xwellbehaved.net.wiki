Instead of this:

![ReSharper instead of this](https://raw.githubusercontent.com/mwpowellhtx/xwellbehaved.net/master/assets/wiki/images/84e10420-7ca6-40a6-b3a3-342d1726fd74.png)

You see this:

![ReSharper will see this](https://raw.githubusercontent.com/mwpowellhtx/xwellbehaved.net/master/assets/wiki/images/d78dea1b-1b7e-4c22-b588-db0c3a2daf0c.png)

This is a [known bug in older versions of ReSharper](https://youtrack.jetbrains.com/issue/RSRP-464565). The bug was fixed in [ReSharper 2017.3](https://github.com/xbehave/xbehave.net/issues/373#issuecomment-339154398) according to the _xBehave.net_ issue.

You will only encounter this _ReSharper_ bug if your test project is using the new _"SDK style"_ _C#_ or _VB_ projects which were introduced in _Visual Studio 2017_ / _MSBuild 15_. If you are using the old-style projects, then you are not affected.
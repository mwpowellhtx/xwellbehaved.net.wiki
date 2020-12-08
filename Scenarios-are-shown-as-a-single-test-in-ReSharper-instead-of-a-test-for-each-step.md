Instead of this:

![image](https://raw.githubusercontent.com/mwpowellhtx/xwellbehaved.net/master/assets/wiki/images/31703944-426350a6-b3df-11e7-9d0a-5d9993171849.png)

You see this:

![image](https://raw.githubusercontent.com/mwpowellhtx/xwellbehaved.net/master/assets/wiki/images/31703926-312481ca-b3df-11e7-9dda-52740faff31d.png)

This is a [known bug in older versions of ReSharper](https://youtrack.jetbrains.com/issue/RSRP-464565). The bug was fixed in [ReSharper 2017.3](https://github.com/xbehave/xbehave.net/issues/373#issuecomment-339154398) according to the _xBehave.net_ issue.

You will only encounter this _ReSharper_ bug if your test project is using the new _"SDK style"_ _C#_ or _VB_ projects which were introduced in _Visual Studio 2017_ / _MSBuild 15_. If you are using the old-style projects, then you are not affected.
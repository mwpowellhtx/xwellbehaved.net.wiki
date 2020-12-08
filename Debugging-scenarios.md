There is nothing special about an _xWellBehaved.net_ scenario with respect to debugging. You can use all your usual debugging tools, such as break points, stepping, etc.

However, it is important to recall that the test author defines step entry points, the entry points of which are of interest to you while debugging. The actual specifications themselves are of little to no interest, outside of defining meaningful, easy to recognize steps.

### The incorrect way to debug

A common mistake is to put a break point on an entire step statement like so:

![image](https://github.com/mwpowellhtx/xwellbehaved.net/blob/master/assets/wiki/images/4e6432d6-9af8-11e6-9b2d-26d768db8477.png)

When you hit this break point, the values of `x` and `y` will be `0` because none of the steps have been executed yet, including the step you are attempting to debug:

![image](https://github.com/mwpowellhtx/xwellbehaved.net/blob/master/assets/wiki/images/ac477516-9b57-11e6-918a-07b14fa3c6ff.png)

### The correct way to debug

Put your break point on a statement in the _body_ of a step like so:

![image](https://github.com/mwpowellhtx/xwellbehaved.net/blob/master/assets/wiki/images/64fa1a56-9af8-11e6-9828-ef28168027f1.png)

When you hit this break point, the values of `x` and `y` will be `1` and `2` because the previous steps have been executed, and the step you are attempting to debug is being executed:

![image](https://github.com/mwpowellhtx/xwellbehaved.net/blob/master/assets/wiki/images/af353f92-9af8-11e6-8af7-e92a8581a008.png)

### Source stepping

From _xBehave.net_ version 2.2+, including the beginning of _xWellBehaved.net_, both support source stepping via [SourceLink](https://github.com/dotnet/sourcelink). To set this up in Visual Studio, follow the [Example](https://github.com/dotnet/sourcelink/tree/master/docs#example).
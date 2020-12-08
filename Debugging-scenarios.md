There is nothing special about an _xWellBehaved.net_ scenario with respect to debugging. You can use all your usual debugging tools, such as break points, stepping, etc.

However, it is important to recall that the test author defines step entry points, the entry points of which are of interest to you while debugging. The actual specifications themselves are of little to no interest, outside of defining meaningful, easy to recognize steps.

### The incorrect way to debug

A common mistake is to put a break point on an entire step statement like so:

![Incorrectly placed breakpoint](https://github.com/mwpowellhtx/xwellbehaved.net/blob/master/assets/wiki/images/1b2418ab-58cd-4f5c-a0a4-16bf6279a5dd;2.png)

When you hit this break point, the values of `x` and `y` will be `0` because none of the steps have been executed yet, including the step you are attempting to debug:

![Debugging an incorrectly placed breakpoint](https://github.com/mwpowellhtx/xwellbehaved.net/blob/master/assets/wiki/images/3a5b0a83-b3da-4fbd-a4fc-9d02d88da425;3.png)

### The correct way to debug

Put your break point on a statement in the _body_ of a step like so:

![Correctly placed breakpoint](https://github.com/mwpowellhtx/xwellbehaved.net/blob/master/assets/wiki/images/fcdcea37-c307-4e5e-9ab5-39b9be45e474;2.png)

When you hit this break point, the values of `x` and `y` will be `1` and `2` because the previous steps have been executed, and the step you are attempting to debug is being executed:

![Debugging a correctly placed breakpoint](https://github.com/mwpowellhtx/xwellbehaved.net/blob/master/assets/wiki/images/040bceb2-8485-4738-9aad-44af9b941516;3.png)

### Source stepping

From _xBehave.net_ version 2.2+, including the beginning of _xWellBehaved.net_, both support source stepping via [SourceLink](https://github.com/dotnet/sourcelink). To set this up in Visual Studio, follow the [Example](https://github.com/dotnet/sourcelink/tree/master/docs#example).
### NCrunch

_NCrunch_ works fine with _xBehave.net_, so we assume the same for _xWellBehaved.net_, however there are a few things to note: 

- There is a minor coverage indicator issue when a scenario has a failing step. The coverage indicators are still readable and the line which is the source of the exception is highlighted correctly, but there are some extraneous failure indicators in non-failing steps. 

- Also bear in mind that given _NCrunch_ separates the _discovery_ and _execution_ of tests and is therefore unable to show a separate indicator for each step within a scenario, regarding each scenario, including all examples, as a single test.

We consider these as minor annoyances and we do not hesitate to recommend the use of _NCrunch_ with _xWellBehaved.net_.

### ContinuousTests a.k.a MightyMoose a.k.a AutoTest

_YMMV_. Adding a vanilla _xUnit.test_ (see _NCrunch_) seemed to at least partially allow _CT_/_MM_/_AT_ to recognize the assembly; but it then seemed to get confused by the coverage indicated by the _xBehave.net_ scenarios. There seem to be issues to address in _CT_/_MM_/_AT_ before it is useable with _xBehave.net_. At the time of writing it is not recommended to use _CT_/_MM_/_AT_ with _xBehave.net_.

Again, since _xWellBehaved.net_ is a derivative of the _xBehave.net_ baseline, we assume that these same experiences hold true. Let us just say we have no reason to expect the experience would be any different at the time of this writing.
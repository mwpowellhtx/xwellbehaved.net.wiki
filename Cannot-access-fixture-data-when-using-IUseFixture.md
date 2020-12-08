**This issue affects 1.x versions only. It does not affect versions 2.x and above.**

Note that we mention it here for historial _xBehave.net_ reasons only, since _xWellBehaved.net_ derived from the root project well after this was resolved.

A [bug](https://github.com/xbehave/xbehave.net/issues/87) was raised for this but it will not be fixed.

The workaround is to make the field which stores your fixture data `static`, e.g.:

```csharp
public class MyFeature : IUseFixture<MyFixture>
{
    public void SetFixture(MyFixture myFixture)
    {
        this.MyFixture = myFixture;
    }

    private static MyFixture MyFixture { get; set; }

    [Scenario]
    public void MyScenario()
    {
        "Given my fixture".f(() => { });

        "When...".f(() => ...);

        "Then...".f(() => ...);
    }
}
```
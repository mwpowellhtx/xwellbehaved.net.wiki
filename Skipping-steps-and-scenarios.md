In the event you want to commit an unfinished scenario, in order to keep your test suite green, you may want to temporarily skip a step within a scenario:

```CSharp
[Scenario]
public void Addition(int x, int y, Calculator calculator, int answer)
{
    "Given the number 1".x(() => x = 1);

    "And the number 2".x(() => y = 2);

    "And a calculator".x(() => calculator = new Calculator());

    "When I add the numbers together".x(() => answer = calculator.AssertNotNull().Add(x, y));

    "Then the answer is 3".x(() => answer.AssertEqual(3)).Skip("Almost but not quite working...");
    //                                                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
}
```

Or perhaps things are so bad right now you need to temporarily skip an entire scenario:

```CSharp
[Scenario(Skip = "It is all blown up")]
//        ^^^^^^^^^^^^^^^^^^^^^^^^^^^
public void Addition(int x, int y, Calculator calculator, int answer)
{
    "Given the number 1".x(() => x = 1);

    "And the number 2".x(() => y = 2);

    "And a calculator".x(() => calculator = new Calculator());

    "When I add the numbers together".x(() => answer = calculator.AssertNotNull().Add(x, y));

    "Then the answer is 3".x(() => answer.AssertEqual(3));
}
```

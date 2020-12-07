Like [Cucumber](https://github.com/cucumber/cucumber/wiki/Given-When-Then), _xWellBehaved.net_ does not make any distinction between _Given_, _When_, _Then_, _And_, and _But_ steps.

```CSharp
"Given the number 1".x(() => x = 1);

"And the number 2".x(() => y = 2);

"And a calculator".x(() => calculator = new Calculator());

"When I add the numbers together".x(() => answer = calculator.Add(x, y));

"Then the answer is 3".x(() => Assert.Equal(3, answer));
```

Instead of using _Given_, _When_, _Then_, you may choose to use another vocabulary, such as the _[Arrange, Act, Assert](https://wiki.c2.com/?ArrangeActAssert)_ pattern for organizing _[Unit Test](https://wiki.c2.com/?UnitTest)_ code in methods.

```CSharp
"Arrange 1"x(() => x = 1);

"Arrange 2".x(() => y = 2);

"Arrange calculator".x(() => calculator = new Calculator());

"Act".x(() => answer = calculator.Add(x, y));

"Assert".x(() => Assert.Equal(3, answer));
```

Or _[xSpec](https://github.com/xspec/xspec)_ style:

```CSharp
"Establish 1".x(() => x = 1);

"Establish 2".x(() => y = 2);

"Establish calculator".x(() => calculator = new Calculator());

"Because I add the numbers together".x(() => answer = calculator.Add(x, y));

"It answers 3".x(() => Assert.Equal(3, answer));
```

You [[can even extend|Extending xWellBehaved.net]] _xWellBehaved.net_ with method and attribute names which are better suited to your chosen vocabulary.
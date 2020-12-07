Of course!

You can use any isolation library you like with _xWellBehaved.net_.

The _xBehave.net_ recommendation is [FakeItEasy](https://fakeiteasy.github.io). We here with _xWellBehaved.net_ do not have enough information to recommend differently, and would simply encourage you to run with what you know.

```CSharp
using FakeItEasy;

public class CandyShopFeature
{
    [Scenario]
    public void BuyingCandy(ICandy lollipop, ICandyShop shop, SweetTooth developer)
    {
        "Given a shop with a top selling candy".x(() =>
        {
            lollipop = A.Fake<ICandy>();
            shop = A.Fake<ICandyShop>();
            A.CallTo(() => shop.GetTopSellingCandy()).Returns(lollipop);
        });

        "And a sweet tooth developer".x(() => developer = new SweetTooth());

        "When the developer buys the tastiest candy from the shop".x(
            () => developer.BuyTastiestCandy(shop)
        );

        "Then the developer should have bought the top selling candy".x(
            () => A.CallTo(() => shop.BuyCandy(lollipop)).MustHaveHappened()
        );
    }
}
```
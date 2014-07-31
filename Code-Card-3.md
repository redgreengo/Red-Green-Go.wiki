# Code Card 3

_The simplest way to make one test case pass is often to hard-code its expected result as the return value._

When we have just one test case to pass (in our first red-green-green cycle), all we know about the requirements for the system is that it should return the value (or objects) expected by the test.  For example, if we have the following test:

```java
Product fridge = new Fridge();
fridge.setPurchasePrice(new Pounds(100,00));
assertThat(amountOfPurchaseTaxDueOn(fridge), is(new Pounds(17, 50)));
```

What is the simplest possible implementation of <source lang="java">amountOfPurchaseDueOn()</source> that will make this single test pass?

The answer is the following:

```java
public Money amountOfPurchaseTaxDueOn(Product product) {
     return new Pounds(17, 50);
}
```

If this implementation seems overly simplistic, you are right --- compared with the specification for the full system, it is indeed far too simplistic and incomplete.  But, compared with the specification as it currently stands (containing just this one test), this implementation does everything that is required.

But, it does indicate a problem with the code we have written.  If a simple implementation like this can satisfy our test suite, then the problem (from a TDD point of view) is not with the production code but with the test suite.  We need to add more tests, to force us to write the more complex implementation that our understanding of the domain tells us is needed.


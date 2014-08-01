# Refactoring Card 6 

_Duplicated code can indicate a missing design concept.  Keep code readable and flexible by wrapping and removing duplicated code using helper methods._

It is a long standing principle in software design that duplicated code is a "bad thing".  The reasons for this are easy to see.  When code that is duplicated across several parts of a software system must change, we rely on the developers knowing about (or being able to find) all the copies of the code, and changing them all consistently.  This (it turns out) is quite a big ask!  And if some copies are changed while others are not, the behaviour of the software system becomes erratic and hard to predict, with all kinds of expensive consequences.

Therefore, developers today work hard to make sure that all required  behaviour is implemented in one and only one place in the code.  That way, when it changes, we only have to update one piece of code.  All other code that needs this behaviour will invoke the changed (single) version, and the system's behaviour will be consistent.

In TDD, duplication of code has another, slightly different role.  In TDD, we don't worry about avoiding duplication up front so much.  In fact, during the coding step, we are allowed to duplicate code, if this means we get back to our green test suite quickly.  Then, in the refactoring step, we look for these instances of duplication to tell us when domain concepts are hiding in the code, waiting to be made explicit.  In this way, we follow the trail of duplication to help us identify these concepts, and then we make them visible.  This can be done by defining a brand new class, or a new instance of a class, a new field or method on a class.


The maxim on this guidance card refers to a particular technique for removing duplication, which is to wrap the duplicated code within a helper method, and to replace it with calls to that method.

This is a straightforward process in most modern IDEs.  Check the refactoring method for a "Create/Make method" option.  You'll need to start by selecting the code you want to wrap within the helper method.  Then select the refactoring option, and compete the short form that follows.

The name of the helper method should be chosen to be as readable as possible.  Usually, this will mean giving the helper method a name that describes the domain concept that it corresponds to.


## Can you Give an Example? 

Sure.  Let's see this technique in action.  Suppose we have some code that supports an e-commerce system.  The code to add a product to the basket first checks to see whether the customer is a member of the loyalty card programme, and if so whether he or she might qualify for a discount on this product.  The same check is made when the quantity of the product ordered is updated.  And a similar check is made when a customer is removed from the loyalty card scheme, to find out which (if any) open orders might need to have discounts removed.

While refactoring, we spot that each of these methods is calling more or less the same code to make this for discount eligibility.  We use our IDEs refactoring menu to extract a method from one of the duplicated cases, and create the new method.  We have to think about what to call it and where to put it.  We decide to put the new method on the Customer class, and to give it the following signature:

`List<Discount> applicableDiscounts(Product product)`

When we are happy that no tests are broken with this first replacement, we go on to replace the code in the other two methods, with the new method (retesting the complete test suite, of course, to check for any unexpected regressions).

Performing this refactoring made us see that we needed a new object class (the Discount class), and that it should link customers and products.  In removing the duplication, our understanding of the domain has grown just a tiny bit, moving us one step closer to our finished system.


## Do We Need to Worry About Duplication in Test Cases?

Absolutely.  Test code is code too, as the maxim goes.  Duplication in test case code has one very specific negative effect, that we want to avoid if at all possible: it makes tests brittle.  This means that small changes to the production code interface and design have the effect of breaking large numbers of tests at time.  When we remove duplicated test code, however, the changes that are needed are localised to the new helper method.  Many tests will fail, still, but we can diagnose the source of the problem as being somewhere within the helper method.  One quick fix there and all the tests should run again.
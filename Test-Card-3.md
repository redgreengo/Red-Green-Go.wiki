# Test Card 3
_For the next test case, write the simplest test you can think of that will fail against the current production code._

Recall that our aim when using test-driven development is to break the development process down into very fine-grained steps.  We want to grow the functionality that is implemented by the production code in increments that are so small that we stand a good chance of getting them more or less right first time.  Adding a sequence of these tiny increments together creates a more complex artefact, that we might have struggled to implement correctly in one go.

When we write a new test case in the "red" step of the red-green-green cycle, that test is a description of the increment in functionality that we plan to make next.  It sets both the direction and the scale of the change we plan to make to the production code in this cycle.

The test should fail because, if it passes, that means the production code already offers the functionality the test describes, and no change is needed.  We are effectively asking for a zero-sized increment.

The test should be the simplest we can think of because then we are stating our intention to make the smallest meaningful increment of functionality we can think of.  And when we keep the increment sizes small, we help to control the intellectual complexity of the task.


## So TDD Makes Programming Easy?

This does not mean, of course, that programming complex code becomes "easy" with TDD.  We still have to do all the "hard thinking" that we would need to do when programming in a conventional way.  And, since we are building a high-coverage test suite at the same time, it might be said that we have more hard thinking to do in TDD, than in a typical development effort where all the brainwork goes into the production code and very little (or zero) effort goes into the tests. 

What it does mean is that we have less rework to do, and less risk.  In TDD, we are never far from an executable program that we can demonstrate (or even deploy), even if it does not yet implement all the required functionality.  Since we keep our tests green, and the test coverage high, when a test does fail we know that the problem is (at least) related to the few lines we have changed since we last ran the tests.  And, if we've written our tests well, then the failure message coming from the broken test should give us lots of information about where the problem itself lies.
Furthermore, while we have to think hard about our tests, and the order in which we work on them, with TDD it is rare to have to embark on hour-long debugging sessions, trying to track down some obscure bug.


## I thought my new test would fail but...

Sometimes, we write a new test, feeling confident that it will fail, but it actually passes.  What do we do in this case?  We can't write any new production code until we have a failing test.  So the next major step will be to write another test case, that (hopefully) actually will fail.

But what about the test case we've just written?  Should we delete it, or keep it?

The answer is: it depends.  If, on reflection, you see that the new test case really just describes another example of the kind of situation that your other tests cover, then it is adding no value, and should probably be deleted.  If the system you are building is small, then the odd redundant test hanging around probably isn't going to do much harm.  But, if the system is industrial-scale, with 10,000s or 100,000s of unit tests, then we really can't afford to have much redundancy in our unit test suites.  These suites need to run blindingly fast, if we're going to run them regularly while performing TDD.  We have to ruthlessly cut out any wasted effort/redundant test cases, to achieve that.

It can sometimes be worthwhile to keep a test case that passes, if it genuinely seems to cover a case that is not described by the other test cases.  This can happen when we have been over-eager in our refactoring, and have made our production code more general than is necessary for the set of test cases written so far.


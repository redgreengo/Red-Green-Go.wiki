# Refactoring Card 5
_Remember that test code is code, too, and should also be refactored to keep the design clean._

In the excitement of getting tests to pass, and of writing beautifully readable code that gets tests to pass, it is all too easy to forget that our test code needs refactoring, too.  Test code is likely to be the first code that new members of the team look at, as well as being the first target when requirements change or when bugs are found.  Keeping test code up to date when the design of the system changes is another major task, that can eat up resources if test code quality slips.  Our test suites are our specification for the system we are building, and so it is important that they should be as readable, as elegant and as concise a description of that specification as we can make them in the time available.

So, when you've finished refactoring the production code, take a minute to look at your test code, and see whether your tests are as readable and maintainable as they could be.  All the refactoring tips described in the other refactoring cards apply to test code (with the exception, perhaps, of the advice regarding the identification of patterns in production code).

Look also to see whether all the tests are actually needed, or whether they could be simplified in some way.  Check the names of the test cases and the test classes.  And check whether the test fixture is appropriate for each test case.  You may want to create some new test classes, and move the tests about, into other test classes that might be a better home for them.


## Further Resources

If you want to explore this topic further, you might find this Stack Exchange conversation, on the topic of test suite maintenance, interesting:

[http://programmers.stackexchange.com/questions/167922/how-do-people-maintain-their-test-suite How do people maintain their test suite?]<br />


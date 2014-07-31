# Test Card 1 
_When you have a choice of next simplest test, it doesn't matter which you choose as long as you complete all the tests in one feature group before starting on the next._

"In theory, there's no difference between theory and practice; but in practice there is." (attributed to various authors)

In theory, you can tackle the test cases for a piece of functionality in any order when doing TDD.  In practice, however, some orders will make your life much easier than others.  Here's why.

When we apply the practice of TDD, we first write very simple code that makes the tests we have written so far pass, as simply and directly as possible.  As we write more tests, and more simple code of this kind, we start to see patterns within the production code.  These patterns point the way to more general implementations, that will be able to cope not just with the input values provided by the tests cases given, but with any input of that kind given in future.  So, in the coding step, we write very simple code, <i>knowing that we are writing code that is tied too closely to the current set of test cases</i>.  In subsequent refactoring steps, when we have made several tests pass, we spot the familiar patterns and convert them into their more elegant general forms.

Here's where our choice of the order in which to write test cases comes in.  If we tackle the test cases in a "good" order, then the patterns we are looking for will be easy to see.  If we choose a "bad" order, then the patterns will be hard to spot, and we run the risk of generalising them incorrectly and maybe prematurely.

So what makes for a "good" test order?  This is still an open question, to an extent.  We know that starting with the simplest tests is a good starting point.  Beyond that, one useful rule of thumb is encapsulated on the test guidance card that led you here: once you've embarked on working on a set of test cases for a feature, finish all the test cases that describe that feature, before starting on the next one.  If you ignore this, and work with test cases from several features interleaved, you will have partial patterns for the different features overlaid on top of one another, and will make it difficult for you to work out where you can safely refactor and how.

## Can You Give an Example? 

These groups of functionality can be seen clearly in the Roman Numerals example.  If we choose to work on conversion of 1, 2, 3, 4, 5 and 6 as the first few test cases, in that order, we'll be mixing tests from a number of features.  In this sequence, we mix up test cases for numbers that are represented by single Roman digits, test cases for numbers that are represented by adding the value of smaller numbers to larger numbers, and test cases for numbers that are represented by subtracting the value of smaller numbers from larger numbers.  Since all these difference kinds of number need differently handling in software, we may not be able to see the patterns clearly when all mixed up in this way.

For an even simpler example, see the [[FizzBuzz Example|FizzBuzz]] scenario.  This program must handle the following types of number:

* Numbers that are not multiples of three or five.
* Numbers that are multiples of three but not of five.
* Numbers that are multiples of five but not of three.
* Numbers that are multiples of both five and three.

The test cases for the first three of these categories look very simple, so we can't use the "choose the simplest test" maxim to help us out here.  So, we can choose any of them to start with, but, to make the patterns easy to see and refactor, we want to finish all the test cases needed for each one, before we start on the next.


## But I'm Stuck!

All this means that, if you have tested yourself into a dead-end with your current TDD project, and can't work out how to move forward, you may have made unhelpful test case choices prior to reaching this point.  You may need to go back and look again at what different test case decisions you might have made.  "Go back", here, of course, means deleting code or reverting back to an older version from the code repository.  (And don't just comment the code out - really delete it.  You need it properly out of the way if you want to make the patterns you are looking for shout out at you more clearly.  Don't worry!  It is not gone forever.  You can always dig it out of your source code repository, again, should you want to resurrect it.)

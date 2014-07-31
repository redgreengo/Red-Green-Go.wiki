# Code Card 1 

_Take the simplest route to making the current suite of tests pass._

TThis idea is one of the cornerstones of TDD, and lies at the heart of what we are aiming to achieve during the middle ("code") step of the red-green-green cycle.  Once we have our failing test, describing the small increment of behaviour we are going to focus on in this increment, our next goal is to get the code back to a "green" state as quickly and as directly as possible.  We are not concerned with the beauty and elegance of the code in this step, nor with considerations or efficiency or maintainability.  We'll worry about those things in the refactoring step.  In the code step, we are aiming to find the smallest simplest change to the code that makes the new test pass, while not breaking any of the existing tests.

Kent Beck explains this idea well, in his book "Test Driven Development by Example" (p.11):

The goal is clean code that works (thanks to Ron Jeffries for this pithy summary).  Clean code that works is out of the reach of even the best programmers some of the time, and out of the reach of most programmers (like me) most of the time.  Divide and conquer, baby.  First we'll solve the "that works" part of the problem.  Then we'll solve the "clean code" part.  This is the opposite of architecture-driven development, where you solve "clean code" first, then scramble around trying to integrate into the design the things you learn as you solve the "that works" problem.

So, in the code step, we want to write production code that does exactly what the new test asks for, no more than that and no less.  We want to match the specification, as given by the test suite, as closely as we can.


##  What Does this Mean in Practice? 

In practice, this means that the code we write during this step can look very strange to someone not familiar with the TDD approach.  For example, suppose we are writing code that filters all the negative numbers from an array of integers.  (Apologies for the Noddy example, but a more realistic scenario would just obscure the message we're trying to get across.)  Suppose further that we have reached the point in the development where we are ready to consider arrays of size greater than one, and so write the following test:

```java
int[] twoNegatives = { -1, -1 };
int[] emptyCollection = {}
assertThat(allPositiveNumbersIn(twoNegatives), is(emptyCollection));
```

When we come to write the production code to make this test pass, we should put aside our awareness that we are eventually aiming to write code to filter arrays of arbitrary size and contents, and focus only on this one test case.  The thing which distinguishes the array in this test case from the ones we have worked with so far is that it is longer; this array has two items, while previously all our test cases have dealt with arrays of length 0 or 1.  So, we can quickly make the test pass by using this condition to work out what result we have to return:

```java
public int[] allPositiveNumbersIn(int[] numberCollection) {
   if (numberCollection.length == 2)
      return new int[0];

      ... // The code that we have written so far
}
```

## So I Have to Write Bad Code?

But, but, but --- you might be saying right now --- that's horrible!  And nothing like the eventual solution!  Why do all this work we'll just have to delete?

In conventional programming terms, you would be right to say this.  But, TDD works differently.

Remember that we are aiming to write only the code that is needed to satisfy the specification we have (that is, the test cases we have written so far).  If we write anything more than this simple condition, we will be jumping ahead of ourselves, writing the general solution (in a big step) rather than dealing just with the new functionality required by the new test case.  Yes, more tests will probably come along soon that will cause us to change these two lines of code, but deleting code we have written is not the only way to waste time on a software project.  Suppose we had jumped ahead and written the more general solution to the problem in one step, and then the project was cancelled or changed, so that the more general solution was actually never needed.  That is another form of waste, that TDD guards against.

And how much of the code we wrote for this TDD step is actually wasted?  We do need to create a new array, in which to store the filtered integers, which will be returned.  And in some cases, the value returned will be an empty array.  There will also have to be some kind of check on the length of the array in the completed code, so that part of our thinking (and, to a lesser extent, our typing) is not actually wasted at all.


This change of mindset can be hard for some programmers (perhaps especially good ones) to make at first.  These techniques contradict many of the notions of "good" code and design that we have been teaching for decades.  It is only when we see some of the benefits, and the way that writing the simplest, most direct code pushes out the correct functionality we need, that we can begin to understand that writing the simplest code, and keeping close to the tests, actually require skills not very different from the design and coding principles we have been taught.  In fact, TDD does not break these design rules, it is only a very different expression of these basic principles, applied in a somewhat different way.


## But I Could Write the Solution to this Example Correctly in One Step

It's true that there are many circumstances in which applying full-blown TDD is overkill.  When we are writing code that does not need to be reliable and correct, or code that will be used once or twice and then thrown away.  If we are writing experimental code, just to learn a new technique or technology, then we would not need to use TDD.  Similarly, if the code we need to write is very trivial or familiar, and (if tests are needed) you have the discipline to put good tests in place without the scaffolding of TDD, then you don't need to apply it.

But, if the code has a real customer, if its robustness is important to you, if the code will live for a long time and be maintained over a period of years, if the requirements are highly volatile or are complex so that no one really understands them, if any of these conditions apply to you, then TDD may deliver the results you are looking for.

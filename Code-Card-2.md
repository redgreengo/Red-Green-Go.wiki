# Code Card 2

_Use if-statements in the production code to allow several hard-coded results to be returned, satisfying several tests._

Suppose we are writing code to play the game [[FizzBuzz Example|FizzBuzz]].  The first test we might write would be:

```java```
assertThat(theFizzBuzzResponseFor(1), is("1"));
```

We quickly produce the following production code to make this test pass:

```java```
public String theFizzBuzzResponseFor(int number) {
     return "1";
}
```

Next we write the test:

```java
assertThat(theFizzBuzzResponseFor(2), is("2"));
```

This fails, so we can move on to write the production code that will make it pass.  Now that we have two test cases, we clearly can't just return the value expected by this new test:

```java
public String theFizzBuzzResponseFor(int number) {
     return "2";
}
```

Now our new test will pass, but our first test will fail.  We need to find a quick and simple way to make both tests pass.

If we can find some property of the two numbers that will allow us to tell which has been passed as a parameter, then we can instruct our method to return the appropriate one:

```java
public String theFizzBuzzResponseFor(int number) {
     if (number == 1)
          return "1";
     return "2";
}
```

Get the idea?  Of course, this code will not do for our final implementation of the full method.  But, for now, this gets our tests passing quickly.  We'll wait until later tests come along to drive out the more complex behaviour that the final method will need.  To do any more at this stage would be a violation of the YAGNI principle ("you ain't gonna need it"), and be adding unnecessary gold plating.

We can keep going with this approach indefinitely.  For example, if we next add the test:

```java
assertThat(theFizzBuzzResponseFor(3), is("Fizz"));
```

we can make all our tests pass by writing:

```java
public String theFizzBuzzResponseFor(int number) {
     if (number == 1)
          return "1";
     if (number == 2)
          return "2";
     return "Fizz";
}
```

And so on, and so on.

In practice, of course, we will mop up these conditional statements periodically in our refactoring steps, as they reveal the underlying patterns needed to implement the functionality in a more general way.  Check out the [[FizzBuzz Example|FizzBuzz]] example to see several instances of this growth of if-statements plus their subsequent mopping up in the refactoring steps.


## Further Resources 

For a fuller discussion, see Kent Beck's description of his "Fake It (‘Til You Make It)" approach:

http://gmarik.info/notes/programming/test-driven-development-kent-beck

# Refactoring Card 3  

_Replace if-statements describing how to process 0, 1, 2 and 3 items with a loop showing how to process N items._

When refactoring, we should always be on the lookout for "patterns" within the code that suggest that a more general implementation may be possible.  One such pattern that you can expect to encounter frequently on your TDD adventures is when a sequence of if-statements suggests that a looping behaviour is in fact being specified by the test cases.

Let's take a simple example, and watch the pattern being created.  We're going to write tests for code that adds 1 to each item in an array of integers.  (This is a very stupid example, but it will help us to show the key points, without more complex domain behaviours getting in the way.)

After several TDD cycles, we have the following set of test cases:
```java
int[] anEmptyCollection = new int[];
int[] anotherEmptyCollection = new int[];
assertThat(theIncrementedVersionOf(anEmptyCollection), is(anotherEmptyCollection));

int[] aSingletonCollection = { 1 };
int[] anIncrementedSingletonCollected = { 2 };
assertThat(theIncrementedVersionOf(aSingletonCollection), is(anIncrementedSingletonCollection));

int[] aCollectionOfSize2 = { 1, 1 };
int[] anIncrementedCollectionOfSize2 = { 2, 2 };
assertThat(theIncrementedVersionOf(aCollectionOfSize2), is(anIncrementedCollectionOfSize2));

int[] aCollectionOfSize3 = { 1, 1, 1 };
int[] anIncrementedCollectionOfSize3 = { 2, 2, 2 };
assertThat(theIncrementedVersionOf(aCollectionOfSize3), is(anIncrementedCollectionOfSize3));
```

and our production code looks like this:

```java
public int[] theIncrementedVersionOf(int[] collection) {
    if (collection.length == 0}
         return new int[];

    if (collection.length == 1) {
         int[] incrementedCollection = { 2 };
         return incrementedCollection;
     }

     if (collection.length == 2) {
          int[] incrementedCollection = { 2, 2 };
          return incrementedCollection;
     }

     int[] incrementedCollection = { 2, 2, 2 };
     return incrementedCollection;
}
```

Here, we can see a clear pattern emerging in the code.  In fact, what we can see is an "unfolded" version of a loop.  If we take a normal while loop, and write out the statements that are executed when the loop iterates 0 times, once, twice, three times, etc., this is the sort of pattern that we would see.

In this refactoring, we are going to reverse the transformation to refold these if-statements up into the loop behaviour that inspired them.  The loop variable is clearly related to the length of the collection being process (as can clearly be seen in the conditions of our if-statements).  And the body of the loop has the job of adding the number 2 into the collection, on each iteration.

So, after refactoring, here is our new method definition:

```java
public int[] theIncrementedVersionOf(int[] collection) {
     int[] incrementedCollection = new int[collection.length];

     for (int i = 0; i < collection.length; i++) {
          incrementedCollection[i] = 2;
     }

    return incrementedCollection;
}
```

Of course, this is a very simple example, and most programmers would probably right the correct code from scratch without difficulty.  This kind of loop re-folding is most useful for more complex conditions, where you are not confident that you can get the loop condition right, or highly critical code, where it is vitally important that the condition is executed correctly, even when relatively simple seeming.


## But What About Actually Incrementing the Numbers? 

We've ignored the question of how the individual items in the array are being incremented in this code so far, while we concentrated on writing and passing tests describing how the items in the collection are being iterated over.  We can write some tests that force us to address the question of how the numbers will be incremented next, now that we have pushed out the collection management behaviour.

This is an example of how TDD allows us to focus on one part of the behaviour at a time, and to ignore the rest.  And how, by doing so, it allows us to keep the intellectual complexity of programming under control.


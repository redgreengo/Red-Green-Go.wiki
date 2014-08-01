# Refactoring Card 2

_Use helper methods with descriptive names to wrap low-level code, so that your code reads as much like natural language as possible._

One of the things we look for in our code during the refactoring step is whether or not it clearly and explicitly expresses our intentions.  Good code should read fluently, as a description of what the code is doing and why, without the need for comments.

For example, take a look at this method definition, before refactoring for readability.  It is taken from an implementation of the well known "Snake" game, and is part of the code that makes the snake move East once.


```java
public int moveSnakeHeadEast() {
     if (snakeHeadColumn < fieldSize-1 && 
                     !(snakeHeadColumn+ONE_MOVE == snakeBodyColumn && 
                       snakeHeadRow == snakeBodyRow))
          snakeHeadColumn += ONE_MOVE;
}
```

This code is not very readable.  We have lots of low level code checks, and we have to read each one in detail, and think hard about the domain and the context, to be able to figure out what is going on.

Until relatively recently, most developers would have agreed that the solution to this readability problem is to add a comment, like this:

```java
public int moveSnakeHeadEast() {
     // Check whether a move to the east is legal
     if (snakeHeadColumn < fieldSize-1 && 
                     !(snakeHeadColumn+ONE_MOVE == snakeBodyColumn && 
                       snakeHeadRow == snakeBodyRow))
          // Move the snake head one cell to the East
          snakeHeadColumn += ONE_MOVE;
}
```

This is better.  At least the person reading the code can get an idea of what is going on, without having to read the detail of the code.  But, our comments have just made the code longer.  They haven't actually improved the code or made it more readable; they have just patched over the problems in a somewhat clumsy way.  What is worse, we have found that programmers are pretty hopeless at keeping comments up to date when the code changes.  So, we don't even know whether these comments are to be trusted or not.

Nowadays, we prefer to make the code itself readable, rather than embedding comments.  (In fact, the presence of more than just a bare handful of comments in code is now considered to be a code smell, indicative of a design failing.)

One way we can increase the readability of the code is to define helper methods, with names that explicitly describe what they do.  For example, we can refactor the above code with a couple of helper methods as follows:

```java
public int moveSnakeHeadEast() {
    if (moveEastIsLegal())
          moveSnakeHeadOneColumnToRight();
}

private boolean moveEastIsLegal() {
     return snakeHeadColumn < fieldSize-1 &&
               !(snakeHeadColumn+ONE_MOVE == snakeBodyColumn && 
                  snakeHeadRow == snakeBodyRow);
}

private void moveSnakeHeadOneColumnToRight() {
     snakeHeadColumn += ONE_MOVE;
}

```

See how the refactored code now reads almost like a sentence describing what the code does?  This is the benefit of this approach to maintaining readability: it raises the abstraction level of our code, bringing it closer to the level of the domain concepts understood by the customer.


## So What Does the Mean in Practice?

So, if you feel yourself wanting to add comments to your code, because it feels too obscure and low level, consider writing yourself a helper method instead.

When refactoring, try reading the code out loud to your partner.  Whenever you stumble, or the code sounds awkward, take a moment to think whether a helper method, or some better names for the methods you have, might help the code to read more fluently.


## I think I've Got It.  Any Other Examples?

Here's another example, taken from code written for one of our research projects (the IQBot data quality management project).  Here's the original code, which is using Spring HttpInvoker to ask a remote component (an IQBot) to store a new "watch task" for us.  (You don't need to know what an IQBot or a watch task is to get the point of the example.)

```java
	public void addWatchTask(DateTime watchTaskStartTime,
                                           ReadablePeriod watchTaskPeriod) {
	     ApplicationContext applicationContext = new ClassPathXmlApplicationContext(
                                                                            new String[]{"httpinvoker-client.xml"});
	     IQBot iqBotProxy = (IQBot) applicationContext.getBean("iqBotServiceProxy");
	
     iqBotProxy.addWatchTask(watchTaskStartTime, watchTaskPeriod);
	}
```

I'm sure you'll agree that this code is not very readable.  It calls some HttpInvoker specific classes and methods, and has literals embedded directly into the code.  Unless we already know HttpInvoker well, we are not going to be able to understand this code at first sight.

So, during a refactoring step, the developer of the code decided to add a helper method, to make the intent of the code clearer (as well as making the literals constants with helpful names).  Here is the result.  What do you think?

```java
public void addWatchTask(DateTime watchTaskStartTime, 
                                           ReadablePeriod watchTaskPeriod) {
     IQBot iqBotProxy = getRemoteIQBotProxy();
     iqBotProxy.addWatchTask(watchTaskStartTime, watchTaskPeriod);
}
	
private static IQBot getRemoteIQBotProxy() {
     ApplicationContext applicationContext = new ClassPathXmlApplicationContext(
                                            new String[]{HTTPINVOKER_CLIENT_CONFIG_FILE});
     return (IQBot) applicationContext.getBean(IQ_BOT_SERVICE_PROXY_NAME);
}
```

In the new code, even if we don't understand how HttpInvoker makes the remote call in detail, the name of the helper method at least gives us a clue as to what it is intended to do.  We can ignore the details of the HttpInvoker calls, and still understand what is happening in the method.


## Further Resources 

There is a great discussion of readability in code (and code quality in general) in this StackExchange discussion:

[http://programmers.stackexchange.com/questions/17443/what-does-it-mean-to-write-good-code What does it mean to write good code?]


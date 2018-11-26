# Fizz Buzz Scenario

_To be completed_

This simple TDD scenario asks you to create a single method on a single class, to enumerate the sequence of responses required to play the game "Fizz Buzz".  It gives an example of using TDD to explore a well-defined set of inputs and outputs, and demonstrates how refactoring is used in TDD to increase generality of the solution.

## Scenario Instructions

Your team is implementing the Fizz Buzz game.  Code is needed to compute the correct sequence of responses when playing the game, so that the players' responses can be verified.

Specifically, you are asked to write a method that takes an integer as it's single argument, and returns the correct response for that position in the sequence, according to the rules of Fizz Buzz.

## The Fizz Buzz Game

Fizz Buzz is played by 2 or more players.  The first player says the number "1", and subsequent players must say the number that immediately follows the number spoken by the preceding player, except in the following cases:

+ when the number to be spoken is a multiple of 3, then the player should instead say "fizz",
+ when the number to be spoken is a multiple of 5, then the player should instead say "buzz",
+ when the number to be spoken is a multiple of both 3 and 5, then the player should instead say "fizz buzz".

The game continues until the players decide to stop.

## Starting Point

To get you started on this scenario quickly, we've set up a project with a basic design for the production code class that performs the enumeration of the sequence of responses, and a template test case with "???" placeholders to indicate where you should add in literal values to complete the test.

To use it, clone the Red-Green-Go! repository:

    git clone https://github.com/redgreengo/Red-Green-Go.git

and import the `fizz-buzz' project into your IDE.  (It is an Eclipse project, but can be imported into other IDEs, too.)


## Full Worked Scenario

To help you if you got stuck at any point with this example, or if you are just curious to compare your solution with ours, we've provided a description of the full worked scenario, and the design decisions we made along the way:

* [[Fizz Buzz Full Worked Scenario]]

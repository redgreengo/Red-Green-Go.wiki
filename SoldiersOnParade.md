# Soldiers On Parade Scenario

This simple TDD scenario asks you to create a public and a private method on a single class, to solve a simple puzzle.  It shows how we can use TDD to help us code a recursive method that finds a fixpoint as its stopping point.


## Scenario Instructions

Your team is implementing software to support the running and management of a military band.

In this part of the project, you are writing software to help the band leader choreograph a display for an upcoming national holiday.  The display will involve a line of band members turning back and forth in a synchronised display.  The basic rule is that if two musicians are facing one another, they should both turn so that they stand back to back.  Then, after a fixed period of time, any musicians that are now facing one another should again turn.  Eventually, no musicians will turn and the display will end.

The band leader has ideas for several starting configurations, and wants to know how long each one will take to run to completion.  You have been asked to write a program to help answer this.  Each pair of soldiers will turn in unison, and each round of turning takes a fixed amount of time, so all you need to do is compute the number of rounds of turns needed for the display to end.


## Input

The program should take as input a list of strings.  Each string represents a starting configuration that the band master is considering.  The strings represent the line of soldiers using two characters: “>” represents a soldier who is facing right and “<” a soldier facing left.  The strings should not contain any character other than these.


## Output

The program outputs a list of integers.  Each integer at position i in the list gives the number of rounds of turns needed before the soldiers stop turning when they begin in the configuration given at position i in the input list.


## Starting Point

To get you started on this scenario quickly, we've set up a project with a basic design for the production code class that performs the conversion, and a template test class with an example test case.

To use it, clone the Red-Green-Go! repository:

    git clone https://github.com/redgreengo/Red-Green-Go.git

and import the `soldiers-on-parade' project into your IDE. (It is an Eclipse project, but can be imported into other IDEs, too.)



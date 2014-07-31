# Test Card 5

_Write test cases for sad path cases, too._

In traditional software testing wisdom, test cases can be broadly classified into two types: happy path tests and sad path tests.

Happy path tests describe cases where everything goes well, and the goal of the software is met through a direct and simple route.  For example, a happy path test for software that computes the final mark of an undergraduate student in some course unit is one where marks for coursework, lab work and the exam are all available, where the student has passed each component of the course unit, and no mark scaling has had to be applied to the class overall.  In this case, all the information needed to compute the mark is available, and the most simple and direct calculation can be made.

A sad path test, on the other hand, is one where something goes wrong.  Maybe incorrect information is supplied (the student specified is not enrolled on the course unit), or some key element is missing (one of the lecturers hasn't yet completed the exam marking).  Maybe some aspect of the situation is out of the ordinary (the student has failed, but will receive a basic pass mark, due to having been ill for a large part of the course unit).  In sad path cases, the goal may or may not be reached, depending on whether the problem elements of the case can be handled or not.

On another of our test guidance cards, we recommend that you focus on happy path tests as your starting point for development of a new code unit using TDD.  However, it is not sufficient only to write test cases for the happy path cases.  We expect good quality code to deal gracefully with unexpected and invalid cases, too.  And, in TDD, that means we must write test cases to cover these requirements.

So, if you have exhausted all your ideas for happy path cases, take some time to consider the sad path behaviours that you want your code to support, and write tests for those.


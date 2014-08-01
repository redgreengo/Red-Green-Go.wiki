# Refactoring Card 1

_If you're not sure whether a particular refactoring will improve things, then leave it.  Later test cases may make the benefits clearer._

Sometimes, especially in the early stages of the development of a new unit of code, a number of refactoring opportunities may present themselves.  It can be unclear as to which is the best way to go.

This happens to everyone, beginning TDDers and TDD gurus alike.  The indecision is often not caused by inexperience, but instead by the fact that, in the beginning, we have very little information about the functionality we are developing.  This can make it difficult to make decisions trading off different design features, no matter how expert a TDDer you are.  At this stage, we just don't have the information we need to decide.

The solution to this problem is not to feel pressured to refactor.  If you're unsure of whether a particular refactoring is appropriate or not, wait for a few more test cases to be written, to see whether the new information they provide gives us any grounds for accepting or rejecting the refactoring option.

It is definitely possible to refactor too early. In the first few cycles, too much of a focus on code quality can be a form of gold-plating, where code is made beautiful in the first few cycles, only to be deleted and replaced with other (messy) code in the next few, when we understand better what is needed.  Another problem with premature refactoring is that it can obscure the patterns that are building up in the production code, following you (or your partners) careful and accurate work in the coding step.

So, there is a judgment call to be made for each refactoring opportunity.  Not all the opportunities we think we see will bear fruit once we have implemented them.

## What if I'm Still Not Sure, Three or Four Tests Down the Line?

If you put off a refactoring for a few more test cases, but you don't learn anything that can tell you whether it will be worthwhile, you have another option open to you.

You can try the refactoring as an experiment, and see how it goes.

Because our refactorings should all be small and focussed code changes, they are also fairly easy to reverse.  With the support of a version control system, plus our safety net of test cases, experimenting with refactorings, to see what they look like, can be a relatively low cost way to get to the answer we need regarding them.


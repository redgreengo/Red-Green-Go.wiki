# Refactoring Card 7 

_It's mandatory to look for refactoring opportunities in each red-green-green cycle.  It is not mandatory to actually refactor.  Do so only when the benefits are clear._

Sometimes, especially in the early cycles of the construction of a new unit of code, there may not be any clearly worthwhile refactoring options in either the production code or the test code.  Or, you may see opportunities for refactoring, but be unsure of which of several alternatives to take.

In these cases, it is perfectly acceptable to pass through the refactoring step without having made any changes to your code.  As long as the tests all pass, you can move on to writing the next test.


## So Is it Okay if I Never Refactor? (Well, Hardly Ever!)

If you are repeatedly moving through the refactoring step without making any changes, then you might want to pause and think about your technique as a pair (or as an individual developer).  If you are really implementing the most simple and direct code that will make the tests pass in the coding step of the cycle, then you really ought to be generating plenty of refactoring material as you go.  The refactoring step is where we do the design work on our system.  If you are not seeing opportunities to improve the design as you gain more information about what functionality the system must provide, then that suggests a problem with your approach.  You're unlikely to succeed with TDD unless you can build up your refactoring muscles quickly.  Refactoring isn't just a chance to make the code prettier, bolted onto the end of the TDD process; it is a core element of the whole approach.

You should consider, for example, whether you might be unconsciously avoiding the code changes that refactoring requires, perhaps because you know from experience how difficult code change can be on medium to large scale systems.  Thanks to the high coverage test suites, we can make extensive changes to code developed using TDD, with confidence that the tests will trap any regressions that we cause, as we cause them.  (Well, most of them, anyway!)


So, don't panic if you can't think of anything to do to improve the code in some of your red-green-green cycles.  But, as the development progresses, you should expect to be finding a great many things that you'd like to change, for the majority of the system increments.  If that isn't happening, it might be time to do a little self-examination, or to pair with someone with more TDD experience for a while, if you can.


## Further Resources 

You may find these online conversations between professional programmers interesting.  They are all discussions of the question of when it is a good idea to refactor, and when not.

[http://sourcemaking.com/refactoring/when-should-you-refactor When should you refactor?]<br />
[http://blog.codeclimate.com/blog/2014/01/09/when-is-it-time-to-refactor/ When is it time to refactor?]<br />
[http://programmers.stackexchange.com/questions/135845/when-to-refactor When to refactor?]<br />
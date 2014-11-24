# Test Card 1
_Choose the simplest 'Happy Path' case for your first test_

The first test is an important one in TDD, because in writing it, and then making it pass, we make our initial design decisions about the code we are going to write.  This maxim advises you to choose a test that is both very simple and a 'happy path' test.  Let's look at each of these in turn.

## Choose the Simplest Test

We want to start with a very simple test, because we want each red-green-green cycle to make some meaningful progress, and we can only hope to achieve that quickly on our first TDD cycle if we start with the simplest, smallest piece of behaviour we can think of.

Let's look at a few examples of 'simplest' test cases, to help get the idea across.

* If writing code to sort a list of names alphabetically, we would start with a test that sorts an empty list of names, and expects to get back an empty list.

* If writing code to calculate the amount of tax payable on goods purchased, we would start with a test that calculates the tax for a type of product that is taxed at 0%, and expects to get back £0.00 tax payable.

* If writing software to translate simple English sentences into Cyrillic, we would start with a test that translates the sentence 'No.', and expects to get back  the sentence 'не'.

Get the idea?  The test cases in these examples are not artificially simple.  They all describe real cases that the final software must support, cases that could actually happen when the software is in use.  So, working on implementing them helps us make meaningful progress towards our final goal.  But, they are also all very simple.  We don't have to set up complicated fixture code, or think hard about what the expected outcome should be, so the tests are quick to write.  And it shouldn't take much code to make these simple tests pass.

## Choose a 'Happy Path' test

The second characteristic we want of our first test is that it should be what is called a 'happy path' test.  A 'happy path' test is one that describes a situation where the goal of the client for the code is achieved, in a simple and direct way.  Nothing goes wrong, nothing is missing, nothing unexpected happens that needs to be handled before the goal can be reached.

By contrast, a 'sad path' test describes a situation where something has gone wrong in some way.  We might be able to correct it and achieve the goal, by doing some error handling or additional processing, or the goal might not be achieved at all.

For example, if we are writing tests for an ATM, a happy path test would be one where the customer requests to withdraw an amount of money, valid account and identification details are given, and there are sufficient funds in the account to accommodate the withdrawal.  The correct money is dispensed to the customer, and the balance of the account updated.  The customer's goal (of getting the required amount of money) is reached.

It's easy to think of sad path tests for this same scenario.  The customer might request to withdraw more funds than are present in the account.  Or, the funds might be there, but an incorrect PIN is given.  In this latter case, the goal of dispensing the money might be eventually reached, after the customer is prompted to re-enter their PIN.

Hopefully, these examples go some way towards explaining why its a good idea to start with a happy path test when doing TDD.  We want the simplest test, so of course we want to avoid sad path test cases that involve lots of error handling.  Some sad path tests can themselves be very simple and might therefore be candidates for our first test.  But, the happy path test cases describe the 'normal' operation of the code, and therefore give us a better foundation for building quickly towards delivering some real value for our customer.  Consider the sad path test for the English-to-Bulgarian translator that says that attempts to translate the string 'xxx' should result in an exception being thrown.  This is a very simple test, that can be written easily and made to pass with little effort.  But passing it takes us around the edges of the translation problem, whereas the happy path test for translating 'No.' takes us a step right towards the heart of it.

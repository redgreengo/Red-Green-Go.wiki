# Refactoring Card 4

_Embedding literal values in your production code is a form of technical debt.  Define key literals as constants to make their meaning explicit._

We have known for a long time about the dangers of embedding literals directly into our code.  Embedded literals are hard to read, often obscure, can quickly become duplicated in different parts of the code, and are all too easy to overlook when changes must be made.  In short, they're a maintenance nightmare...

There have been a number of well-documented incidents of embedded literals causing real financial problems for companies.  In the late 1990s, for example, many companies fell foul of an embedded constant in the COBOL code that ran their mission-critical information systems.  For many years, it had been the practice amongst COBOL developers to ask users to key in the special code 9999 as the first field in a data entry form, to indicate that no more records needed to be entered.  Unfortunately, many of these data entry forms began with a date field.  All was well until the date 9th September 1999 approached (coded with the string "9/9/99" in those days) when many companies found they could not enter any records for that date --- no sales, no records of income received or salaries paid, no records of debits or credits on that particular day.  When the date "9/9/99" was entered, the software immediately exited the data entry form.  The programmers developing these systems had not thought it possible that their code would last for so many decades, and would still be being used as we approached the new Millennium.  So, they hard coded the special "exit" number into their code.  Turns out they were wrong!

## So What Should I Do with my Embedded Literals?

Of course, we need <i>some</i> way for the code to know about the literal values that are significant to the domain we are coding for.  What we don't want is for the literal values to be left scattered around the code, where they cannot easily be found and modified.

The usual solution is to define the literals of interest as constants, in some meaningful place, and with some meaningful name.

In Java, the convention is for constants to be defined as final, static members of a class, with names given in upper case only, and with words separated by underscores.  For example:

```java
static final String JDBC_DRIVER = "com.mysql.jdbc.Driver"; 
static final String DB_URL = "jdbc:mysql://happy.mycom.co.uk/maindb";
```
These constants describe values needed to connect to a database using JDBC.

When you are refactoring, you should look for embedded literals in the code, and consider redefining them as constants, with very descriptive names.  This small and simple change can radically improve the readability of your code, as well as its resilience to change in the future.

## But I Can't be Bothered to Do All That Typing

Well, the good news is: you don't have to.  All modern IDEs have great refactoring support these days, including a refactoring option to convert a literal into a constant definition.

Check out your preferred IDEs refactoring menu, and look for the command that will create the constant for you.  Normally, you'll have to select the literal you want to transform in your IDE, before selecting the refactoring menu item.  Then you'll hae to interact with a short form, asking you for the name of the new constant, and for other information about where and how it should be initialised, etc.


## So What is this Technical Debt Thing? 

The concept of technical debt allows us to make pragmatic decisions about the level of code quality we can afford to have at any point in time.  Although your programming lecturers would probably like you to write beautiful and elegant code all the time, in practice, this is just not possible.  Good code takes time to write.  And in a real industrial setting, there is usually only so much time to go around.  We have to use it wisely, focussing on the parts of the code quality that really deliver benefits for us, and living with less-than-perfect code when we have to.

This less-than-perfect code is what we mean by "technical debt".  By leaving something problematic in our code now, we buy ourselves some time to work on other, more immediately valuable activities.  The term "technical debt" reminds us that we do not get this windfall of time for free.  The problematic code will come back to bite us in the future, when it causes a bug, or slows down the addition of some new functionality, or just makes the code harder for a new employee to get to grips with.  We will at some point in the future have to pay back the debt, we just don't know when and how much it will cost us.

Therefore, careful coders keep their technical debt under careful management.  And they take any chance they can to pay back some of the technical debt that they see, while working on other things, as they know that this will pay for itself later, in avoiding a bigger problem.  Defining literal values as constants, with really good, descriptive names, is one way to avoid the technical debt caused by having literals embedded in your code.


## Further Resources 

If you are new to the concept of magic strings/numbers in code, you may find these links enlightening.


[http://en.wikipedia.org/wiki/Magic_string Magic String]

[http://programmers.stackexchange.com/questions/56375/eliminating-magic-numbers-when-is-it-time-to-say-no Eliminating Magic Numbers: When is it time to say “No”?]<br />

[http://www.techrepublic.com/article/avoid-using-magic-numbers-and-string-literals-in-your-code/ Avoid using magic numbers and string literals in your code]<br />

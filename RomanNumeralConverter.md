# Roman Numerals Converter Scenario

This simple TDD scenario asks you to create a single method on a single class, to convert numbers represented using arabic numerals into the equivalent number using roman numerals.

## Scenario Instructions

Your team is implementing software to typeset scripts for films and plays according to industry standards and conventions.  As your first task for today, you and your partner have chosen to implement code that formats positive integers in Roman numeral form.  This is required for typesetting things such as page numbers, sequel numbers for films, and the numbers of the different acts in plays.

## How Roman Numerals Work

The basic Roman numerals, and their Arabic number system equivalents, are given below:

    | I | V | X  | L  | C   | D   | M    |
    | -----------------------------------|
    | 1 | 5 | 10 | 50 | 100 | 500 | 1000 |

Different quantities are expressed using different sequences of these numerals.  The numerals I, X, C and M can be repeated (up to 3 times only, according to the strict rules).  For example, III = 3 and XX = 20.  Any numeral may have any smaller numeral placed to its immediate right, in which case the value is given by adding the values of the individual digits.  For example, VII = 7 and DCLI = 651.

Numerals may, in some cases, have a smaller numeral placed to their left, in which case the value of the smaller numeral must be subtracted from the value of the larger.  V and X may have an I placed to their left (e.g. IV = 4, IX = 9).  L and C may have an X placed to their left (e.g. XL = 50), while D and M may have a C on their left (e.g. CM = 900).
Combinations of all these rules are allowed, e.g. CDLXIX = 469.






Eclipse project/NetBeans project...


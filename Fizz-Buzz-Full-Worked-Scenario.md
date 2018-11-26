# Fizz Buzz Full Worked Scenario

This scenario takes you through one possible way of coding a solution to the Fizz Buzz problem, using TDD.

## TDD Cycle 1: Test Step

The first step is to write a failing test for the Fizz Buzz game problem.  We usually try to start with a simple "happy path" test.  Since we want our code to work with integers greater than 0 (and less than MAXINT), we will start by converting the number 1 into the correct response for the first player of a Fizz Buzz game.

    package uk.ac.manchester.cs.comp33711.fizzbuzz;
    
    import org.junit.Test;
    
    import static org.hamcrest.CoreMatchers.is;
    import static org.junit.Assert.assertThat;
    
    public class FizzBuzzTest {
    
        @Test
        public void shouldConvertOneToItself() {
            FizzBuzz fb = new FizzBuzz();
            assertThat(fb.correctResponseAtPosition(1), is("1"));
        }
    
    }

Of course, this code will not compile until the required stub class and method definitions have been created (ideally, using the "quick fix" feature of the IDE used for development).  This allows us to execute the test suite, and to see the red bar that indicates that we have indeed written a failing test.

We can't move on from this stage until we have seen the red JUnit bar that indicates that our new test fails when the test suite is run.


## TDD Cycle 1: Coding Step

The next step is to make the test we have just written pass.  Since we are using TDD, we need to achieve this with the simplest possible code change, even if this means the quality of the code takes a dip.  In this case, the simplest solution is simply to return the string value expected by the test.

    package uk.ac.manchester.cs.comp33711.fizzbuzz;
    
    public class FizzBuzz {
    
        public String correctResponseAtPosition(int i) {
            return "1";
        }
    
    }

## TDD Cycle 1: Refactoring Step

At the end of each TDD cycle, we examine the code written so far (both production code and test code) to check whether there are any design smells that we should address.  In this case, as is common in the early TDD stages, there are not many options for code improvement.  There is a literal string embedded in the code, which may need to be turned into a constant, but the need for this is not yet clear.  We will wait to perform any refactorings until we have fleshed out more of the code through TDD.


## TDD Cycle 2: Test Step

    package test2;
    import afterTest2.FizzBuzz;
    import org.junit.Test;
    
    import static org.hamcrest.CoreMatchers.is;
    import static org.junit.Assert.assertThat;
    
    public class FizzBuzzTests {
    
        @Test
	public void shouldConvertOneToItself(){
		FizzBuzz fb = new FizzBuzz();
		assertThat(fb.ConvertNumberToText(1),is("1"));
	}

	@Test
	public void shouldConvertTwoToItself(){
		FizzBuzz fb = new FizzBuzz();
		assertThat(fb.ConvertNumberToText(2),is("2"));
	}
}

</source>

---- 

<source lang="java">
package afterTest2;

public class FizzBuzz {

	public String ConvertNumberToText(int number) {
		if(number == 2)
			return "2";
		return "1";
	}
}
	</source>
</div>
</div>

<div class="toccolours mw-collapsible mw-collapsed" style="width:800px">
Step 3:
<div class="mw-collapsible-content">
	<source lang="java">
package test3;
import afterTest3.FizzBuzz;
import org.junit.Test;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

public class FizzBuzzTests {

    @Test
    public void shouldConvertOneToItself(){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(1),is("1"));
    }

    @Test
    public void shouldConvertTwoToItself(){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(2),is("2"));
    }

    @Test
    public void shouldConvertThreeToFizz(){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(3),is("Fizz"));
    }
}

</source>
	
---- 
	
<source lang="java">
package afterTest3;

public class FizzBuzz {

    public String ConvertNumberToText(int number) {
        if(number == 3)
            return "Fizz";
        if(number == 2)
            return "2";
        return "1";
    }
}

	</source>
</div>
</div>

<div class="toccolours mw-collapsible mw-collapsed" style="width:800px">
Step 4:
<div class="mw-collapsible-content">
<source lang="java">
package test4;

import afterTest4.FizzBuzz;
import org.junit.Test;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

public class FizzBuzzTests {

    @Test
    public void shouldConvertOneToItself(){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(1),is("1"));
    }

    @Test
    public void shouldConvertTwoToItself(){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(2),is("2"));
    }

    @Test
    public void shouldConvertThreeToFizz(){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(3),is("Fizz"));
    }

    @Test
    public void shouldConvertFourToItself(){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(4),is("4"));
    }

    @Test
    public void shouldConvertSevenToItself(){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(7),is("7"));
    }

    @Test
    public void shouldConvertEightToItself(){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(8),is("8"));
    }
}

</source>

----

<source lang="java">
package test4.refactored;

import afterTest4.FizzBuzz;
import org.junit.Test;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

public class FizzBuzzTests {

    @Test
    public void shouldConvertOneToItself(){
        assertFizzBuzzConversion(1,"1");
    }

    @Test
    public void shouldConvertTwoToItself(){
        assertFizzBuzzConversion(2,"2");
    }

    @Test
    public void shouldConvertThreeToFizz(){
        assertFizzBuzzConversion(3,"Fizz");
    }

    @Test
    public void shouldConvertFourToItself(){
        assertFizzBuzzConversion(4,"4");
    }

    @Test
    public void shouldConvertSevenToItself(){
        assertFizzBuzzConversion(7,"7");
    }

    @Test
    public void shouldConvertEightToItself(){
        assertFizzBuzzConversion(8,"8");
    }

    private void assertFizzBuzzConversion(int number, String text){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(number),is(text));
    }
}

</source>

----

<source lang="java">
package afterTest4;

public class FizzBuzz {

    public String ConvertNumberToText(int number) {
        if(number == 3)
            return "Fizz";
        return Integer.toString(number);
    }
}

	</source>
</div>
</div>

<div class="toccolours mw-collapsible mw-collapsed" style="width:800px">
Step5:
<div class="mw-collapsible-content">
	<source lang="java">
package test5;

import afterTest5.FizzBuzz;
import org.junit.Test;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

public class FizzBuzzTests {

    @Test
    public void shouldConvertOneToItself(){
        assertFizzBuzzConversion(1,"1");
    }

    @Test
    public void shouldConvertTwoToItself(){
        assertFizzBuzzConversion(2, "2");
    }

    @Test
    public void shouldConvertThreeToFizz(){
        assertFizzBuzzConversion(3, "Fizz");
    }

    @Test
    public void shouldConvertFourToItself(){
        assertFizzBuzzConversion(4,"4");
    }

    @Test
    public void shouldConvertSevenToItself(){
        assertFizzBuzzConversion(7, "7");
    }

    @Test
    public void shouldConvertEightToItself(){
        assertFizzBuzzConversion(8,"8");
    }

    @Test
    public void shouldConvertSixToFizz(){
        assertFizzBuzzConversion(6,"Fizz");
    }

    private void assertFizzBuzzConversion(int number, String text){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(number),is(text));
    }
}

</source>
	
----
	
<source lang="java">
	
package afterTest5;

public class FizzBuzz {

    public String ConvertNumberToText(int number) {
        if(number == 3 || number == 6)
            return "Fizz";
        return Integer.toString(number);
    }
}
	
	</source></div>
</div>

<div class="toccolours mw-collapsible mw-collapsed" style="width:800px">
Step6:
<div class="mw-collapsible-content">
	<source lang="java">
package test6;

import afterTest6.FizzBuzz;
import org.junit.Test;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

/**
 * Created with IntelliJ IDEA.
 * Author: Martin Borizanov
 * Date: 7/19/14
 */
public class FizzBuzzTests {

    @Test
    public void shouldConvertOneToItself(){
        assertFizzBuzzConversion(1,"1");
    }

    @Test
    public void shouldConvertTwoToItself(){
        assertFizzBuzzConversion(2, "2");
    }

    @Test
    public void shouldConvertThreeToFizz(){
        assertFizzBuzzConversion(3, "Fizz");
    }

    @Test
    public void shouldConvertFourToItself(){
        assertFizzBuzzConversion(4,"4");
    }

    @Test
    public void shouldConvertSevenToItself(){
        assertFizzBuzzConversion(7, "7");
    }

    @Test
    public void shouldConvertEightToItself(){
        assertFizzBuzzConversion(8,"8");
    }

    @Test
    public void shouldConvertSixToFizz(){
        assertFizzBuzzConversion(6,"Fizz");
    }

    @Test
    public void shouldConvertNineToFizz(){
        assertFizzBuzzConversion(9,"Fizz");
    }

    @Test
    public void shouldConvert33ToFizz(){
        assertFizzBuzzConversion(33,"Fizz");
    }

    private void assertFizzBuzzConversion(int number, String text){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(number),is(text));
    }
}
	
</source>
	
----
	
<source lang="java">
package afterTest6;

public class FizzBuzz {

    public String ConvertNumberToText(int number) {
        if(number % 3 == 0)
            return "Fizz";
        return Integer.toString(number);
    }
}	
	</source></div>
</div>

<div class="toccolours mw-collapsible mw-collapsed" style="width:800px">
Step7:
<div class="mw-collapsible-content">
	<source lang="java">
package test7;

import afterTest7.FizzBuzz;
import org.junit.Test;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

/**
 * Created with IntelliJ IDEA.
 * Author: Martin Borizanov
 * Date: 7/19/14
 */
public class FizzBuzzTests {

    @Test
    public void shouldConvertOneToItself(){
        assertFizzBuzzConversion(1,"1");
    }

    @Test
    public void shouldConvertTwoToItself(){
        assertFizzBuzzConversion(2, "2");
    }

    @Test
    public void shouldConvertThreeToFizz(){
        assertFizzBuzzConversion(3, "Fizz");
    }

    @Test
    public void shouldConvertFourToItself(){
        assertFizzBuzzConversion(4,"4");
    }

    @Test
    public void shouldConvertSevenToItself(){
        assertFizzBuzzConversion(7, "7");
    }

    @Test
    public void shouldConvertEightToItself(){
        assertFizzBuzzConversion(8,"8");
    }

    @Test
    public void shouldConvertSixToFizz(){
        assertFizzBuzzConversion(6,"Fizz");
    }

    @Test
    public void shouldConvertNineToFizz(){
        assertFizzBuzzConversion(9,"Fizz");
    }

    @Test
    public void shouldConvert33ToFizz(){
        assertFizzBuzzConversion(33,"Fizz");
    }

    @Test
    public void shouldConvertFiveToBuzz(){
        assertFizzBuzzConversion(5,"Buzz");
    }

    private void assertFizzBuzzConversion(int number, String text){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(number),is(text));
    }
}
	
</source>
	
----
	
<source lang="java">
package afterTest7;

public class FizzBuzz {

    public String ConvertNumberToText(int number) {
        if(number == 5 ){
            return "Buzz";
        }
        if(number % 3 == 0)
            return "Fizz";
        return Integer.toString(number);
    }
}
	
	</source></div>
</div>

<div class="toccolours mw-collapsible mw-collapsed" style="width:800px">
Step 8:
<div class="mw-collapsible-content">
<source lang="java">
package test8;

import afterTest8.FizzBuzz;
import org.junit.Test;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

public class FizzBuzzTests {

    @Test
    public void shouldConvertOneToItself(){
        assertFizzBuzzConversion(1,"1");
    }

    @Test
    public void shouldConvertTwoToItself(){
        assertFizzBuzzConversion(2, "2");
    }

    @Test
    public void shouldConvertThreeToFizz(){
        assertFizzBuzzConversion(3, "Fizz");
    }

    @Test
    public void shouldConvertFourToItself(){
        assertFizzBuzzConversion(4,"4");
    }

    @Test
    public void shouldConvertSevenToItself(){
        assertFizzBuzzConversion(7, "7");
    }

    @Test
    public void shouldConvertEightToItself(){
        assertFizzBuzzConversion(8,"8");
    }

    @Test
    public void shouldConvertSixToFizz(){
        assertFizzBuzzConversion(6,"Fizz");
    }

    @Test
    public void shouldConvertNineToFizz(){
        assertFizzBuzzConversion(9,"Fizz");
    }

    @Test
    public void shouldConvert33ToFizz(){
        assertFizzBuzzConversion(33,"Fizz");
    }

    @Test
    public void shouldConvertFiveToBuzz(){
        assertFizzBuzzConversion(5,"Buzz");
    }

    @Test
    public void shouldConvertTenToBuzz(){
        assertFizzBuzzConversion(10,"Buzz");
    }

    @Test
    public void shouldConvertTwentyToBuzz(){
        assertFizzBuzzConversion(20,"Buzz");
    }

    private void assertFizzBuzzConversion(int number, String text){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(number),is(text));
    }
}

</source>
	
----
	
<source lang="java">
package afterTest8;

public class FizzBuzz {

    public String ConvertNumberToText(int number) {
        if(number % 5 == 0){
            return "Buzz";
        }
        if(number % 3 == 0)
            return "Fizz";
        return Integer.toString(number);
    }
}
</source></div>
</div>

<div class="toccolours mw-collapsible mw-collapsed" style="width:800px">
Step 9:
<div class="mw-collapsible-content">
<source lang="java">
package test9;

import afterTest9.FizzBuzz;
import org.junit.Test;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

public class FizzBuzzTests {

    @Test
    public void shouldConvertOneToItself(){
        assertFizzBuzzConversion(1,"1");
    }

    @Test
    public void shouldConvertTwoToItself(){
        assertFizzBuzzConversion(2, "2");
    }

    @Test
    public void shouldConvertThreeToFizz(){
        assertFizzBuzzConversion(3, "Fizz");
    }

    @Test
    public void shouldConvertFourToItself(){
        assertFizzBuzzConversion(4,"4");
    }

    @Test
    public void shouldConvertSevenToItself(){
        assertFizzBuzzConversion(7, "7");
    }

    @Test
    public void shouldConvertEightToItself(){
        assertFizzBuzzConversion(8,"8");
    }

    @Test
    public void shouldConvertSixToFizz(){
        assertFizzBuzzConversion(6,"Fizz");
    }

    @Test
    public void shouldConvertNineToFizz(){
        assertFizzBuzzConversion(9,"Fizz");
    }

    @Test
    public void shouldConvert33ToFizz(){
        assertFizzBuzzConversion(33,"Fizz");
    }

    @Test
    public void shouldConvertFiveToBuzz(){
        assertFizzBuzzConversion(5,"Buzz");
    }

    @Test
    public void shouldConvertTenToBuzz(){
        assertFizzBuzzConversion(10,"Buzz");
    }

    @Test
    public void shouldConvertTwentyToBuzz(){
        assertFizzBuzzConversion(20,"Buzz");
    }

    @Test
    public void shouldConvertFifteenToFizzBuzz(){
        assertFizzBuzzConversion(15,"FizzBuzz");
    }

    private void assertFizzBuzzConversion(int number, String text){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(number),is(text));
    }
}

</source>
	
----
	
<source lang="java">
package afterTest9;

public class FizzBuzz {

    public String ConvertNumberToText(int number) {
        if(number==15) return "FizzBuzz";
        if(number % 5 == 0) return "Buzz";
        if(number % 3 == 0) return "Fizz";
        return Integer.toString(number);
    }
}
</source></div>
</div>

<div class="toccolours mw-collapsible mw-collapsed" style="width:800px">
Step 10:
<div class="mw-collapsible-content">
<source lang="java">
package test10;

import afterTest10.FizzBuzz;
import org.junit.Test;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

public class FizzBuzzTests {

    @Test
    public void shouldConvertOneToItself(){
        assertFizzBuzzConversion(1,"1");
    }

    @Test
    public void shouldConvertTwoToItself(){
        assertFizzBuzzConversion(2, "2");
    }

    @Test
    public void shouldConvertThreeToFizz(){
        assertFizzBuzzConversion(3, "Fizz");
    }

    @Test
    public void shouldConvertFourToItself(){
        assertFizzBuzzConversion(4,"4");
    }

    @Test
    public void shouldConvertSevenToItself(){
        assertFizzBuzzConversion(7, "7");
    }

    @Test
    public void shouldConvertEightToItself(){
        assertFizzBuzzConversion(8,"8");
    }

    @Test
    public void shouldConvertSixToFizz(){
        assertFizzBuzzConversion(6,"Fizz");
    }

    @Test
    public void shouldConvertNineToFizz(){
        assertFizzBuzzConversion(9,"Fizz");
    }

    @Test
    public void shouldConvert33ToFizz(){
        assertFizzBuzzConversion(33,"Fizz");
    }

    @Test
    public void shouldConvertFiveToBuzz(){
        assertFizzBuzzConversion(5,"Buzz");
    }

    @Test
    public void shouldConvertTenToBuzz(){
        assertFizzBuzzConversion(10,"Buzz");
    }

    @Test
    public void shouldConvertTwentyToBuzz(){
        assertFizzBuzzConversion(20,"Buzz");
    }

    @Test
    public void shouldConvertFifteenToFizzBuzz(){
        assertFizzBuzzConversion(15,"FizzBuzz");
    }

    @Test
    public void shouldConvertThirtyToFizzBuzz(){
        assertFizzBuzzConversion(30,"FizzBuzz");
    }

    @Test
    public void shouldConvertFortyFiveToFizzBuzz(){
        assertFizzBuzzConversion(45,"FizzBuzz");
    }

    private void assertFizzBuzzConversion(int number, String text){
        FizzBuzz fb = new FizzBuzz();
        assertThat(fb.ConvertNumberToText(number),is(text));
    }
}

</source>
	
----
	
<source lang="java">
package afterTest10;

public class FizzBuzz {
    private String fizzBuzzResult;

    public String ConvertNumberToText(int number) {
        fizzBuzzResult = new String();
        if(number % 3 == 0)
        {
            fizzBuzzResult = fizzBuzzResult  + "Fizz";
        }
        if(number % 5 == 0) {
            fizzBuzzResult = fizzBuzzResult + "Buzz";
        }
        if(fizzBuzzResult.isEmpty()) {
            fizzBuzzResult = String.valueOf(number);
        }
        return fizzBuzzResult;
    }
}
</source></div>
</div>

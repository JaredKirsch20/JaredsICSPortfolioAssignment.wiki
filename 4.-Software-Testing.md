Testing Software:

	- As discussed in the UNIX design, software should be tested as built
	
	- This can identify issues with the code early, when it is easy to identify and fix
	
	- Unit testing is early testing done to check each “unit” of a program
		○ Classes
		○ Methods

Unit Testing Tools:

	- Unit testing manually can be time consuming and slow down progress
	
	- Juint is automated tool to run tests more quickly. There are other tools which perform a similar task
	
	- We are using Junit 4

Making a Test Class:

	- A test class can be created from the tools menu. This will open a new junit test class
	
	- Functions much like a regular class. Field and methods can be written, but methods will be run as tests
	
	- Tests make use of assertions

Assertions:

	- An assertion statement will return a “pass” or “fail” under a test condition.

	- For example, we can assert that a method will return a known value for given inputs

	- Types:
		○ assertEquals()
		○ assertNotEqual()
		○ assertTrue()
		○ assertFalse()
		
		○ Full list of assertion types:  (will be linked if I remember to add it)
		
Writing a Test Case:

	- The class being tested can be instantiated as a field, or in the test itself
	
	- Anything that needs to be done before testing starts is done in setup()
		○ Including instantiating the class
		
	- Then test cases are written

Running Tests:

	- Once you have written your test, compile and run the test class
	
	- This will open a window which shows the status of the tests as “pass” or “fail”
	
	- More information is available for failed tests.

Testing Notes:

	- If a test fails, check your input and expected values first before going to check the methods
		○ Make sure your test is right before checking if your method is wrong
		
	- Assertions involving doubles/floats have an additional parameter: the tolerance of comparison. i.e. that the expected and actual values are within a certain range from each other
		○ Assert.assertEquals(sum (2.0, 3.0), 5.0, 0.01);
		
	- Void methods can be tested if they affect a variable/field in the program. Void methods which do not change any values cannot be tested automatically as they do not affect the program

![image](https://github.com/JaredKirsch20/JaredsICSPortfolioAssignment/assets/159041808/1e0e81b1-3531-46c0-98bd-2f0c6bf0abca)


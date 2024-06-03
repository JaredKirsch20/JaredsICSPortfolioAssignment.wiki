Subclasses and Inheritance is Translatable with other Coding Languages

Polymorphism:

	- Third Principle of Coding
	
	- “Many Forms”
	
	- Inherited methods can preform different tasks
		○ Same name
		○ Same arguments
		○ Different code body
		
	- Accomplished By Overriding
		○ Re-declare the method in the new class with new code

Abstract Classes:

	- NOT Abstract Data Classes!!!

	- Classes that cannot be used to create instances directly - functions as a template
	
	- Must be declared abstract in the class description
	
	- Methods can also be declared abstract - have no body
	
	- Regular methods and fields can also be included

	- Example: 
	abstract class Example{
		public abstract void aMethod();
		public abstract int anotherMethod(); 
	}
	
Modular Design:

	- Design by breaking a problem into smaller pieces: “Modules”
	
	- OOP Decomposition: Break the problem into smaller parts (objects) that deal with a part of the problem

Unix Philosophy:

	- Design philosophy for modular programs (Replace ‘program’ with ‘class’)
		○ Make each class do one thing well. To do a new job, build a new rather than complicate old classes by adding new “features” .
		
		○ Expect the output of every class to become the input to another, as yet unknown, class. Don’t clutter output with extraneous information.

		○ Design and build software, even OS, to be tried early, ideally within weeks. Don’t hesitate to throw away the clumsy parts and rebuild them.

Subclasses:

	- Inheritance is implemented by creating subclasses
		○ Classes that ‘extend’ an existing class
		
	- Anything that is public and protected will be inherited - private attributes are not

	- Example: public class MyClass{} //original class
		       public class NewClass extends MyClass{} //subclass
		
Accessing the Inherited Class:

	- Attributes from the super class can be accessed by using the ‘super’ keyword
		○ Within a method
		○ To access a field declared in the super class
		
Notes:

	- All classes that are inherited can be stored in a variable type of the class they extend
	
	- If a class cannot be extended, the ‘final’ keyword can be used in place of the ‘public’ keyword in the class definition (also used to hold a value)
	
	- Overriding and overloading can be done together on the same methods (I.e. a method can be overridden in a subclass and overloaded in the same class)
	
![image](https://github.com/JaredKirsch20/JaredsICSPortfolioAssignment/assets/159041808/f3fc7ec2-187a-4a16-b80e-70eb488fb3ba)

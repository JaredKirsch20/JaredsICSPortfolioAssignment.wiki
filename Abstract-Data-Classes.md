Data Abstraction:

	- Hides specific code from the user
	
	- Only shows relevant information

	- Controls Access to data

Access Control:

	- Restricts access to fields/methods from outside the class
	
	- Controls what can be accessed from where
	
	- Defined With Keywords
		○ Public - Visible outside class
		
		○ Protected - Not visible outside class, but can be used in related classes
		
		○ Private - Only visible within the class
		
		○ BLANK - in between public and protected. Only useable in current directory 
		
	- OOP (1/3.5) Principle of Encapsulation - Keep data abstracted from user
	
	- Example #1: public int num; 
	- Example #2: private int secretNum; 
	- Example #3: protected void aMethod () { //… }

Abstract Data Classes:

	- Define new data types
	
	- Contain fields, methods
	
	- Instantiated to provide for data, much like primitive types

Writing Abstract Classes:

	- What Data is Needed?
	
	- What level of access is needed?
		○ Fields are usually private

	- What functions are needed?
		○ Mutator Methods: Modify fields
		
		○ Accessor Methods: return the values of the fields
		
Example: Student Class:

	- Fields:
		○ Name
		
		○ Grade
		
		○ Courses

	- Methods:
		○ getName()
		
		○ getGrade()
		
		○ nextGrade()
		
		○ getCourses()
		
		○ setCourses()
		
	- Example in Code:

	public class Student{
		private String name; 
		private int grade;
		private String[] courses;
		
		Student (){
		//do constructor stuff
		}
		public String getName(){ 
		return this.name;
		}
		public int getGrade(){ 
		return this.grade;
		｝
		public void nextGrade(){ 
		this grade++;
		}
         }
Fields:

	- Variables which hold the data in the class
	
	- Almost always private or protected
	
	- Defined always at the top of the class
	
	- Instance level variables - can have different values in different instances 
	
	- Referred to using “this” keyword

Constructors:

	- Methods which create an instance of a class

	- Initializes fields with values
		○ Passed to the constructor
		
		○ Initialized to a default value
		
	- Can be overloaded to allow for instances to be created in different ways

	- Example in Code:

	Student (String n, int g, String[] c){
		this.name = n;
		this.grade = g;
		this.courses = c;
	}
	
Methods:

	- Provide access and interaction
	
	- Encapsulation - allows for only programmer defined operations with fields/data

	- Can be Accessor, Mutator, or other methods

	- Interact with the data in a particular instance

toString():

	- Commonly included to facilitate the display of data in an object
	
	- Also to when writing the data to a text file
	
	- Formats the fields into a specific string format, returns the string.
	
	- Example in Code:

	public String toString(){
		String s = this.name + “,” + this.grade + “,”;
		for (String c : this.course){
			s = s + c + “,”;
		}
		
		return s.substring (0, s.length() -1);
		
Static Methods:

	- Do not belong to an instance; belong to the class

	- Can be used for general functions or tasks which need to be done outside of an instance

	- Defined with the ‘static’ keywords after the access level

	- Can be called without an instance

	- Example in Code:

	public static double average (Student s){
		double av = 0;
		for(double g : s.getGrades()){
			av += g;
		}
		return av/s.getGrades().length;
	}

Object Data Structures:

	- Objects can be used to implement data structures as well as types

	- One example is the list:
		○ Made up of nodes
		
		○ Each node holds the data and the location of the next node - linked list
		
		○ Can also have a node that holds previous and next node - double linked list
		
		○ Example in Code:

		public class Node {
			private int data;
			private Node next;
			private Node prev; //for double linked list
		}
		
	- ArrayList: Single and double linked lists are sequential access, Arrays are random access. 
		○ Indexed
		
		○ No Fixed size
		
		○ Example in Code:

		import java.util.ArrayList;
		public class MyClass{
			ArrayList<int> nums;
			nums = new ArrayList<int>();
		}
			
	- ArrayList Functions:
		○ Access: get(i)
		
		○ Add Data: add(data)
		
		○ Remove Data: remove(i)
		
		○ Size: size()
		
		○ Can be converted into an array if needed

		○ Need to specify the type of array to be created: 
		
		○ Example in Code:

		int[] a = new int[nums.size()];
		a = nums.toArray(a);

![image](https://github.com/JaredKirsch20/JaredsICSPortfolioAssignment/assets/159041808/308a4825-4d7c-4d73-8e22-baf831c69cfe)

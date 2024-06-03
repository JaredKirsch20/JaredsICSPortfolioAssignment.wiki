Unified Modelling Language:

	- Provides a structured way to diagram an object oriented program
	
	- Visualizes classes and their connections
	
	- NOT a sliver bullet: 
		○ Only shows some of the structure, not full program
		○ Describes classes and interactions
		○ Not the only thing that needs to be planned
	
Class Diagram:

	- Describes a class and shows:
		○ Fields, Methods (not constructors. Mutators and Accessor methods can be omitted)
		
	- Attributes are listen by name, type, and parameters if needed (name : string) (grade : int) (courses[] : string)
	
Association:

	- In the class diagram, associations are shown as lines between two class diagrams
	
	- These indicate a connection between the two classes  

Composition:

	- Composition connections indicates that a class makes up part of another class
	
	- Many classes can compose a given class
	
	- Indicated with a dark diamond on one end if the line connecting this classes - the diamond is on the class composed by the other
	
	- Example: (Schools have to have students)

Aggregation:

	- Aggregation is similar to composition, however the main difference is that the objects in an aggregation scenario can exist independently of one another

Inheritance:

	- Principle of Inheritance: Classes can be written to expand existing classes
	
	- Derived classes have all the fields/methods of the class they are extending

	- Allows us to have generalization of objects

	- Example: Animal
		○ Cat
		○ Dog
		○ Rabbit

Generalization:

	- In UML diagrams, inheritance is referred to as generalization
	
	- One class can inherit from another; the first one is a generalization of the second
	
	- Common attributes can be declared in general, specifics in more specific
	
	- Data types can be “Backwards Compatible” when implemented in code
	
	- Indicated with an open arrow pointing to the general class
	
Creating UML Diagrams:

	- On Paper/Whiteboard

	- Specific UML Software
		○ Umbrello (PC App, Generates Code) 
		
		○ Drawio.com (Website)
	
	- IDE Feature or Plugin
		○ Plugins for Many IDEs (Visual Studio, Intelij)
		○ JGrasp built in; create diagram by doing a code outline

![image](https://github.com/JaredKirsch20/JaredsICSPortfolioAssignment/assets/159041808/96dad420-ff51-4b7d-9660-ab659182198c)


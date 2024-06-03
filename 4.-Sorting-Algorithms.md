Sorting Data:

	- Data stored in arrays can often be in a random order
	
	- Desirable for it to be ordered
	
	- Arrays must be sorted to achieve this

Sorting Algorithms:

	- Methods for sorting data
	
	- Different methods had different efficiencies
	
	- Indicated with “big O” notation 
		○ O(n), O(n^2), O(nlogn)

		○ N is the number of elements/operations in the algorithm

	- Bubble Sort
		○ Common for Smaller Numbers
		
		○ Steps:

		○ Checks first and second element

		○ If first is larger, swap

		○ Then check second and third

		○ If second is larger, swap

		○ Repeat for every element in list

		○ O(n^2)

		○ Not the worst but not very efficient.
		
	- Insertion Sort:
		○ Steps:

		○ Split the list into 2 parts: sorted and unsorted

		○ Select the first element in the unsorted list

		○ Find where it belongs in the sorted list and place it there

		○ Repeat

		○ O(n^2) 

		○ Faster than Bubble sort
		
	- Selection Sort:
		○ Steps:

		○ Split the list into sorted and unsorted

		○ Find the smallest element and put it in the list

		○ Repeat

		○ O(n^2)

		○ Faster than Bubble and Insertion
		
	- Recursive Functions:
		○ Functions which call themselves within their own body

		○ Alternative to iteration (loops)
		
		○ More memory intensive
		
		○ Smaller function implementation
	
		○ Require:
			§ Base Case (Exit Condition)
			§ General Case
			
		○ Base case must be the “exit”
	
	- Recursive Sorting:
		○ Splits the arrays into smaller pieces
		
		○ Repeats until 1 element

		○ Reassemble the list in order
	
	- Merge Sort:
		○ Divide the list into n sublists of 1 element
		
		○ Repeatedly merge sublists to produce a new sorted sublist until you have 1: the sorted list

		○ O(nlogn)
		
		○ Faster than all previous, but uses more memory.
	
	- Bogo Sort (Mainly a Joke):
		○ Instant list sort

		○ Randomizes array

		○ If its sorted: Yay!

		○ If not, randomizes again and checks

		○ Repeat until properly sorted

		○ O(n *n!)

		○ Probably the least efficient way to sort in every way possible.
		
![image](https://github.com/JaredKirsch20/JaredsICSPortfolioAssignment/assets/159041808/b0c2503f-f68e-4b87-9633-ad4e04150b94)

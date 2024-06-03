List = Any kind of List Method

What’s Searching?

	- Finding a specific value in an array or list
		○ Called a ‘key’
		
	- Generally want to return the location (i.e. index)
		○ If a copy is needed, this can be done with the index
		
	- As with Sorting, there are fast and slow ways to do this
		
	- Assume that all values in the array are unique

Linear Search:

	- Iterate through the list and check each element
	
	- If it matches the key, return the index
	
	- If not found, return an indicator (e.g. -1)

	- Advantage: Works with sorted or unsorted list
	
	- O(n)

Finding Extremes:

	- If searching for an extreme (largest or smallest value), then the search can be simpler
		○ Sort the list
			§ 1st value is smallest
			§ Last value is largest

		○ O(1) (plus whatever the sort is)

Binary Search:

	- Requires a sorted list
		○ Check the middle value of list against the key
			§ If key is smaller, take the upper half of the list
			§ If key is larger, take the lower half of the list

		○ Check the middle value of that list and repeat until the value is found (or not)

		○ O(log n)

		○ Can be recursive or iterative

![image](https://github.com/JaredKirsch20/JaredsICSPortfolioAssignment/assets/159041808/ab0f3696-8293-4e77-9930-09e81b3d21e4)

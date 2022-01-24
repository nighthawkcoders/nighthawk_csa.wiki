### Information about Selection Sort, Insertion Sort, Merge Sort
For the AP exam, there are three main sort algorithms you will need to know and be able to use fluently: insertion, merge, and selection sort.

1. **Selection Sort** [Lecture on Arrays/ArrayLists](https://apclassroom.collegeboard.org/8/home?apd=c764t0gw1z&unit=7)

Selection sort is a linear sort algorithm as it moves from index [0] to [n-1]. In an inner loop it in a second linear loop that compares two elements (like seen in the visual below) and notes which is smallest, after cycling to the end it swaps the smallest number to the lowest in the round.

<img src="https://www.w3resource.com/w3r_images/selection-short.png" height="200">

2. **Insertion Sort** [Lecture on Arrays/ArrayLists](https://apclassroom.collegeboard.org/8/home?apd=dq1xzt1e35&unit=7) -- [Sample code that Sorts Objects](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/DataOps/LinkedLists/CircleQueue.java#L169-L206)

Insertion sort is another linear algorithm that sorts elements from index [0] to index [n-1].  In the inner loop of this algorithm, it find the gap, insertion point for the next item and inserts it.  Each inner loop leave the list partially sorted according to outer loops index.

<img src="https://media.geeksforgeeks.org/wp-content/uploads/insertion_sort-recursion.png" height="200">

3. **Merge Sort** [Algorithm part 1](https://apclassroom.collegeboard.org/8/home?apd=14ybgme7em&unit=10), [Algorithm part 2](https://apclassroom.collegeboard.org/8/home?apd=yrqb7lfza1&unit=10)

This algorithm uses a divide and conquer algorithm, versus linear algorithm of insertion or selection sort.  Looking at it can be complicated, but it is more simple than it looks. It divides the array into two different groups recursively, until it gets only two to compare, swaps if necessary.   Then it pops out of the recursion, observe the cascading and then the inverted assembly in illustration, after pop it puts each split group back together through a sorted comparison.  

<img src="https://miro.medium.com/max/661/1*7Kox4Bll0Ddvb0td1tiXsg.png" height="200">



### Challenge, analyze sorting by writing algorithm(s), then determine efficiency through measuring Time, counting Compares and counting Swaps.  Determine Big O notation of algorithm.   [Video Support](https://apclassroom.collegeboard.org/8/home?apd=orq8ugre6u&unit=7)
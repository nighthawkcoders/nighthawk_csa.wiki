### Information about Selection Sort, Insertion Sort, Merge Sort
For the AP exam, there are three main sort algorithms you will need to know and be able to use fluently: insertion, merge, and selection sort.

1. **Selection Sort** [Lecture on Arrays/ArrayLists](https://apclassroom.collegeboard.org/8/home?apd=c764t0gw1z&unit=7)

Selection sort is similar to the insertion sort as it moves from index [0] to [n-1]. It compares two elements (like seen in the visual below) and notes which is smallest, after cycling to the end it swaps the smallest number to the lowest in the round.

<img src="https://www.w3resource.com/w3r_images/selection-short.png" height="200">

2. **Insertion Sort** [Lecture on Arrays/ArrayLists](https://apclassroom.collegeboard.org/8/home?apd=dq1xzt1e35&unit=7) -- [Sample code that Sorts Objects](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/DataOps/LinkedLists/CircleQueue.java#L169-L206)

This is a recursive sort algorithm that sorts elements in an array or list as if we were playing cards. It is one of the simplest sort algorithms. It simply moves from index [0] to index [n-1] recursively.
Insertion sort is used in this lab utilizing Java's built in class for it, but you will need to know how to utilize it by hand for the AP exam.

<img src="https://media.geeksforgeeks.org/wp-content/uploads/insertion_sort-recursion.png" height="200">

3. **Merge Sort** [Algorithm part 1](https://apclassroom.collegeboard.org/8/home?apd=14ybgme7em&unit=10), [Algorithm part 2](https://apclassroom.collegeboard.org/8/home?apd=yrqb7lfza1&unit=10)

Much more efficient than the insertion sort, the Merge Sort is highly efficient in sorting data in Java. Looking at it can be complicated, but it is fairly simple. It dives the array into two different groups, sorts each group, and then puts them together. This is known as **divide and conquer**

<img src="https://miro.medium.com/max/661/1*7Kox4Bll0Ddvb0td1tiXsg.png" height="200">



### Challenge, analyze sorting by writing algorithm(s), then determine efficiency through measuring Time, counting Compares and counting Swaps.  Determine Big O notation of algorithm.   [Video Support](https://apclassroom.collegeboard.org/8/home?apd=orq8ugre6u&unit=7)
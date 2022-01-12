## College Board Focused Concepts and Algorithms.  Refer to the README for additional resources and details.
#### This Tech Talk will only focus on Statics, ENUMs, the Object Class, and Inheritance Hierarchies.

#### [README](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/DataOps/DataOps.md)
#### [Java Code](https://github.com/nighthawkcoders/nighthawk_csa/tree/master/src/main/java/com/nighthawk/csa/mvc/DataOps)
#### [Frontend](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/templates/mvc/stringops.html)

### Runtime overview [Data Ops Runtime](https://csa.nighthawkcodingsociety.com/mvc/dataops). 

#### The runtime illustrates usage of Radio Buttons (ENUMs) and Check Boxes which triggers backend Filtering 
<img src="https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/static/images/Filtering.png" height="100"> 

#### The result is displayed as a Sorted List 
<img src="https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/static/images/Sorting.png" height="200">

### Required.  Pull and/or copy code and run Alphabet, CupCakes, and Animal testers.  
1. Describe important Use Cases in these examples using Static.
1. Explain default properties of an Enum ... Static?  Public or Private?  Final?
1. Enumerate some methods of the Object Class, or any Class.
1. Observe and describe class and object hierarchies when initializing, passing, and casting Objects.

### Extra Credit Challenges.
1. Fun. Solve the 3 Musketeer Password: 14*&*41
1. CB learning. Hack: Add a password generating Class to the package, create Tester and generate 10 passwords for review.  Password is at least 8 characters—the more characters. A mixture of both uppercase and lowercase letters. A mixture of letters and numbers. Inclusion of at least one special character, e.g., ! @ # ? ], do not use < or >.
1. PBL expertise.  Add data set to the Controller tester.
1. PBL expertise.  Add to Frontend view.


### Information about Enums
Enums look confusing but are fairly simple. They are used to declare constants and are frequently used in higher-level Java to avoid errors and improve compile time. They are much more efficient at checking things in if/switch statements. An example of a enum can be whenever we need to utilize any color in Java - we depend on the built-in "Color" class and get a color by calling Color.<COLOR>, for example Color.BLUE. Each color is constant and does not change - it simply holds RGB characteristics that allow Java to use that specific color.

Here's a simple example of the usage of an enum:

<img src="https://appdividend.com/wp-content/uploads/2019/05/Java-Enum-Tutorial-With-Example-Enumeration-Class-in-Java.png" height="500" width = "500">


### Information about Insertion, Merge, & Selection Sort
For the AP exam, there are three main sort algorithms you will need to know and be able to use fluently: insertion, merge, and selection sort.

1. **Insertion Sort**
This is a recursive sort algorithm that sorts elements in an array or list as if we were playing cards. It is one of the simplest sort algorithms. It simply moves from index [0] to index [n-1] recursively.
Insertion sort is used in this lab utilizing Java's built in class for it, but you will need to know how to utilize it by hand for the AP exam.
<img src="https://media.geeksforgeeks.org/wp-content/uploads/insertion_sort-recursion.png" height="200">

2. **Merge Sort**
Much more efficient than the insertion sort, the Merge Sort is highly efficient in sorting data in Java. Looking at it can be complicated, but it is fairly simple. It dives the array into two different groups, sorts each group, and then puts them together. This is known as **divide and conquer**
<img src="https://miro.medium.com/max/661/1*7Kox4Bll0Ddvb0td1tiXsg.png" height="200">

3. **Selection Sort**
Selection sort is fairly simple and similar to the insertion sort as it moves from index [0] to [n-1]. It compares two elements (like seen in the visual below) and notes which is smallest, replacing the smallest number to the lower element.
<img src="https://www.w3resource.com/w3r_images/selection-short.png" height="200">


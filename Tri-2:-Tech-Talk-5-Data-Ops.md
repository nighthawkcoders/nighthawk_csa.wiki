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

### Hierarchy of Objects
Every 'Object' contains a Hierarch.  'Object' itself being the 1st or primordial object of Java.  In DataOps the object 'Generics' was created to serve as an hierarchical basis of all object used in this package.  All other objects in this example extend from 'Generics'.   FYI, under the hood 'Generics' is extended from 'Object'.

<img src="https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/static/images/objects.png" height="200">


### Usage of Static, Interface, Implements, Abstract, Overrides
These key words are used several times in the Object Hierarchy described above.  Take two minutes and find where they are used.  Tell me line(s) of code to present and come up and tell me about usage and purpose (0.1 extra credit if we get applause from audience, any team that does not participate will receive a -0.1)


### Information about Enums
Enums look confusing but are fairly simple. They are used to declare constants and are frequently used in higher-level Java to avoid errors and improve compile time. They are much more efficient at checking things in if/switch statements. An example of a enum can be whenever we need to utilize any color in Java - we depend on the built-in "Color" class and get a color by calling Color.<COLOR>, for example Color.BLUE. Each color is constant and does not change - it simply holds RGB characteristics that allow Java to use that specific color.

Here's a simple example of the usage of an enum:

<img src="https://appdividend.com/wp-content/uploads/2019/05/Java-Enum-Tutorial-With-Example-Enumeration-Class-in-Java.png" height="500" width = "500">

### Required.  Pull and/or copy code and run Alphabet, CupCakes, and Animal testers (Part of going beyond Warm body).  
1. Describe important Use Cases in these examples using Static.
1. Explain default properties of an Enum ... Static?  Public or Private?  Final?
1. Enumerate some methods of the Object Class, and why they are in any Class.
1. Observe and describe class and object hierarchies when initializing and passing objects.  
1. Explain casting Objects, illustrate.

### Extra Credit Challenges (Individual .25 grading in Tutorial this week).
1. Fun. Solve the 3 Musketeer Password: 14*&*41
1. CB learning. Hack: Add a new password generating Class that extends Generics to the package, create Tester and generate 10 random passwords.  Each password is at least 8 characters—the more characters. A mixture of both uppercase and lowercase letters. A mixture of letters and numbers. Inclusion of at least one special character, e.g., ! @ # ? ], do not use < or >.



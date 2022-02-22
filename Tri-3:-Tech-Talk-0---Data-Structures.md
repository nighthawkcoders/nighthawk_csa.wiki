# "Data Structures as a class was put in place to have students go beyond CB and become algorithmic ready College or beyond"

## Tri3 is a Data Structures class. 

In APCSA 1-2, in the first two Tris, we focused on CB Unit 1-10. Here they are and weights on testing ...

<img src="https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/static/images/csaweights.png" height="400">

### What is Data Structures?
A data structure is a method of organizing data. Think of a variable holding a single integer value(ex: int n=4;) or sequences of numbers(ex: int[] numbers=new int[]{ 1,2,3 };) or tables of data, or databases: these are all well-defined data structures. Data Structures and organizing data will require students to become more algorithmic in coding.
   
![DS](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/static/assets/DataStrucs.jpg)  

## Data Structures and Algorithms are a critical part of computer science education.  
### Do Data Structures and Algorithms Work Together?  

![program](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/static/assets/Algo-plus-DS-program.jpg)   

There are many algorithms for different purposes and they interact with different data structures. Think of algorithms as dynamic underlying pieces that interact with data structures.
Together, data structures and algorithms combine and allow programmers to build whatever computer programs they’d like. Well managed data structures and algorithms ensures well-optimized and efficient code.  

## Programming Paradigms:
Data Structures and Algorithms can be written using different paradigms. A paradigm is an approach or a methodology or a strategy to be followed for writing software applications.

### Imperative Paradigm

In computer science, imperative programming is a programming paradigm that uses statements that change a program's state. An imperative program consists of commands for the computer to perform to achieve a result. Imperative programming focuses on describing "how" a program code works.

Procedural programming is a type of imperative programming in which the program is built from one or more procedures (also termed subroutines or functions). Structured programming or modular programming in general have been promoted as techniques to improve the maintainability and overall quality of imperative programs.

Python, which many used last year, is mostly know for its Procedural paradigm.  Python is a versatile programming language with many user-defined data structures and algorithms.

### Object Oriented Paradigm
Object Oriented programming (OOP) is a programming paradigm that relies on the concept of classes and objects. It is used to structure a software program into simple, reusable pieces of code blueprints (usually called classes), which are used to create individual instances of objects.

OOP models complex things as reproducible, simple structures.  Reusable, OOP classes can be used across programs by simply making an object.  We have learned about many key aspects of OOP.

1. Defining Classes with a Constructor and Instance variables
1. Protecting information through Encapsulation (setters, getters)
1. Extending Classes to maximize code reuse
1. Creating subclass-specific behavior through polymorphism


In both Imperative and OOP there are some Common Data Structures and Algorithms: 

Data Structures:  
Arrays/Lists, Java Array illustrated:
```java
public static Animal[] animalData() {
	return new Animal[]{
	        new Animal("Lion", 8, "Gold"),
	        new Animal("Pig", 3, "Pink"),
		new Animal("Robin", 7, "Red"),
		new Animal("Cat", 10, "Black"),
		new Animal("Kitty", 1, "Calico"),
		new Animal("Dog", 14, "Brown")
	};
}
```

Dictionaries/HashMaps, Java HashMap illustrated
```java
private final Map<String, Integer> OPERATORS = new HashMap<>();
    {
        // Map<"token", precedence>
        OPERATORS.put("*", 3);
        OPERATORS.put("/", 3);
        OPERATORS.put("%", 3);
        OPERATORS.put("+", 4);
        OPERATORS.put("-", 4);
    }
```

Algorithms always accompany data structures:  
For example, Algorithm for SORT: How do we accomplish this? We take an input through a function and transform it to an output through a series of steps. In this case, we use a Python while/for loop to go through each value and shift it to a lower position if it is lower in value into a sub-selection of the list until every element in the array is dealt with.

### Today's learning considerations will focus on the following(All of these concepts should be familiar and in your final Create Task):
* A. Observe variable assignments
* B. Study selection/if, iteration/loops and zero based counting
* C. Study lists, two-dimensional (2D) lists
* D. Do the above using the procedural paradigm using Python functions(def)


### #Do these exercises now in Intellij, in pairs/trios, later we will be adding it to replit with menu similar to [Nighthawk Replit Console Project](https://csp.nighthawkcodingsociety.com/y2022/replit):
1. Write a python function to swap two numbers.  Identify variable assignment in your code.  
 For example:  
              age1 = 21  
              age2 = 16  
              print(age1,age2)  
              # write a python function to swap age with lowest age first  
              print(age1, age2)

2. Write a python program to print a 3x3 formatted matrix as shown below, using lists and nested loops.      
Make note of 2d array, loop/iteration and zero based counting.  
matrix =  [ [1,2,3],[4,5,6],[7,8,9] ]
#write a function to output the formatted matrix :  
1  2  3  
4  5  6  
7  8  9   


### Be ready for more code code code :-)








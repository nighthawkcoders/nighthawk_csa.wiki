# "Data Structures 2, extends AP CSA 1-2 to 3 trimesters

## This class was put in place to have students become AP test ready, Algorithmic ready, and prepare for College or beyond"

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



### Data Structures:
In both Imperative and OOP there are some Common Data Structures.  Defining structure to hold and manipulate data is the key to all programming.
  
* Arrays/Lists, Java Array illustrated:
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

* Dictionaries/HashMaps, Java HashMap illustrated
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

* Algorithms always accompany data structures  
For example, Algorithm for the Fibonacci sequence: How do we accomplish this? We take an input through a function and transform it to an output through a series of steps. In this case, we use a Java recursion to go until limit value is reached, each step it is adding to the data
structure.

Fibonacci initialization algorithm
```java
    /*
    Recursive methods contains an escape, in this  "base condition" with a limit
    VERY IMPORTANT... recursion requires pre-decrement, post-decrement will not occur until unstacking
    */
    private void initRecurse(long limit, long[] f) {
        if (limit == 0) return;                                 //exit condition
        super.setData(f[0]);
        // observe this syntax and function, many think of recursion as another way to do iteration
        initRecurse(--limit, new long[]{f[1], f[0] + f[1]});
    }
```

Output of Fibonacci initialization
```text
Init method = Recursion
Init time = 34000
Fibonacci Number 20 = 4181
Fibonacci List = [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181]
```


### Start and Individual Java Project 
In Tri3, you will be building a "Data Structures Project".  You may consult with this as pairs or study groups, but everyone will have their own GitHub repository.  

Before you start on data structures you should create a GitHub repository and allow for it to be connected and run through Replit.   Review the requirements for Replit to GitHub version control.   Spend some time reviewing comments in the Menu code below, you need to "**Comment the Heck out of your Project**".  Adapt this menu code for your "Individual Data Structures Project" and some things from Tri 2 or before.

```java
/*
Creator: Nighthawk Coding Society
Mini Lab Name: Hello Series, featuring Monkey Jumpers
Level: Easy
*/

/* 
Imports allow you to use code already written by others.  
Java has many standard libraries. The names around the dots in import often give you a hint to the originator of the code.
 */
import java.util.Scanner; //java library for user input

/** Main - entry point class for this project
1.'C' and Java have a main function/method that is the ENTRY into code execution. Both languages need a file to contain that ENTRY method/function.  Common convention for 'C': main.c.  Convention for Java: Main.java.
2. Replit requires a "Main.java" file and a main class ("public Class Main").  Inside the class it expects a method named "public static void main(String[] args)"."
3. Conventions and structures are part of a programming language and the tools you use.  Python people like to pick on these Java conventions, saying they are difficult.  What do you think? 
*/
public class Main {   //Everything in Java is inside a class, Squigs, Squigalies, or Curly brackets denote a code block in Java.  This is the beginning of class code block.

    /** main - entry point method for this project
    main is the entry or pri·mor·di·al code block for Java
    */
    static public void main(String[] args)  {  // open squig begins the method
        menu(); // 'coder' defined method/function call to a different code block
    } // close squig ends the method.  What did this method do?

    /**
     * menu - method that is activated by main, this will perform Java code
     */
    public static void menu() {
        //Primitive types: AP CSA Unit 1 
        int selection;  //user selection variable of type Inteteger

        //Using a Class: AP CSA Unit 2
        //Scanner is well know Java class for text based input
        Scanner scan = new Scanner(System.in);  //defining an object to scan/get input from user, notice the use of "new", this means you are making an object of type Scanner.

        //System.out.println -  A Class or Static method call that is used to output a message to the terminal.  
        //The block of outputs below is used to present a menu to the user. 
        System.out.println("-------------------------\n");
        System.out.println("Choose from these choices");
        System.out.println("-------------------------\n");
        System.out.println("1 - Hello");
        System.out.println("2 - Printy");
        System.out.println("3 - Loopy");
        System.out.println("4 - Classy Print");
        System.out.println("5 - Classy Poem");
        System.out.println("6 - Binary");
        System.out.println("7 - Termy");
        System.out.println("0 - Quit");

        //Using Scanner Class to get integer as input
        selection = scan.nextInt();  //Using nextInt() method to get an integer value

        //Control Statements: AP CSA Unit 3
        //Switch or Switch/Case is used to evaluate the input and execute the case that matches the selection.
        switch (selection) {
            case 0:
                return;
            case 1:
                //Prints message to console/terminal
                System.out.println("Hello, World of Monkeys!");
                break;
            case 2:
                //Using a Class: AP CSA Unit 2
                //Run Printy main method with null parameter
                Printy.main(null);
                break;
            case 3:
                //Using a Class: AP CSA Unit 2
                //Run MonkeyLoop() constructor and run a method from temporary object, defined in class
                new MonkeyLoop().printPoem();
                break;
            case 4:
                //Using a Class: AP CSA Unit 2
                //Run MonkeyList() constructor and run a method from temporary object, defined in class
                new MonkeyList().print();
                break;
            case 5:
                //Using a Class: AP CSA Unit 2
                //Create object to run methods from Classy.java
                MonkeyList ml = new MonkeyList();
                ml.print();
                ml.printPoem();
                break;

            case 6:
                //Using a Class: AP CSA Unit 2
                //Run Biny main method with null parameter
                Biny.main(null);
                break;

            case 7:
                //Run Termy main method with null parameter
                Termy.main(null);
                break;
                    
            default:
                //Prints error message from console
                System.out.println("Unexpected choice, try again.");
        }

        //Recursion: AP CSA requirement 10 
        //Calling the menu() method inside of the menu() code block is called recursion.
        //Using recursion we provide the ability to stay in program and select and additional option.
        //Repeating an operation is often called iteration.  Recursion is a special form of iteration.
        menu();
    }

}
```

### Challenges

1. Write a new/alternative menu using Java with a data structure, try, and catch.  Here is a sample in Python, that work off an options list.  List is formatted as {0: ["Title", Method]}.  Instead of Method you may want pass an object and have a standard method to be run, perhaps have a late binding Class that abstracts a required method.  Use your learning to figure out a dynamic menu, versus fixed content menu illustrated above.

```python
"""
menuy.py - function style menu
"""


# Main menu example
def menu(banner, options):
    # header for menu
    print()
    print(banner)

    # build a dictionary from options
    prompts = {0: ["Exit", None]}
    for op in options:
        index = len(prompts)
        prompts[index] = op

    # print menu or dictionary
    for key, value in prompts.items():
        print(key, '->', value[0])

    # get user choice
    choice = input("Type your choice> ")

    # execute selection
    try:  # try converting to integer
        # convert to number
        choice = int(choice)
        if choice == 0:  # exit choice, stop loop
            return  # return means leave function
        try:  # try to run as playground function
            action = prompts.get(choice)[1]
            exec(open(action).read())
        except:
            try:  # try to run as function
                action()
            except:
                print(f"Bad action: {action}")
            # end function try
        # end playground try
    except ValueError:  # not a number error
        print(f"Not a number: {choice}")
    except:  # traps all other errors
        print(f"Invalid choice: {choice}")
    # end validation try

    menu(banner, options)  # recursion, start menu over again
```

2. Write a Java Class with Method(s) to swap two numbers and add to Menu.  Key learning 1: Pass-by-Value and Pass-by-Reference are two key concepts when passing parameters through code, to do a Swap you will need to consider changing value in the referenced objects.  Key learning 2: Swap is a fundamental concept when sorting data.  Key learning 3: start working with toString method, this method is used to represent data in Class using a formatted String.  Here is some starter code on creating a Class to swap values by reference by creating you own data type... 

```java
public class IntByReference {
    private int value;

    // Hack: create IntByReference, swapToLowHighOrder and toString methods

    // static method that enables me to see numbers swapped by reference (before, after)
    public static void swapper(int n0, int n1) {
        IntByReference a = new IntByReference(n0);
        IntByReference b = new IntByReference(n1);
        System.out.println("Before: " + a + " " + b);
        a.swapToLowHighOrder(b);  // conditionally build swap method to change values of a, b
        System.out.println("After: " + a + " " + b);
        System.out.println();
    }

    // static main method that provides some simple test cases
    public static void main(String[] ags) {
        IntByReference.swapper(21, 16);
        IntByReference.swapper(16, 21);
        IntByReference.swapper(16, -1);
    }
}
```

Output of swapper print
```java
Before: 21 16
After: 16 21

Before: 16 21
After: 16 21

Before: 16 -1
After: -1 16
```

3. Write a Java program to print a formatted matrix in ways shown below, add to menu.  Arrays and nested loops are fundamental to data structures.  Key learning 1: use the toString method to format and output String, using toString is a common way to see the data inside and object.  Key learning 2: college board requires familiarity with 2D-arrays, accessing cells using nested for loops is standard way to extract data from a matrix.  

Output the 2D Arrays, write code to perform output as shown.  

```java
public class Matrix {
    private final int[][] matrix;

    // store matrix
    public Matrix(int[][] matrix) {
        this.matrix = matrix;
    }

    // Hack: create toString method using nested for loops to format output of a matrix
    

    // declare and initialize a matrix for a keypad
    static int[][] keypad() {
        return new int[][]{ { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 }, {-1, 0, -1} };
    }

    // declare and initialize a random length arrays
    static int[][] numbers() {
        return new int[][]{ { 0, 1 },
                { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 },
                { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 } };
    }

    // tester method for matrix formatting
    public static void main(String[] args) {
        Matrix m0 = new Matrix(keypad());
        System.out.println("Keypad:");
        System.out.println(m0);

        Matrix m1 = new Matrix(numbers());
        System.out.println("Numbers Systems:");
        System.out.println(m1);
    }

}
```

Output of matrix print
```text
Keypad:
1 2 3 
4 5 6 
7 8 9 
  0   

  0   
9 8 7 
6 5 4 
3 2 1 

Numbers Systems:
0 1 
0 1 2 3 4 5 6 7 8 9 
0 1 2 3 4 5 6 7 8 9 a b c d e f 

f e d c b a 9 8 7 6 5 4 3 2 1 0 
9 8 7 6 5 4 3 2 1 0 
1 0 
```

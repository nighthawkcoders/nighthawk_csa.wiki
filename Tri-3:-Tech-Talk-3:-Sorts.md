# Write Sort algorithms and Analyze data
During Trimester 2 we discussed [Sort algorithms](https://github.com/nighthawkcoders/nighthawk_csa/wiki/Tri-2:-Tech-Talk-7-Sorts) and some of there differences.  Now it is time to learn more about these algorithms and make some analytics observation.

* Note most of the algorithms have discussion videos on College Board.
* There are hundreds of resources for all of these on Google and in YouTube videos.

### Objective 1: Build all of these into a data structures.
* CB wants you to work with Bubble Sort, Selection Sort, Insertion Sort and Merge Sort.
* Build custom sorts of these type.

### Objective 2: Perform analysis on all of these sorts using 5,000 random pieces of data.
* Build a GitHub page that describes Sort implementations and the Big O complexity of these Sorts.
* Establish analytics including time, comparisons and swaps. Average the results for each each sort, run each at least 12 times and calculate an average.  You should through out High and Low when doing analysis.  Often there is initial loading of libraries or other factors that may not be directly associated with the sort.
* Make a final/judgement on best sort considering Data Structure loading, Comparisons, Swaps, Big O complexity, and Time.

### Blow me away for auto 100% on all Data Structures work  :  
* Perform sorting and analysis on your own Data Structure and skip but incorporate requirements from Objective #2.
* Defend it in Live Grading with Teacher satisfaction.
* Requirements... Requires GitHub Pages, Analysis.  Requires Talk about it.  
* Purpose is to build data structure with functionality similar to what was done on ArrayList sort method.
* Must be done on your own data structure.  Must contain minimum of 3 different Sorts, merge sort would be amazing.
* Allows you to receive maximum credit on the DS1, DS2, and Sorts.  Also, maximum credit on Menu if it is of Quality and Organized.
* Allows you option to skip any "mandatory CB study activities" in 4 weeks after Spring Break with automatic A. 
* My sample of [Insertion Sort on Link List](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/utility/LinkedLists/CircleQueue.java#L168-L209).   

### Hints
* Here is some basic code for timing an ArrayList using built in sort.  Run to see sample output.
```java
// package com.foo.sort;

import java.time.Duration;
import java.time.Instant;
import java.util.ArrayList;
import java.util.Comparator;

public class Sorts {
    private final ArrayList<Integer> data = new ArrayList<>();
    private final Duration timeElapsed;

    public Sorts(int size) {
        Instant start = Instant.now();  // time capture -- start
        // build an array
        for (int i = 0; i < size; i++) {
            data.add((int)(Math.random() * (size+1)));
        }
        // use Inheritance and Polymorphism to replace data.sort with your own algorithm
        data.sort(Comparator.naturalOrder());
        Instant end = Instant.now();    // time capture -- end
        this.timeElapsed = Duration.between(start, end);
    }

    public ArrayList<Integer> getData() {
        return data;
    }

    public int getTimeElapsed() {
        return timeElapsed.getNano();
    }


    public static void main(String[] args) {
        int sum=0, time=0, TIMES=12, SIZE=5000;

        for(int i=0; i< TIMES; i++) {
            Sorts s = new Sorts(SIZE);
            for(int j = 0; j<s.getData().size(); j++) {
                // To see data, uncomment next line
                // System.out.println(s.getData());
                sum += s.getData().get(j);
            }
            System.out.println("Average random: " + sum / ((i+1)*SIZE));
            System.out.println("Nanoseconds: " + s.getTimeElapsed());
            time += s.getTimeElapsed();
        }
        System.out.println("Average random: " + sum / (TIMES*SIZE));
        System.out.println("Total Nanoseconds: " + time );
        System.out.println("Total Seconds: " + time /1000000000.0);
    }

}
```
 
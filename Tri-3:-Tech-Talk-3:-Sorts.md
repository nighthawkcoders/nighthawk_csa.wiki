# Write Sort algorithms and Analyze data
During Trimester 2 we discussed [Sort algorithms](https://github.com/nighthawkcoders/nighthawk_csa/wiki/Tri-2:-Tech-Talk-7-Sorts) and some of there differences.  Now it is time to learn more about these algorithms and make some analytics observation.

* Note most of the algorithms have discussion videos on College Board.
* There are hundreds of resources for all of these on Google and in YouTube videos.

### Objective 1: Build all of these into your data structures.
* Here are the Sorts that CB wants you to work with and should work well with Queue that students developed in earlier labs: Bubble Sort, Selection Sort, Insertion Sort
* Consider Quick Sort and Merge Sort and its nature.  Build a custom Merge Sort using a data structure that supports binary analysis.

### Objective 2: Perform analysis on all of these sorts using 5,000 random pieces of data.
* Build a Wiki that describes your Sort implementations and the Big O complexity of that implementation.
* Establish analytics for comparisons and swaps average to perform each sort, run each at least 10 times and calculate an average
* Additionally, establish a timer and calculate average time for each of the sorts.
* Make a final/judgement on best sort considering Data Structure loading, Comparisons, Swaps, Big O complexity, and Time.

### Hints
* Here is some basic code for timing an ArrayList sort
```java
package com.nighthawk.csa.hacks;

import java.time.Duration;
import java.time.Instant;
import java.util.ArrayList;
import java.util.Comparator;

public class Sorts {
    private ArrayList<Integer> data = new ArrayList<>();
    private Duration timeElapsed;

    public Sorts(int size) {
        Instant start = Instant.now();  // time capture -- start
        // build an array
        for (int i = 0; i < size; i++) {
            data.add((int)(Math.random() * size));
        }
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
        int sum=0, TIMES=10, SIZE=5000;

        for(int i=0; i< TIMES; i++) {
            Sorts s = new Sorts(SIZE);
            //System.out.println(s.getData());
            System.out.println("Nanoseconds: " + s.getTimeElapsed());
            sum += s.getTimeElapsed();
        }
        System.out.println("Average    : " + sum / TIMES);
    }

}
```
* Here is sample output
```text
Nanoseconds: 7356000
Nanoseconds: 3186000
Nanoseconds: 1808000
Nanoseconds: 1625000
Nanoseconds: 1585000
Nanoseconds: 1593000
Nanoseconds: 1627000
Nanoseconds: 1595000
Nanoseconds: 1624000
Nanoseconds: 1603000
Average    : 2360200
```
 
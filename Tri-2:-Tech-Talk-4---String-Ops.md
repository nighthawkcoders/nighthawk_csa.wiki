# String Ops: Background and Creation
String Ops was inspired by College Board **FRQ2**.  After reviewing the _LightingSequence gradShow_ concept and thinking about what was being asked...
* FRQ2 was determined to be mostly String methods, except for final calculation.  The hypotenuse calculation seemed out of place and was omitted from String Ops.
* [Java Code](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/StringOps/StringSeqModel.java) was created and adapted to be more generic, but contains the same basic operations.  Building the _LightingSequence gradShow_ a [Tester method](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/StringOps/StringSeqModel.java#L147-L186) mimics the dialog of FRQ2.  
* This Java Code contains a lot more error checking than perhaps required if you were to boiler plate the input for the FRQ2, however, you could consider checking for lengths or out of range values should be in the implementations.  This error checking evolved as free form user input was excepted via the remainder of the PBL project.
* Building a Class of this quality is considered "above average" and would likely help student achieve a 4 or 5 on AP exam.

# String Ops: Model View Control additions
Considering _LightingSequence gradShow_ and thinking about a more extreme use case, the String Ops package evolved into an MVC use case. 
 The View focused on inputs and generating messages.  The Control focused on receiving requests and returning responses in a RESTful API programming style.   Here are some additional details...
* Following [Fibonacci](https://github.com/nighthawkcoders/nighthawk_csa/tree/master/src/main/java/com/nighthawk/csa/mvc/Fibonacci) MVC style,  [String Ops](https://github.com/nighthawkcoders/nighthawk_csa/tree/master/src/main/java/com/nighthawk/csa/mvc/StringOps) was generated using the same Package, Model, and Control pattern.  Added was a local 
* [View Code](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/templates/mvc/stringops.html) is similarly placed in resources under [MVC directory](https://github.com/nighthawkcoders/nighthawk_csa/tree/master/src/main/resources/templates/mvc).
* Between View and Control there is an established contract on how the request and response system will work. [Control Body](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/StringOps/StringSeqController.java#L24-L32) and [Control Actions](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/java/com/nighthawk/csa/mvc/StringOps/StringSeqController.java#L34-L75) allow connection between MVC layers.



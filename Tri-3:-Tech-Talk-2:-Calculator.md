# Calculator using Stacks, ArrayLists
In Tech Talk 1 you should have made your own Stack.   This will be an important Data Structure as you build a Calculator.

### Calculator Theory
* In mathematics, an expression or mathematical expression is a finite combination of symbols that is well-formed according to rules that depend on the context.
* In computers, expression can be hard to calculate with precedence rules. In computer math we often convert strings into Reverse Polish Notation (RPN) using the [Shunting-yard algorithm](https://en.wikipedia.org/wiki/Shunting-yard_algorithm).  Review Wikipedia diagram and the code and you will see the need for a Stack.

```java
// Takes tokens and converts to Reverse Polish Notation (RPN), this is one where the operator follows its operands.
    private void tokensToReversePolishNotation () {
        // contains final list of tokens in RPN
        this.reverse_polish = new ArrayList<>();

        // stack is used to reorder for appropriate grouping and precedence
        Stack tokenStack = new Stack();
        for (String token : tokens) {
            switch (token) {
                // If left bracket push token on to stack
                case "(":
                    tokenStack.push(token);
                    break;
                case ")":
                    while (tokenStack.peek() != null && !tokenStack.peek().equals("("))
                    {
                        reverse_polish.add( (String)tokenStack.pop() );
                    }
                    tokenStack.pop();
                    break;
                case "+":
                case "-":
                case "*":
                case "/":
                case "%":
                    // While stack
                    // not empty AND stack top element
                    // and is an operator
                    while (tokenStack.peek() != null && isOperator((String) tokenStack.peek()))
                    {
                        if ( isPrecedent(token, (String) tokenStack.peek() )) {
                            reverse_polish.add((String)tokenStack.pop());
                            continue;
                        }
                        break;
                    }
                    // Push the new operator on the stack
                    tokenStack.push(token);
                    break;
                default:    // Default should be a number, there could be test here
                    this.reverse_polish.add(token);
            }
        }
        // Empty remaining tokens
        while (tokenStack.peek() != null) {
            reverse_polish.add((String)tokenStack.pop());
        }

    }
```

# Other key calculator parts
* Your calculator will need a driver for testing.  In your driver, you will need to consider multiple conditions, for instance changes with precedence...

```java
 Calculator simpleMath = new Calculator("100 + 200  * 3");
 System.out.println("Simple Math\n" + simpleMath);

 Calculator parenthesisMath = new Calculator("(100 + 200)  * 3");
 System.out.println("Parenthesis Math\n" + parenthesisMath);

 Calculator allMath = new Calculator("200 % 300 + 5 + 300 / 200 + 1 * 100");
 System.out.println("All Math\n" + allMath);

 Calculator allMath2 = new Calculator("200 % (300 + 5 + 300) / 200 + 1 * 100");
 System.out.println("All Math2\n" + allMath2);

```

* To support precedence and parenthesis you will need Data Structures to represent rules

```java
// Helper definition for supported operators
    private final Map<String, Integer> OPERATORS = new HashMap<>();
    {
        // Map<"token", precedence>
        OPERATORS.put("*", 3);
        OPERATORS.put("/", 3);
        OPERATORS.put("%", 3);
        OPERATORS.put("+", 4);
        OPERATORS.put("-", 4);
    }

    // Helper definition for supported operators
    private final Map<String, Integer> SEPARATORS = new HashMap<>();
    {
        // Map<"separator", not_used>
        SEPARATORS.put(" ", 0);
        SEPARATORS.put("(", 0);
        SEPARATORS.put(")", 0);
    }
```

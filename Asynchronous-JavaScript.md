https://www.geeksforgeeks.org/javascript-callbacks/

### Callbacks:
A callback is a function that is passed as an argument to another function and is executed after the completion of that main function.

### Why use Callbacks?
Callbacks are used for managing the outcomes of asynchronous tasks without blocking the program’s execution. 

### Important Points to Know About Callbacks
**1. Asynchronous programming:**

Callbacks are used to handle the results of asynchronous operations, which means that the operation does not block the execution of the rest of the program. Instead, the program continues to run and the callback function is executed when the operation is complete.

**2. Non-blocking:**

Callbacks allow for non-blocking programming, which means that the program does not stop and wait for an operation to complete before continuing to execute. This is important for improving the performance and responsiveness of applications.

**3. Higher-order functions:**

A higher-order function is a function that takes one or more functions as arguments, or returns a function as a result. The main Function in the examples above is a higher-order function because it takes a callback function as an argument.

**4. Anonymous functions:**

Anonymous functions are functions that are not named and are often used as callbacks. The function passed to setTimeout in the first code example is an anonymous function.

**5. Closure:**

A closure is a function that has access to variables in its outer scope, even after the outer function has returned. This allows the callback function to access variables and information from the main function, even after the main function has completed its execution.
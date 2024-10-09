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

### 1. Basic Callback Function
A callback is simply a function passed to another function and then called once that function has completed.

![image](https://github.com/user-attachments/assets/744b1161-2c55-4b7e-b96f-d8df857c5f74)

### 2. Anonymous Callback Functions
Instead of defining a separate named function, you can also pass an anonymous function as a callback:

![image](https://github.com/user-attachments/assets/ace7a36f-33b2-4f1b-8575-4ab7dca8d94b)

### 3. Using Callbacks in Asynchronous Code
Callbacks are often used in asynchronous operations, like loading data from an API or performing a setTimeout:

![image](https://github.com/user-attachments/assets/d3e9580d-d4a7-4c99-9cbc-9d1d32db45b5)

### 4. Handling Errors with Callbacks
Some callbacks are designed to handle errors, often by following a pattern where the first argument represents an error (if any), and subsequent arguments represent results.

![image](https://github.com/user-attachments/assets/8cd956e6-c9b2-4f75-a20e-a25dbb6c4252)

### Promises
In JavaScript, promises are a way to handle asynchronous operations. Promises help you write cleaner and more manageable asynchronous code compared to callbacks, which can lead to issues like callback hell.

**A promise can be in one of three states:**

Pending: The initial state, neither fulfilled nor rejected.

Fulfilled: The operation completed successfully.

Rejected: The operation failed.

### Creating a Promise
To create a promise, use the Promise constructor, which takes a function called the executor. The executor function has two arguments, resolve and reject:

**resolve:** Call this function when the asynchronous operation completes successfully.

**reject:** Call this function when the asynchronous operation fails.

![image](https://github.com/user-attachments/assets/6cf1f617-6ab9-4846-80f8-4dd4663749c2)

**Using .then() and .catch() with Promises**

You can handle the result of a promise using .then() for success and .catch() for failure.

![image](https://github.com/user-attachments/assets/39874d44-3552-4f78-9ea4-99500724a8d1)


### Chaining Promises with Finally()
Promises can be chained to handle sequences of asynchronous operations. Each .then() returns a new promise

**Using .finally()**
The .finally() method is called after a promise is settled, regardless of its result. It is often used for cleanup actions.

![image](https://github.com/user-attachments/assets/7ad7f8da-e0a8-4602-8c82-b20cbade395f)

### Promise.all(), Promise.race(), and Promise.allSettled()
* Promise.all(): Takes an array of promises and resolves when all promises resolve, or rejects if any promise rejects.
* Promise.race(): Resolves or rejects as soon as one of the promises resolves or rejects.
* Promise.allSettled(): Waits for all promises to settle, regardless of outcome, and returns an array of results for each promise.

![image](https://github.com/user-attachments/assets/5e26c302-a17c-4804-a941-3a87ad200a83)

### Simulating an API Request with Promises

![image](https://github.com/user-attachments/assets/0c53e793-fa5f-4ba6-907f-67edecc01dc5)

Promises simplify handling asynchronous operations and improve code readability and maintainability, especially when dealing with sequences of async tasks.

### Async/await
In JavaScript, async/await is a syntax for handling asynchronous operations, making the code more readable and easier to understand than using .then() and .catch() with promises. async and await allow you to work with asynchronous code.

![image](https://github.com/user-attachments/assets/9358732b-33ee-4359-b0a0-26827b4b4497)

### Benefits of Using async/await
* **Readability:** It makes asynchronous code look more like synchronous code, making it easier to follow.
* **Error Handling:** You can use try...catch blocks to handle errors, which is often simpler than chaining .catch() with promises.
* **Avoids Callback Hell:** No need for nested .then() chains, reducing the complexity of handling multiple asynchronous operations in sequence.






**Declaring variables with var, let, and const:**

* **var**: Has function scope and can be re-declared/updated. 
* **let**: Has block scope and can be updated but not re-declared within the same scope. 
* **const**: Has block scope and cannot be re-assigned or re-declared.

**Variables**

In JavaScript, Variables are used to store and manage data. They are created using the **var, let,** or **const** keyword.

**1. var Keyword**

The var keyword is used to declare a variable. It has a function-scoped or globally-scoped behavior.

var x = 10;

**2. let Keyword**

The Let keyword is a block-scoped variables. It’s commonly used for variables that may change their value.

let y = "Hello";

**const Keyword**

The const keyword declares variables that cannot be reassigned. It’s block-scoped as well.

const z = 3.14;


**DataTypes**

JavaScript is a dynamically typed (also called loosely typed) scripting language. In JavaScript, variables can receive different data types over time. The latest ECMAScript standard defines eight dataTypes Out of which seven data types are Primitive (predefined) and one complex or Non-Primitive.

**1. Primitive Data Types**

* Number
* String
* Boolean
* Null
* Undefined
* Symbol
* BigInt

**2. Non-Primitive**

* Object

4. **Null** : It represents a Null value when Null is assigned to a variable.
5. **Undefined**: A variable is declared but it is not assigned a value.
6. **Symbol** :  Symbols are often used as object keys to avoid name clashes.
7. **Biginit**: It is a new data type , it is used when a integer value is larger than the range supporting by the Number data type.
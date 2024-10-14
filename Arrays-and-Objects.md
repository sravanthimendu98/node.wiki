In JavaScript, arrays and objects are used for organizing and storing data.

**1. Arrays**

Arrays are ordered collections of elements, which can be of any data type (numbers, strings, objects, other arrays, etc.).
They are zero-indexed, meaning the first element is at index 0.

Creating Arrays
You can create arrays using:

1. Array literal syntax

2. Array constructor

![image](https://github.com/user-attachments/assets/286d3cb8-5971-4c1b-b6a6-2f8668ed5690)


### Array Methods:

**1. length :** returns the length of the given array.

**2. toString() :** Method converts the value into string.

**3.  join() :** This join method creates and returns a new string by concatenating all elements of an array.

**4. delete operator :** used to delete the given value which can be an object, array, or anything.

**5. Concat() method :** is used to concatenate two or more arrays and it gives the merged array. 

**6. Flat() method :**  is used to flatten the array i.e. it merges all the given array and reduces all the nesting present in it.

**7. push() method:** It used to add an element at the end of an Array. As arrays in JavaScript are mutable objects, we can easily add or remove elements from the Array.

**8. unshift() Method :** is used to add elements to the front of an Array.

**9. pop() Method :** is used to remove elements from the end of an array. 

**10. shift() Method :**  is used to remove elements from the beginning of an array 

**11. splice() Method :** is used to Insert and Remove elements in between the Array. 

* start: The index at which to begin changing the array.
* deleteCount: The number of elements to remove from the array. If set to 0, no elements are removed.
* item1, item2, ...: Optional. Elements to add to the array, starting at the start index.

![image](https://github.com/user-attachments/assets/349f872c-358b-47be-bfa6-965b8af2eae9)

**12. slice() Method :** returns a new array containing a portion of the original array, based on the start and end index provided as arguments. 

![image](https://github.com/user-attachments/assets/eb583fa9-91f9-4296-a049-db82fc0ceaf6)

* start: Optional. The index at which to begin extraction. If omitted, it defaults to 0.
* end: Optional. The index before which to end extraction. The element at this index is not included. If omitted, slice() extracts through the end of the array.

**13. some() Method :** checks whether at least one of the elements of the array satisfies the condition checked by the argument function.

![image](https://github.com/user-attachments/assets/f0f82b1e-2f00-4e42-8062-3508314e4733)

**14. reduce() Method :**  is used to reduce the array to a single value and executes a provided function for each value of the array (from left to right) and the return value of the function is stored in an accumulator.

**15. map() Method :** creates an array by calling a specific function on each element present in the parent array. It is a non-mutating method. This method iterates over an array and calls the function on every element of an array.

**16. reverse() method :** is used to reverse the order of elements in an array.

###  Purpose and Usage of splice/slice:
**splice():** Used to add, remove, or replace elements in an array. It modifies the original array.

**slice():** Used to create a new array by extracting a portion of an existing array. It does not modify the original array.





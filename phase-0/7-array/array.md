
## what is array?
-  array is a collection of elements that are of the same data type.

## how it is stored in memory?
- they are stored in contiguous memory locations

## how to declare an array?
- `data_type name_of_array[size];` 
### what happens when array is declared?
- With this syntax, you're telling the compiler to allocate a block of memory that can store `size` elements of `data_type` in contiguous memory locations.


## diagram of array, it's index, values?
![[src/images/array-in-memory.png]]
## advantages of using array
1. **Random Access in O(1) Time:** Arrays are stored in contiguous memory locations, which means each element can be accessed using its index. This allows for quick access to any element in the array using its index in O(1) time.
2. **Cache Friendly:** Modern computer architectures often employ a cache memory system that stores frequently accessed data closer to the processor, allowing for faster access times. Arrays are cache-friendly because they use contiguous memory locations, which helps improve cache efficiency.
3. **Efficiency:** Arrays are very efficient in terms of memory usage and can be used to store large amounts of data. They are also efficient for iterating over all the elements in the array in sequence.
4. **Easy to Implement:** Arrays are simple and easy to implement in most programming languages, making them a popular choice for storing and manipulating data.


## questions

- sub array: [[sub-array]]
- 
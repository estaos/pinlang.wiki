## Basic Types

### Integer/binary types
1. int8 - This is a byte
2. int16
3. int16
4. int32
5. int64
6. pointer - poits to a type or is a void*

### Text
1. char - 8 bit ASCII character

### Logical
1. boolean - 8 bits in memory

String class built into the standard library will make use of an array of char and int8.

### Float
1. float - 32 bit
2. double

### Casting rules

1. char can be casted to and from an int8.
2. An integer type can be casted to another integer type. Since char can be casted to int8 and int8 can be casted to any integer type, char can be casted to any integer type.
3. A float type can be casted to and from an integer type
4. A double can be casted to and from a float.

### Assignment rules

This is not the same as casting. While casting says "interpret it as", assigning says "write it to".

1. A basic type can be assigned to its type. All these assignments are by value.
2. A basic type can be assigned to the type it can be casted to.


## User defined types

There are 3 types of user defined types
1. Function types - Defined through function `typedef`. Can also be implicitly defined when a function is defined.
3. struct - For grouping other data types into a single type.

### Functions

Functions have optional type parameters (with optional bounds), optional formal parameters and an optional return type. If no return type is specified, the function is void and cannot return a value. If a function has a return type, then the value it returns must be convertible (able to be casted) to the return type.

A function can be overloaded. A valid overload must:
1. Have the same name as the existing function
2. Take in a different number of parameters than the existing function OR
3. Take in a different (non generic) type of parameters than the existing function.


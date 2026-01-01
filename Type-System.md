## Basic Types

### Integer/binary types
1. int8 - This is a byte
2. int16
3. int16
4. int32
5. int64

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
1. Function types - Defined through function `typedef`
2. Enumerated types - Integer based enumeration
3. Interfaces - Similar to TS interfaces and define the shape of a struct instance. Interfaces can also have methods defined on them. It is the declaration of instances that meet an interface that will create a struct. Interfaces can be extended by other interfaces. Interface types can be passed by value, by pointer, or by reference. By default they are passed by value. A * can be used to mean by pointer. The & can be used to mean by reference. By reference simply wraps the object in a smart pointer with reference counting. Interfaces can also define Destructors that will be called when the object goes out of scope.




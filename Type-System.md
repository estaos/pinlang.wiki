## Basic Types

1. Integers - `char`, `short`, `long`, `long long`. By default they are unsigned but can be signed with the `signed` qualifier. Size specific aliases, like `uint_16` are defined in the standard library.
2. Floating point - `float`, `double`, `long double`.
3. Void - Means no value for function return types. `void` means it points to any data type.

Note that there is no primitive type for `boolean`. This is because C does not have a built in type for bool (zero integer type means false) so chances are, there are libraries or packages that have been written to return ints for boolean values and we need to be be able to seamlessly interop with them.

## User defined types

There are 3 types of user defined types
1. Function types - Defined through function `typedef`
2. Enumerated types - Integer based enumeration
3. Interfaces - Similar to TS interfaces and define the shape of a struct instance. Interfaces can also have methods defined on them. It is the declaration of instances that meet an interface that will create a struct. Interfaces can be extended by other interfaces. Interface types can be passed by value, by pointer, or by reference. By default they are passed by value. A * can be used to mean by pointer. The & can be used to mean by reference. By reference simply wraps the object in a smart pointer with reference counting. Interfaces can also define Destructors that will be called when the object goes out of scope.




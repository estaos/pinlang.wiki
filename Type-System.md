## Basic Types

### Integer/binary types
1. int8 - This is a byte
2. int16
3. int16
4. int32
5. int64
6. pointer - points to a type or is a void*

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
5. A basic type can be casted to itself

### Assignment rules

This is not the same as casting. While casting says "interpret it as", assigning says "write it to".

1. A basic type can be assigned to the type it can be casted to. All assignments are by value.


## User defined types

There are 3 types of user defined types
1. Function types - Defined through function `typedef`. Can also be implicitly defined when a function is defined.
3. struct - A blueprint for grouping other data types into a single type.

### Functions

Functions have optional type parameters (with optional bounds), optional formal parameters and an optional return type. If no return type is specified, the function is void and cannot return a value. If a function has a return type, then the value it returns must be convertible (able to be casted) to the return type.

A function cannot be overloaded. A function can accept and return any data type including pointers. The var-args of a function can take any type, including void.

#### Casting rules

A function can be casted to another function type, provided:
1. The two function types take the same number of parameters OR the function takes less number of parameters than the target function type but its last parameter is a var-args parameter.
2. If the function returns a value, the return value of the function must be able to be casted to the return type of the target function type.
3. If the function returns void, the target function type must also return void.
4. Each parameter type of the target function type can be casted to its corresponding parameter in the function type.
5. If the target function type is generic then the target function type is determined by first expanding the generic type with arguments from the function being casted from and then the casting rules are applied.

#### Assignment rules

1. Similar to basic types, a function can be assigned to a function type it can be casted to.

### Structs

Structs can be defined using the `type` keyword. Structs can also have generic parameters. Unlike tradition pin structs, pin structs can have methods.

#### Generic Parameter

```js
type Node<T> {
  var item: T*;
}
```

item is a pointer to some generic type. Note that just like with functions the type parameters can also be bound.

#### Struct fields can have default values

When a struct field is defined with a default value, then on instantiation, if the value is not specified, the default is assigned.

```js
type Node<T> {
  var item: T* = null;
}
```

Just like with a variable declaration, if the field has a default value then the type is optional.

```js

function getMyInt(): int32 {
  return 65;
}

type NumberHolder {
  var item = getMyInt();
}
```

In this example, the type of item will be int32 and all future assignments should assign int32.

#### Adding methods to a struct

```js
type Node<T> {
  var left: T*;
  var right: T*;
}

function Node<T>.nonNon(self: Node<T>) {
  if(self.left != null) {
    return self.left;
  } else {
    return self.right;
  }
}
```

Notice that the type parameters need to be redefined and must match up with the ones in the type. Below is an example of instantiating a struct.

```js
var node = Node<double> {
  left: 0.0,
  right: 9
}
```

#### nested structs

Structs can also be nested. The inner struct is anonymous (i.e it does not have a name):

```js
type Person {
  var fullname: string;
  var address: {
    var line1: string;
    var line2: string;
  }
}

// Can be instantiated as follows:
var p = Person {
  fullname: "John Doe",
  address: {
    line1: "30 Katherine Street",
    line2: "Sandton"
  }
}

```

#### Anonymous structs

An object can also be created without specifying the type (i.e struct). This creates an anonymous struct type will be defined and the object will be of that type.

```js
var vector2D = {
  x: 3.2,
  y: 7.4
}
```

#### Casting rules

1. An object can be casted to another struct provided the target type is a sub type of the object type. This will create a new rvalue instance of the target type and copy over, from the source object, the values the target type needs. Therefore, anywhere a struct is expected, all super types of that struct can also be passed.

#### Assignment rules

1. Unless you explicitly decide to work with pointers, all objects are assigned by value (shallow copying).
2. An object can be assigned to another object provided the object can be casted to the type of that object. This is because, during assignment, the value will first be casted to the target variable type and then assigned to the target variable.

## Assignment Rules for arrays

1. An array of one type cannot be casted to an array of another type.
2. The only exception to this is char and int8 arrays. these can be casted in either direction since no type promotion or demotion is required.
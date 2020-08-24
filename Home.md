Welcome to the riddle wiki!

The following is the specification of our language.

## Basic examples

### Variable initialization and assignmaent

```ts
var length : integer is 3       // [example 1]
var a                is true;   // [example 2]
var b                is 4.3     // [example 3]
```

-   semicolons at the end of line are not mandatory
-   the type is not mandatory if an initial value is specified

### Type declaration

Type is one of the following list or identifier(**[TBD]**)

#### Primitive type:

1. **`integer`** - both positive and negative
2. **`real`** - both positive and negative
3. **`boolean`** - **`true`** and **`false`**

Integers and real numbers are stored using 64 bits, akin to the `long long` and `double` in C++.

#### User Type

1. Record
2. Array

The assignment in case of user-defined variable works like [assignment by reference](#terminology)

##### Record

Is a kind of `structure`, where record can be of any [type](#user-type).

```ts
type MyRecordType is record
    var x0      :   real
    var y0      :   real
    var selected:   boolean
end
```

Members are accessed with the dot notation

```ts
var dot: MyRecordType;
dot.x0 := 0.3;
dot.y0 := 6.4;
dot.selected := false;
```

##### Array

**Arrays in our language are indexed from 1**

The length parameter (specified between brackets) is required except in routine parameters. It must be a compile-time constant. It can be read using the [dot notation](**[TODO]**) with the property `length`.

Simple array:

```ts
type MyArray is array [ 4 ] integer;
var myArray : MyArray;
myArray[2] := 3;
myArray[1] := myArray.length
```

2D array:

```ts
type Array1D is array [ 4 ] integer;
type Array2D is array [ 4 ] Array1D;

var myArray : Array2D;
myArray[3][2] := 3;
```

**[TBD]** The element index is specified dynamically (using the syntax of expression). This allows organizing array processing in loops.

### Statements

1. [Assignment](#assignmenth)
2. [Routine](#routine) Call
3. [While](#while) loop
4. [For](#for) loop
5. [If](#if) statement

#### Assignment

Assignment evaluates the value of the expression specified in the right part of the statement and copies it to the variable whose name is specified in the left part.

```ts
var a is 3;
a := a + 4;
```

Type of the variable from the left side should conform the type of the expression.

[Conformance table](#conformance_table)

Only in case of user-defined types works like [assignment by reference](#terminology)

#### Routine

Remember that a routine call makes an [assignment](#assignment) of arguments

```ts
routine myFunction(a: integer, b:integer) : integer
is
    return a + b;
end
```

#### While

```ts
var a is 1;
while a < 100 loop
    a := a + 1;
end
```

#### For

The looping varibale should always be an integer and should be declared in the loop

Assignments to the loop variable are forbidden

```ts
var length : integer is 100;
type myArray is array [ length ] integer;
var array : myArray;

for a in reverse 1..100 loop
    array[a] := a
end

for b in 1..100 loop
    array[b] := 50 - b
end
```

`1..100` notation is named **Range**

#### If

```ts
var a is true
var b is false
var c : integer
if b then
    c := 3
else
    c := 5
    if a then
        c := 4
    end
end
// c is 4

```

## Some meaningful code

0. 2D array and matrix multiplication task

```ts
routine main(time : integer) is
    type Array1D is array [ 4 ] integer;
    type Array2D is array [ 4 ] Array1D;
    // initialization
    var array1 : Array2D;
    var array2 : Array2D;
    var array3 : Array2D;
    // arrays filling
    for i in 1..4 loop
        for j in 1..4 loop
            array1[i][j] := i + j;
            array2[j][i] := i - j;
        end
    end
    // multiplication of array1 and array2
    for i in 1..4 loop
        for j in 1..4 loop
            // (i, j) - coordinates in the new array
            for k in 1..4 loop
                // k - itterator for "parent" cols and rows
                array3[i][j] := array3[i][j] + array1[i][k] * array2[k][j];
            end
        end
    end
end
```

1. Recursional factorial

```ts

routine factorial(number: integer) : integer
is
    if num /= 1 then
        return num * factorial(num - 1);
    else
        return 1;
    end
end

routine main(num : integer) : integer is
    var a is factorial(num);
    return a;
end
```

2. Stack (bracing example)

```ts
routine main(input: integer) : integer is
    // initialization
    var counter : integer is 0;


    // input is binary encoding 0-left 1-right brace,
    // the goal is to validate if the expression is valid (input is readen from right to left)

    // var input : integer;
    // /*input := 2345;

    while input > 0 loop
        if input % 2 = 0 then
            counter := counter + 1;
            input := input / 2;
        else
            counter := counter - 1;
            input := (input - 1) / 2;
        end
    end
    if counter then
        return counter
    end
end
```

3. A bit of structures and their assignment

```ts
routine main(a : integer) : integer is
    type Node is record
        var value       :   real
        var previous    :   Node
        var next        :   Node
        var is_last     :   boolean
        var is_first    :   boolean
    end

    // create first node

    var node : Node;
    node.value := 0.3;
    node.is_last := 1;
    node.is_first := 1;
    // append new node
    var node1 : Node;
    node1.value := 0.7;
    node1.is_last := true;
    node1.is_first := 0;

    node.is_last := false;
    node.next := node1;

    node1.previous := node;

    // insert a node at the middle

    var node2 : Node;
    node2.value := 5.8;
    node2.is_last := false;
    node2.is_first := 0;

    node2.next := node.next;
    node2.previlos := node2.previous;

    node.next := node2;
    node1.previous := node.next;

    // create some fantom nodes
    var some : Node;
    some.value := 7;
    some.previous.value := 6;
    some.previous := node2;

    return node.next.next.previous.previous.value + true;
end
```

## Tables and important notes:

### List of all keywords:

|               |               |               |            |             |              |
| ------------- | ------------- | ------------- | ---------- | ----------- | ------------ |
| **`integer`** | **`real`**    | **`boolean`** | **`true`** | **`false`** | **`is`**     |
| **`var`**     | **`record`**  | **`end`**     | **`type`** | **`array`** | **`while`**  |
| **`loop`**    | **`reverse`** | **`for`**     | **`in`**   | **`if`**    | **`then`**   |
| **`else`**    | **`routine`** | **`and`**     | **`or`**   | **`xor`**   | **`return`** |

### Conformance table

| Left part | Right part | Semantics                                                                                                                                        |
| --------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| integer   | integer    | direct value copying                                                                                                                             |
| integer   | real       | copying with rounding to nearest integer                                                                                                         |
| integer   | boolean    | `true` is converted to intege Node is record <br/> `false` is converted to integer 0                                                             |
| real      | real       | direct value copying                                                                                                                             |
| real      | integer    | integer is generalized to real                                                                                                                   |
| real      | boolean    | `true` is converted to real `1.0`,<br/> `false` – to real `0.0`                                                                                  |
| boolean   | boolean    | direct value copying                                                                                                                             |
| boolean   | integer    | if integer is `1`, it is converted to `true`, <br/>if it is `0`, it’s converted to `false`; <br/> otherwise, assignment is treated as erroneous. |
| boolean   | real       | **assignment is illegal**                                                                                                                        |

Example:

```js
// initialization
var a : integer is 2;
var b : real is 0.6;
var c : boolean is false;
// integer
a := b // a is now 1
a := c // a is now 0
a := 2 // a is now 2
// real
b := a // b is now 2.0
b := c // b is now false
b := 1.2 // b is nw 1.2
// boolean
c := a // error
c := 1 // c is now true
c := b // error
c := true // c is now true
```

### Terminology

**User-defined types** are considered as “reference types”. This means that a variable of a
user-defined type is actually the reference to an object of the type. So, the variable
serves as a “representative” of the object. Therefore, any assignment to a variable of an
array or record type means copying the reference to the aggregate but not copying of
the aggregate itself.



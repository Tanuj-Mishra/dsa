## what is struct?
- a `struct` is a user-defined data type that allows you to group variables of different data types under a single name.

## what struct does?
- It can be used to define a new data type with a specific structure and behavior.

## default access modifier?
- The default access specifier for a structure in C++ is `public`, in case it is not declared explicitly.

## use of struct?
- Structs in C++ are useful because they allow you to group related data into a single entity and pass it around as a single argument. This can be useful when you want to model real-world objects or situations, such as a person's name, age, and gender. In addition to this, structs can be used to create objects with specific properties, making your code easier to read and maintain.

## how to access members of struct
- using the dot (`.`) operator.


## Write code for below
### Instructions
Write a C++ program with a `struct` named `Person` containing:
* `string name`
* `int age`
* `char gender`
Inside the struct, define a method `printPerson()` that prints:
```
name: <name>, age: <age>, gender: <gender>
```
In `main()`:
1. Create two `Person` objects:
   * One using dot notation
   * One with uniform initialization (`{}`)
2. Print the first person’s details using `cout`.
3. Use `printPerson()` to display the second person.
### solution
```cpp
#include<bits/stdc++.h>
using namespace std;

#define endl '\n'
#define int long long


signed main()
{

    struct Person {

        // members
        string name;
        int age;
        char gender;

        // method
        void printPerson() {
            cout << "name: " << name << ", age: " << age << ", gender: " << gender << endl;
        }
    };

    Person p1;
    p1.name = "ram";
    p1.age = 101;
    p1.gender = 'M';

    Person p2 = {"shyam", 51, 'M'};

    cout<<p1.name << " " << p1.age << " " << p1.gender << endl;

    p2.printPerson();

    return 0;
}
```

## pending
- how to change access modifier of struct?
- class vs struct?
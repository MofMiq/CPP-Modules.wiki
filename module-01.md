# Table of content
* [New and delete](#new-and-delete)
* [Stack vs heap memory](#stack-vs-heap-memory)
* [Pointers](#pointers)
* [References](#references)
* [Lifetime](#lifetime)
* [Scope](#scope)
* [Constant class instance in another class](#constant-class-instance-in-another-class)
* [Destructor called without a constructor](#Destructor-called-without-a-constructor)
* [File streams](#file-streams)

***

## New and delete
* `malloc()` an object does not work in C++, because it does not call the constructor of the object. Similarly, if you `free()` an object, it also won't call the destructor
* `new()` and `delete()` use `malloc()` and `free()` in reality, but they also call the constructor and destructor in an appropriate way
* `new()` does not take parameters. So need to think of ways to initialise values

## Stack vs heap memory
Both of these memories locate in the RAM. The way the memory will be assigned is different

* Stack
  * Has predefined size
  * When we want to use stack memory, the stack pointer moves and allocate the size of the memory that we want, and return the stack pointer. So the   values we assign on stack will be close to each other and be assigned backwards. A stack memory allocation is one CPU instruction and very fast
  * Once the scope in which you allocated that stack memory ends, all the memory allocated in the stack will be reclaimed
  * Stack overflow happens when all the memory in the stack has been allocated, in which case further allocations begin overflowing into other sections of memory
  * If you can allocate on the stack, choose stack

* Heap
  * Has a predefined size but it can grow
  * Use `new()` keyword to allocate on the heap
  * Sequential memory requests may not result in sequential memory addresses being allocated
  * The heap allocated memory needs to be manually freed
  * Dynamically allocated memory must be accessed through a pointer. Dereferencing a pointer is slower than accessing a variable directly

## Pointers
* Pointers are extremely important for managing and manipulating memory
* **A pointer is an integer that stores a memory address**. It is the address of where that specific memory is.
* The types of that pointer do not matter. It only indicates the type of data that's presumably holding. It's something we write to make our lives easier syntatically. Type does not change what a pointer is
* Pointing to an invalid memory address (like 0) is perfectly fine for pointer
* When putting `&` before a variable, we are asking the address of that variable
* Dereferencing (*ptr) means accessing the data. In this way, you can write to or read from the data
* Pointers themselves are also variables and stored in memory

## References
* References are aliases for existing variables. It is a pointer that is `constant `and always `dereferenced `and `never void`
  * A way for us to reference an existing variable. But pointer can be pointing to a non-existing address
  * References are not new variables. they don't really occupy memory or have storage
  * `int&` ref = a; & is part of the type. We actually created an alias
  * When you pass a value to a function, you are passing a copy of the value. For the destination function to change the value, you need to pass the memory address of that variable (using a reference or a pointer)
  * `*value++`; Because of the order of operation, it will increment first and then dereference it. What's correct is to dereference first and increment it later - `(*value)++`
  * If you can, use reference and it will make the source code looks cleaner
  * Once you define a reference, you can't change what a reference is

* References vs. pointer
  * You can't change where the reference is pointing to. It will always point to the same variable
  * You can't create a reference and let it point to nothing (uninitialised reference). Because it is constant, you can't point to something else later. But a reference can't point to nothing
  * Advantage: when you have a reference, you are sure that it's pointing to something
  * Reference is like a dereferenced pointer. So you don't need to add any symbol to access it

* References are complimentary to pointers but they don't replace pointers. However, you can't have a reference and not initialise it to something. In comparison, using a pointer, you can point it to something that does not exist in the beginning, and change what it points to later
* Pointers and references are essentially the same thing, regarding how the computer will do with them. Pointers are more flexible than references. **If something should always exist and never change, use a references. But if it should not always exist and can change, use a pointer.**

## Lifetime
Lifetime of a variable or object is the time period in which the variable/object has valid memory. It is also called `allocation method` and `storage duration`.
* **Static**: A static variable is stored in the data segment of the `object file` of a program. Its lifetime is the entire duration of the program's execution.
* **Automatic**: An automatic variable has a lifetime that begins when program execution enters the function or statement block or compound, and ends when execution leaves the block. Automatic variables are stored in a "function call stack".
* **Dynamic**. The lifetime of a dynamic object begins when memory is allocated for the object (e.g., after calling `malloc()` or `new()`), and ends when memory is deallocated (e.g., after calling `free()` or `delete()`). Dynamic objects are stored in "the heap".

## Scope
C/C++ use lexical scoping. The scope of a declaration is the part of the program for which the declaration is in effect.

* **Local scope**: visible within functions or statement block from point of declaration until the end of the block
* **Class scope**: seen by class members
* **Namespace scope**: visible within namespace block
* **File scope**: visible within current text file
* **Global scope**: visible everywhere unless "hidden"

## Constant class instance in another class
In a class, you can have a class attribute of another class. Defining it as `constant `means you can't modify it after initialization.

To make sure the instance has the same lifetime as the class:
* If you declare the instance in the heap, you have to delete it at an appropriate time
* If you declare the instance in the stack, it's gonna die after leaving the scope

## Destructor called without a constructor
* Passing an instance of a class by value (not by pointer or reference) invokes the copy constructor. The compiler implements the copy constructor by default if the class definition does not explicitly supply one
* The compiler-generated copy constructor will not call one of the other constructors you've implemented. But the destructor will be invoked to clean up the copy when done.
* When you pass an instance to another function, when the function runs, it's added to the stack to process. A copy of the instance is sent to the stack, not the actual instance. Therefore, the system will use a copy constructor to create a copy and when the local copy is out of scope, the destructor will be called. However, in this case, the default constructor is not called.
* In order to actually change the original instance, you need to pass the instance with a pointer or a reference**. So the function can actually access the location of the original instance and make change to that instance/data member. If such case exists, a decision needs to be made between a reference and a pointer

## File streams
* Streams that interact with files. There are three types of stream objects for working with files: `ifstream`, `ofstream`, and `fstream`
  * These classes have istream, ostream, and iostream as base classes, respectively
  * An `istream `object represents a file input stream so you can only read it
  * An `ofstream `object represents a file output stream that you can only write to it
  * An `fstream `is a file stream that you can read or write

* You can associate a file stream object with a physical file when you create it. You can also create a file stream object that isn't assciated with a file, and then call a function member to establish the connection with a specific file

* In order to read or write a file, you must "open" the file; this attaches the file to your program via the operating system with a set of permissions that determine what you can do with it. If you create a file stream object with an initial association to a file, the file is opened and available for use immediately

* A file stream has some important properties. It has a `length`, which corresponds to the number of characters in the stream; it has a `beginning`, which is index position of the first character in the stream; and it has an `end`, which is the index position one beyond the last character in the stream. It also has a `current position`, which is the index position of the character in the stream where the next read or write operation will start. The `first character` in a file stream is at index position 0. These properties provide a way for you to move around a file to read the particular parts that you’re interested in or to overwrite selected areas of the file.

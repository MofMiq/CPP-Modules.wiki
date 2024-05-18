# Table of content
* [Namespaces](#namespaces)
* [Classes](#classes)
* [Member attributes and functions](#member-attributes-and-functions)
* [Stdio streams](#stdio-streams)
* [This pointer](#this-pointer)
* [Initialization lists](#initialization-lists)
* [Visibility](#visibility)
* [Accessor and getters](#accessor-and-getters)
* [Static](#static)
* [Const](#const)
* [Encapsulation](#encapsulation)
* [Pointers to members](#pointers-to-members)

***
## Namespaces
* **Namespaces** in C++ are a feature that allows you to group named entities, such as classes, objects, and functions, under a single name. This is particularly useful for organizing code and avoiding name conflicts in large projects, especially when using multiple libraries that might have functions or classes with the same names.

* However, using namespace std is considered bad practice, as it imports the entirety of the std namespace into the current namespace of the program. It's better to use scope resolution operator to access the specific entity (like std::cout).

## Classes

* C++ is an object-oriented programming language. An object is created from a class. Everything in C++ is associated with classes and objects, along with its attributes(``variables``) and methods(``functions``)

* A class is a user-defined data type. It works as an object constructor, or a blueprint for creating objects. A class is static and it's a model which objects are built on. Instance is the dynamic part and it's an ``instantiation`` of a class

* ``Constructors`` and ``destructors`` are special member functions of classes that are used to construct and destroy class objects.
  * ``Constructor`` may involve memory allocation and initialization for objects.
  * ``Destructor`` may involve cleanup and deallocation of memory for objects
  * Like other member functions, constructors and destructors are declared within a class declaration. They can be defined inline or external to the class declaration
  * Constructor and destructor don't have a return type
  * The compiler automatically calls constructors when defining class objects and calls destructors when class objects go out of scope.

## Member attributes and functions
* A member function of a class is a function that has its definition or its prototype within the class definition like any other variable. It operates on any object of the class of which it is a member, and has access to all the members of a class for that object.

* Member attribute is a variable you have in your class, and you may use from an instance.

## Stdio streams
* In C++, stdio streams refer to the standard input-output streams provided by the Standard Input-Output Library. These streams are typically used for reading input from the user (keyboard) and writing output to the console (screen). The most commonly used stdio streams are: stdin, stdout and stderr.

* These streams are part of the C standard library (<cstdio>) and are also available in C++ through the <iostream> header, although C++ provides its own stream classes (std::cin, std::cout, std::cerr). However, stdio streams are still widely used, especially in legacy code or when compatibility with C code is required.

* ``<< >>`` redirects the flow to or from a stream (like ``std::cout`` or ``std::cin``)

## This pointer
* In C++, each object gets its own copy of data members and all objects share a single copy of member functions. To refer to your current instance, use the special instance pointer ``this`` (the self keyword).

* One member function only has one copy and is used by multiple objects, how are the proper data members accessed and updated? The compiler supplies an implicit pointer along with the names of the functions as 'this'

## Initialization lists
Initialization list is used in initializing the data members of a class. The list of members to be initialized is indicated with constructor as a **comma-separated** list followed by a colon

> Example:
``Sample::Sample(char p1, int p2, float p3) : a1(p1), a2(p2), a3(p3)``

## Visibility
* ``Public`` and ``private`` will allow you to control the encapsulation of the members of the class. It means that the attributes and member functions will only be visible from inside the class or from the outside

* ``Public`` attributes and functions can be accessed both inside and outside of the class

* ``Private`` attributes and functions are only accessible from inside of the class. These attributes and functions are perfectly invisible and inaccessible from the outside of the class, otherwise, the code will not compile

* ``Keep in mind``: for attributes or functions that have nothing to do with the user, keep them private in the class. When designing the class, always think about what to keep internally or expose to the outside

## Accessor and getters
* An accessor is a member function that allows someone to retrieve the contents of a protected data member 
  * The accessor must have the ``same type`` as the returned variable
  * The accessor does not need to have arguments
  * A ``naming convention`` must exist, and the name of the accessor must begin with the ``get`` prefix
* In practice, all attributes of a class are private. Getters are the interface between the user and private attributes, to be sure that the values are always correct.

* They usually have the prefix of ``get`` and ``set``. Getter can only access in the read-only mode and won't alter the content of the class. It allows you to have some control over what to give to the user. It also sets control to the user's input and make sure that they make sense

## Static
* Static attribute:
  * There will only be one ``instance of that variable``, no mater how many objects you've instantiated. If one instance changes the variable, the change will be reflected on all instances
  * Therefore, it does not make sense to refer to the attributes inside an instance, but rather by ``className::attributeName``
  * It is still different from a global variable because this static attribute is still inside a class

* Static methods:
  * A static method is called without a class instance and it ``doesn't have access to a class instance``
  * Within static methods, you ``can't refer to a class instance``, since you don't have that class instance to refer to
  * A static methods ``can not access non static variables``, because a static method does not have a class instance
  * In comparison, every non-static method inside a class always gets an instance of the current class as a parameter (``this->``). Classes are functions with a hidden parameter. A static method does not get that parameter

## Const
* Variables declared with ``const`` added become constants and cannot be altered by the program

* ``const data members`` must be initialized using ``initialization list``. No memory is allocated separately for const data member. It is folded in the symbol table due to which we need to initialize it

* ``const data members`` is also a copy constructor. We don't need to call the assignment operator which means we are avoiding one extra operation

* The more your code is ``const`` and ``read only``, the more your code will be robust in the long term

## Encapsulation
* In Object Oriented Programming, encapsulation is defined as binding together the data and the functions that manipulates them. Encapsulation also leads to data abstraction or hiding

* Encapsulation is a means, not an end. Encapsulation is useful only because it yields other things in our software that we care about. In particular, it yields flexibility and robustness

* Unencapsulated software is flexible, and as a result, it's not very robust. When the world changes, the software is unable to gracefully change with it

## Pointers to members
* To have pointer to data member and member functions, you need to make them public
> Example of pointers
* Sample.class.hpp
```cpp
#ifndef SAMPLE_CLASS_H
# define SAMPLE_CLASS_H

class Sample
{
  public:

    int foo;

    Sample(void);
    ~Sample(void);

    void bar(void) const;

 };

 #endif
```

* Sample.class.cpp

```cpp
#include <iostream>
#include "Sample.class.hpp"

Sample::Sample(void) : foo(0)
{
    std::cout << "Constructor called" << std::endl;
    return;
}

Sample::~Sample(void)
{
     std::cout << "Destructor called" << std::endl;
     return;
}

void Sample::bar(void) const
{
     std::cout << "Member function bar called" << std::endl;
     return;
}
```

* main.cpp

```cpp
#include <iostream>
#include "Sample.class.hpp"

int main(void)
{
	// allocated on the stack
	Sample instance;
	// declared a pointer to the address of instance, which is stored in a variable (instancep)
	Sample * instancep = &instance;

	// declaring a pointer on an interger attribute of a Sample class
	int Sample::*p = NULL;
	// declaring a pointer on a const member function of a Sample class
	void (Sample::*f)(void) const;

	p = &Sample::foo; // this is not specific about which instance that p refers to

	std::cout << "Value of member foo = " << instance.foo << std::endl;
	// .* operator to specify the instance that p refers to
	instance.*p = 21; // directly using the instance
	std::cout << "Value of member foo = " << instance.foo << std::endl;
	instancep->*p = 42; // pointer to an instance
	std::cout << "Value of member foo = " << instance.foo << std::endl;

	f = &Sample::bar; // can't tell which instance that it's refering to

	(instance.*f)(); // use .* operator to specify the specify
	(instancep->*f)(); // or use ->* a pointer to refer to the instance

	return 0;
}
```
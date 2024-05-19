# Table of contents
* [Sub-typing polymorphism](#sub-typing-polymorphism)
* [Abstract classes](#abstract-classes)
* [Polymorphism](#polymorphism)
* [Virtual functions](#virtual-functions)
* [Interface & pure virtual functions](#interface--pure-virtual-functions)
* [Shallow vs deep Copies](#shallow-vs-deep-copies)
* [Coplien form](#coplien-form)
* [Virtual member function](#virtual-member-function)
* [Virtual destructor](#virtual-destructor)

***

## Sub-typing polymorphism
A virtual member function (or called method), where the definition is dynamic and will be done during the resolution.

> Example with virtual member functions
```cpp
#include <string>
#include <iostream>

// with virtual, the definition of the function call will be dynamic it will be decided during the compilation
class Character
{
public:
	virtual void sayHello(std::string const & target);
};

// function overriding
class Warrior : public Character
{
public:
	virtual void sayHello(std::string const & target);
};

class Cat
{
	//[...]
};

void Character::sayHello(const std::string &target) {
	std::cout << "Hello " << target << "!" << std::endl;
}

void Warrior::sayHello(const std::string &target) {
	std::cout << "Go away " << target << ", I don't like you!" << std::endl;
}

int main(void)
{
	// Warrior is a Warrior
	Warrior* a = new Warrior();

	// Warrior is a character
	Character* b = new Warrior();

	// This is not OKAY. Character IS NOT a Warrior
	// Warrior* c = new Character();

	// This is also not okay. Cat IS NOT a character
	// Character c = new Cat();

	a->sayHello("students");
	b->sayHello("students");

	return 0;
}
```
## Abstract classes
* An abstract class means some behaviours are abstract and some are not. The abstract class itself cannot be instantiated

* An abstract class is a class that cannot be instantiated and is usually implemented as a class that has one or more pure virtual (abstract) functions

* A pure virtual function is one which must be overridden by any concrete derived class. This is indicated in the declaration with the syntax "=0" in the member function's declaration. It is a way of forcing a contract between the class designer and the users of that class

* If a class only has pure virtual functions (and no data), it is called an `interface`

> Example of abstract class and interface
```cpp
#include <string>
#include <iostream>

// abstract class with a pure method that does not exist when a class inherits this class, it needs to implement the function
// it requires all the children classes to have the attack behaviour, even if the mother class does not have it
class ACharacter
{
	// abstract class can have attributes but only Warrior are able to instantiate it
private:
	std::string name;
public:
	virtual void attack(std::string const & target) = 0;
	void sayHello(std::string const & target);
};

class Warrior : public ACharacter
{
public:
	virtual void attack(std::string const & target);
};

void ACharacter::sayHello(const std::string &target)
{
	std::cout << "Hello " << target << " !" << std::endl;
}

void Warrior::attack(const std::string &target)
{
	std::cout << "*attacks " << target << "with a sword" << std::endl;
}

// abstract only. It is an interface. interface can't have attributes it will force all objects inheriting from this class to have certain behaviours
// it's very useful when you develop with other people other people can do whatever they want with these functions, but they know how you will use them
// class ICoffeeMaker
// {
// public:
// 	virtual void fillWatertank(IWaterSource * src) = 0;
// 	virtual Icoffee* makeCoffee(std::string const & type) = 0;
// };

int main()
{
	ACharacter* a = new Warrior();

	// This does not work because ACharacter is abstract
	// ACharacter* b = new ACharacter();

	a->sayHello("students");
	a->attack("roger");

	return 0;
}
```

## Polymorphism
* The word means having many forms. It is the ability of a message (function / operator) to be displayed in more than one form. In C++, an operator or function can be given different meanings or functions.

* In C++, polymorphism is mainly divided into two types:
  * **Compile time polymorphism** (early binding / static polymorphism) - static in nature
  * **Runtime polymorphism** (late binding / dynamic polymorphism)

<div align="center">
  <img src="https://github.com/MofMiq/CPP-Modules/blob/main/wikiImgs/polymorphism.png" width="800"/>
</div>

## Virtual functions
* By marking the function in the base class as `virtual`, you have the possibility of overriding this function in the derived class. This is key to allow polymorphism to work.
* **Runtime cost for virtual functions**
  * Additional memory is required to store the V table, which allows us to dispatch to the correct function
  * Every time when we call a virtual function, we need to go through the V table to determine which function to map to use

## Interface & pure virtual functions
* "= 0" makes a virtual function a pure virtual function

* It allows us to define a function in the base class that does not have an implementation, and force subclasses to implement that function

* An interface only contains unimplemented methods and acts as a template. It also makes it impossible to instantiate that class. We must instantiate a subclass that has the functions implemented. A derived class can only be instantiated when it implements all of the pure virtual functions

## Shallow vs Deep Copies
* **A shallow copy of an object copies all of the member field values**. This works well if the fields are values, but may not be what you want for fields that point to dynamically allocated memory. The pointer will be copied, but the memory it points to will not be copied -- the field in both the original object and the copy will then point to the same dynamically allocated memory, which is not usually what you want. The default copy constructor and assignment operator make shallow copies.

* **A deep copy copies all fields, and makes copies of dynamically allocated memory pointed to by the fields.** To make a deep copy, you must write a copy constructor and overload the assignment operator, otherwise the copy will point to the original, with disasterous consequences.

* **If an object has pointers to dynamically allocated memory, and the dynamically allocated memory needs to be copied when the original object is copied, then a deep copy is required.**

* A class that requires deep copies generally needs:
  * A constructor to either make an initial allocation or set the pointer to NULL.
  * A destructor to delete the dynamically allocated memory.
  * A copy constructor to make a copy of the dynamically allocated memory.
  * An overloaded assignment operator to make a copy of the dynamically allocated memory.

## Coplien form
* Coplien's form should always include a **constructor that takes in no parameter**. So if one class can only need to instantiated with parameters, That means either the default constructor must be private, or it must be declared but non-implemented, to comply with Coplien's form.

## Virtual member function
* A virtual function allows derived classes to replace the implementation provided by the base class. The compiler makes sure the replacement is always called whenever the object in question is actually of the derived class, even if the object is accessed by a base pointer rather than a derived pointer. This allows algorithms in the base class to be replaced in the derived class, even if users don't know about the derived class.

* The derived class can either fully replace ("override") the base class member function, or the derived class can partially replace ("augment") the base class member function. The latter is accomplished by having the derived class member function call the base class member function, if desired.

## Virtual destructor
When someone will delete a derived-class object via a base-class pointer. In particular, here's when you need to make your destructor virtual:
* if someone will derive from your class,
* and if someone will say new Derived, where Derived is derived from your class,
* and if someone will say delete p, where the actual object's type is Derived but the pointer p's type is your class.

Confused? Here's a simplified rule of thumb that usually protects you and usually doesn't cost you anything: make your destructor virtual if your class has any virtual functions. Rationale:
* that usually protects you because most base classes have at least one virtual function.
* that usually doesn't cost you anything because there is no added per-object space-cost for the second or subsequent virtual in your class. In other words, you've already paid all the per-object space-cost that you'll ever pay once you add the first virtual function, so the virtual destructor doesn't add any additional per-object space cost. (Everything in this bullet is theoretically compiler-specific, but in practice it will be valid on almost all compilers.)

Note: in a derived class, if your base class has a virtual destructor, your own destructor is automatically virtual. You might need an explicitly defined destructor for other reasons, but there's no need to redeclare a destructor simply to make sure it is virtual. No matter whether you declare it with the virtual keyword, declare it without the virtual keyword, or don't declare it at all, it's still virtual.

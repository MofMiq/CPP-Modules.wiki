# Table of content
* [Inheritance introduction](#inheritance-introduction)
* [Inheritance in classes](#inheritance-in-classes)
* [Access specifier (base class & class members)](#access-specifier-base-class--class-members)
* [Multiple inheritance](#multiple-inheritance)
* [Diamond problem](#diamond-problem)

***

## Inheritance introduction
* **Inheritance is the means by which you can create new classes by reusing and expanding on existing class definitions.**
* Inheritance is also fundamental to making `polymorphism `possible, and polymorphism is a basic feature of object-oriented programming.
* One class is derived from another by adding extra properties, by specialization and making the new class a specialized version of the more general class

> Example
```cpp
// base class
class Animal {
private:
	int _numberOfLegs;

public:
	Animal();
	Animal(Animal const &);
	Animal& operator=(Animal const &);
	~Animal();

	void run(int distance);
	void call();
	void eat(std::string const & what);
	void walk(int distance);
};

// It means that Cat is an animal
// public inheritance
class Cat : public Animal {

public:
	Cat();
	Cat(Cat const &);
	Cat& operator=(Cat const &);
	~Cat();

	void scornSomeone(std::string const & target);

};

class Pony : public Animal {

public:
	Pony();
	Pony(Pony const &);
	Pony& operator=(Pony const &);
	~Pony();

	void doMagic(std::string const & target);
	void run(int distance); // it will replace the animal function
};
```

## Inheritance in classes
* A` base class` is also referred to as a `superclass `of a class that is derived from it and the `derived class` is a `subclass `of its base
* A derived class automatically contains all the data members of its base class, and (with some restrictions) all the function members. A derived class inherits the data members and function members of its base class

## Access specifier (base class & class members)
* It determines how the members of the base class can be accessed within the derived class
  * `private`: members are totally private to the class. Not only can they not be accessed from outside of the base class, they also cannot be accessed from inside a class that inherits them
  * `protected`: members of a base class is accessible from within the derived class, but protected from outside interference
Access to inherited members of a derived class object is not only determined by their access specification in the base class, but by both the access specifier in the base class and the access specifier of the base class in the derived class

> Example
```cpp
class Quadruped { // Can access name, run() and legs

private:
	std::string name; // Only accessible from an Quadruped object

protected:
	Leg legs[4]; // Accessible from an Quadruped or derived object

public:
	void run(); // Accessible from wherever
};
```

* In general, there are three possibilities for the base class specifier:`public`, `protected`, `private`. If you omit the base base access specifier, the default is `private`

* Being able to change the access level of inherited members in a derived class gives you a degree of flexibility, but remember that **you can only make the access level more stringent**, you can't relax the access level that is specifier in the base class

* In summary, you need to consider two aspects when defining a hierarchy of classes: **the access specifiers for the members of each class, and the base class access specifier in each derived class**

## Multiple inheritance
* A derived class can have as many direct base classes as an application requires. This is referred to as multiple inheritance as opposed to single inheritance, in which a single base class is used. Multiple inheritance is used much less frequently than single inheritance and in best avoided as much as possible.

```cpp
class CerealPack : public Carton, public Contents
{
	// details of the class...
};
```
* The CerealPack class will **inherit all the members of both base classes**, so this will include the members of the indirect base, Box. The constructors of inherited classes are called in the same order in which they are inherited. In this case, `Carton's `constructor will be called before `Contents`' constructor

* The access level of each inherited member is determined by two factors: `the access specifier of the member in the base class` and `the base class access specifier`.

* To avoid duplication of a base class, you must identify to the compiler that the base class should only appear once within a derived class. You do this by specifying the class as a virtual base class using the virtual keyword.

## Diamond problem
* The diamond problem occurs when two superclasses of a class have a common base class. For example, in the following diagram, the TA class gets two copies of all attributes of Person class, this causes ambiguities.

* The solution to this problem is ‘virtual’ keyword. We make the classes ‘Faculty’ and ‘Student’ as virtual base classes to avoid two copies of ‘Person’ in ‘TA’ class.

<div align="center">
  <img src="https://github.com/MofMiq/CPP-Modules/blob/main/wikiImgs/diamond_problem.png" width="600"/>
</div>

* How does virtual solve the diamond problem? Virtual inheritance means that there will be only 1 instance of the base A class not 2

<div align="center">
  <img src="https://github.com/MofMiq/CPP-Modules/blob/main/wikiImgs/virtual.png" width="600"/>
</div>
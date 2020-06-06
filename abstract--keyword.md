# abstract  keyword
* The abstract keyword is used to achieve abstraction in Java.
* abstract keyword is a non-access modifier which is used to create abstract class and method. 
* An abstract keyword cannot be used with variables and constructors.
* We cannot use the abstract keyword with the final.
* In java, you will never see a class or method declared with both final and abstract keywords. For classes, final is used to prevent inheritance whereas abstract classes depends upon their child classes for complete implementation. In cases of methods, final is used to prevent overriding whereas abstract methods needs to be overridden in sub-classes.


## Abstract Class
* Abstract class in java can't be instantiated. i.e. an instance of an abstract class cannot be created, However, we can have references of abstract class type. &nbsp; [_abstract_class_cannot_be_instantiated_](https://github.com/ayushmathur94/JavaNotes/blob/master/src/abstract_keyword/abstract_class/exampleone/AbstractClassInstCannot.java)

* An abstract class is mostly used to provide a base for subclasses to extend and implement the abstract methods and override or use the implemented methods.

* It's not necessary for an abstract class to have abstract method. We can mark a class as abstract even if it doesn't declare any abstract methods. This allows us to create classes that cannot be instantiated, but can only be inherited. 
  &nbsp; [_abstract_class_without_abstract_method_](https://github.com/ayushmathur94/JavaNotes/blob/master/src/abstract_keyword/abstract_class/exampletwo/AbstractClassWithoutAbstMethod.java)


    If abstract class doesn’t have any method implementation, its better to use interface because java doesn’t support multiple class inheritance.

* An abstract class can contain constructors. And a constructor of abstract class is called when an instance of a inherited class is created.   &nbsp; [*constructor_of_abstract_class*](https://github.com/ayushmathur94/JavaNotes/blob/master/src/abstract_keyword/abstract_class/examplethree/ConstructorofAbstractClass.java) 

*  Abstract classes can also have final methods (just final without abstract) (methods that cannot be overridden). &nbsp; [see here](https://github.com/ayushmathur94/JavaNotes/blob/master/src/abstract_keyword/abstract_class/examplefour/FinalMethodinAbstClass.java)


## Abstract Method
We can use abstract keyword to create an abstract method, an abstract method doesn’t have body.


The method which is declared with abstract keyword and doesn't have any implementation is known as an abstract method.

We cannot declare abstract methods as private.

We cannot declare abstract methods as static.

An abstract method can't be synchronized.

If a class have abstract methods, then the class should also be abstract using abstract keyword, else it will not compile.

All the methods in an interface are implicitly abstract unless the interface methods are static or default.

The following are various illegal combinations of other modifiers for methods with respect to abstract modifier:
* final
* abstract native
* abstract synchronized
* abstract static
* abstract private
* abstract strictfp

These methods are sometimes referred to as subclasser responsibility because they have no implementation specified in the super-class. Thus, a subclass must override them to provide method definition. To declare an abstract method, use this general form:

abstract type method-name(parameter-list);


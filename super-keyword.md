## super keyword

The super keyword in java is a reference variable that is used to refer **parent** class objects. 

The super keyword can be used to access the superclass method when you have overridden the method in the child class. We can use the super keyword to invoke superclass constructors in child class constructor but in this case, it should be the first statement in the constructor method.


The keyword “super” came into the picture with the concept of Inheritance.

1. Use of super with variables : &nbsp; This scenario occurs when a derived class (child class) and base class (parent class) has same data members. In that case there is a possibility of ambiguity for the JVM. &nbsp; [see here]
 (https://github.com/ayushmathur94/JavaNotes/tree/master/src/superkeyword/withvariables)

Eg -: If both base class and subclass have a member maxSpeed, We could access maxSpeed of base class in subclass using super keyword.

2. Use of super with methods: &nbsp; This is used when we want to call parent class method.



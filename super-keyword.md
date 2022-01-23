## super keyword

The super keyword in java is a reference variable that is used to refer **parent** class objects. 

The super keyword can be used to access the superclass method when you have overridden the method in the child class. 

Sometimes a class is inherited from a superclass, in that case, if we have to call **superclass constructor** then we can do it using super() keyword. 

Note that super constructor call should be the first statement in the child class constructor. **Also when instantiating child class constructor, java first initializes the super class and then child class**. **So if the super class constructor is not _explicitly_ called then default or no-args constructor (of super class) is called by java runtime.** Let’s have a look at an example of using super class constructor.


       public class Person {
 
          private int age;

	        public Person() {
		 System.out.println("Person Created");
	       }

	        public Person(int i) {
		 this.age = i;
		 System.out.println("Person Created with Age = " + i);
         	}

         }
___________________________________________________________________________________________________________


      package com.journaldev.constructor;

      public class Student extends Person {

	private String name;

	public Student() {          //at this point default (no-arg) constructor of super class will be invoked
		System.out.println("Student Created");
	}

	public Student(int i, String n) {
		super(i); // super class parameterized constructor called
		this.name = n;
		System.out.println("Student Created with name = " + n);
	}

       }





Now if we create a Student object like below;

    Student st = new Student();

The output of the above code will be:

     Person Created
     Student Created

So the call went to the no-args constructor of Student class since there was no super call in the first statement the no-args or default constructor of Person class is called. Hence the output !!

What if we are using parameterized constructor of Student class as 

      Student st = new Student(34, "Pankaj"); 
 
then the output will be:

      Person Created with Age = 34
      Student Created with name = Pankaj

Here the output is clear because we are explicitly calling superclass (parameterized) constructor !!

The keyword “super” came into the picture with the concept of Inheritance.

**1. Use of super with variables :** &nbsp; This scenario **occurs when a child class (derived class) and parent class (base class) has same data members.** In that case there is a possibility of ambiguity for the JVM. &nbsp; [see here](https://github.com/ayushmathur94/JavaNotes/tree/master/src/superkeyword/withvariables)  &nbsp; Eg -: If both parent class and subclass have a member maxSpeed, We could access maxSpeed of parent class in subclass using super keyword. 
             
            Eg: super.variable_name

**2. Use of super with methods :** &nbsp; This is used when we want to call parent class method. **So whenever a parent and child class have same named methods** then to resolve ambiguity we use super keyword.   [Example of super with methods](https://github.com/ayushmathur94/JavaNotes/blob/master/src/superkeyword/superwithmethods/RunForSuperWithMethods.java)


**3. Use of super with constructors :** &nbsp; super keyword can also be used to access the parent class constructor from child class. ‘’super’ can call both parametric as well as non parametric constructors.  [Example of super with constructors](https://github.com/ayushmathur94/JavaNotes/blob/master/src/superkeyword/superwithconstructors/RunForSuperWithConstructor.java)

_**If a subclass constructor invokes a constructor of its superclass, either explicitly or implicitly, you might think that a whole chain of constructors called, all the way back to the constructor of Object Class. This, in fact, is the case. It is called constructor chaining.**_

## Q. When can you use the super keyword?
When you create a subclass instance, you’re also creating an instance of the parent class, which is referenced to by the super reference variable.

 The uses of the Java super Keyword are- 

* To refer to an immediate parent class instance variable, use super.
* The keyword super can be used to call the method of an immediate parent class.
* Super() can be used to call the constructor of the immediate parent class.

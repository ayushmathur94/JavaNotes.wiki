### Variable
Variable is name of area allocated in memory. A variable is assigned with a data type. It is a combination of "vary + able" that means its value can be changed.  &nbsp; &nbsp;(two operations on variable is to its core : **Declaration** and **Initialization**)

`int data=50;  //Here data is variable  `

### Typ Instance Variablees of Variables
There are three types of variables in Java :
* **instance variable**
* **local variable**
* **static variable**
________________________________________________________________________________________

 1. **Instance Variable**

    A variable **declared inside the class but outside the body of method or constructor**, is called instance variable. 
    Instance variables are **non-static** variables. 
    
    As instance variables are declared in a class, these variables are **created when an object of the class is 
    created** and destroyed when the object is destroyed. 

    Instance Variable can be **accessed only by creating objects** (of class).

    We may use access specifiers for instance variables. If we do not specify any access specifier 
    then the default access specifier will be used.

    **Initialization of Instance Variable is not Mandatory**. Its default value is 0

    **Each object (of class) will have its own copy of instance variable.**

### Rules for Instance variable in Java
* Instance variables **can use any of the four access levels (modifiers) i.e. public, private, protected, default**.
* Instance Variable **can be marked final**.
* Instance Variable **can marked transient**.
* Instance Variable **cannot be abstract.**
* Instance Variable **cannot be marked static. Instance Variable cannot have a Static modifier as it will become a Class level variable.**
* Instance Variable **cannot be marked synchronized**
* Instance Variable **cannot be marked strictfp**
* Instance Variable **cannot be marked native**

___________________________________________________________________________________________________

2. **Local variable** 

   A variable **declared inside the body of the method is called local variable**. We can use this variable only within 
   that method and the other methods in the class aren't even aware that the variable exists.

   These variable are **created when the block is entered or the function is called** and destroyed after exiting from the 
   block or when the call returns from the function.

   **Initialization of Local Variable is Mandatory.**

   **Local variables cannot use any of the access level since its scope is only inside the method.**

   **Final is the Only Non Access Modifier that can be applied to a local variable.**

___________________________________________________________________________________________________________________

3. **Static variable**

     static variable means it is class level variable i.e. **memory allocation for static variable happens only once when the class is loaded in the memory**.

    **Unlike instance variables, we can only have one copy of a static variable per class irrespective of how many objects we create.**

    **Initialization of Static Variable is not Mandatory.** Its default value is 0

    **To access static variables, we need not create an object of that class, we can simply access the variable as :**

    <code> class_name.variable_name;

    If we access the static variable like Instance variable (through an object), the compiler will show the warning message and it won’t halt the program. The compiler will replace the object name to class name automatically.

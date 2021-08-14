## static keyword

**static keyword is used to create a Class level variable in java. &nbsp; i.e. static variables and methods are part of the class, not the instances of the class.** 

(A class variable is a variable declared with the static modifier of which a single copy exists, regardless of how many instances of the class exist. )


The static variable gets memory only once in the class area at the time of class loading.

When a member is declared static, it can be accessed before any objects of its class are created, and without reference to any object.



__________________________________________________________________________________________________________________________

### static keyword usage

**1. static variables**

    Eg:
    static int count;

    private static int count;

    public static String str;

    public static final String DB_USER = "myuser";

* When a variable is declared as static, then a single copy  of variable is created and shared among all objects at class level.

* We can create static variables at class-level only.  &nbsp; [static local variables are not allowed in Java.](https://github.com/ayushmathur94/JavaNotes/blob/5fa33e3784e9a4097e096d35fd7d920b89919887/src/static_keyword/static_variable/onlyclasslevel/ClassLevelStaticVar.java)

* Usually, static variables are used with the final keyword for common resources or constants that can be used by all the objects.

* If the static variable is not private, we can access it with _**ClassName.variableName**_

* static block and static variables are executed in order they are present in a program. &nbsp; [see here](https://github.com/ayushmathur94/JavaNotes/blob/master/src/static_keyword/static_variable/staticlassblockseq/StaticClassndBlock.java)   

* Since static variables are shared across all the instances of Object, they are not thread safe.

[we can change static variable value](https://github.com/ayushmathur94/JavaNotes/blob/master/src/static_keyword/static_variable/CanVChngeStaticVarVal/CanChangeStaticVarVal.java)


_____________________________________________________________________________________________________________
**2. static methods** 
When a method is declared with static keyword, it is known as static method.

Same as static variable, static method belong to class and not to class instances.

A static method can access static data member and can change the value of it.

A static method can be invoked without the need for creating an instance (reference object) of the class.

Static methods have several restrictions :
* static methods can only directly call other static methods only. [see here](https://github.com/ayushmathur94/JavaNotes/blob/master/src/static_keyword/static_method/StaticMethodDemo.java)
* static methods can only directly access other static data.
* static methods can not refer to this or super in any way.

</br>

    Eg:

    static void foo() {
    
    }
_________________________________________________________________________________________________________________
**3. static block**

    Eg:

     static {

    // some code

     }

Java static block is the group of statements that gets executed when the class is loaded into memory by Java ClassLoader.

code inside static block is executed only once: the first time the class is loaded into memory.


Static block is used to initialize the static variables of the class. Mostly it's used to create static resources when the class is loaded.

We can't access non-static variables in the static block.

We can have multiple static blocks in a class, although it doesn't make much sense. Static block code is executed only once when the class is loaded into memory.

It is executed before the main method at the time of classloading.
_________________________________________________________________________________________________________________
**4. static inner class**

We can not declare top-level class with a static modifier, but can declare nested classes as static.  

A static nested class may be instantiated without instantiating its outer class.

A nested static class can access only the static members of the outer class.

      OuterClass.NestedStaticClass printerObj 
            = new OuterClass.NestedStaticClass(); 
  

</br>

    Eg: 

    class Test{

    static class InnerStaticClass{

    }

    } 


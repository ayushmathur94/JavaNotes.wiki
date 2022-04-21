The final keyword in Java can be used with variables, methods and classes.

In broader context we use, 

<table class="alt">
<tr><th> final variables</th><th>To create constants</th>
<tr><th>final method</th><th> To prevent method overriding</th>
<tr><th>final class</th><th>To prevent inheritance</th>
</table>

__________________________________________________________________________________
## Final Variables:

When we mark a variable as final, we can’t reassign its value.

Java allows us two ways to create a variable and assign some value to it.
1.)We can declare a variable and assign the value later on.
2.)We can declare the variable and assign the value in the same statement using the assignment operator.


We must initialize a final variable, otherwise compiler will throw compile-time error.A final variable can only be initialized once, either via an initializer or an assignment statement.


 Java Final Variables are Constant?
Since we can’t reassign a new value to the final variable, they look like constant. But, it depends on the type of the final variable.
If the final variable data type is immutable, such as primitives and String, then the final variable will remain constant.

If the final variable data type is mutable, we can call the methods to change the object state. In this case, the final variable is not constant as it can be changed. like  you can add or remove elements from final array or final collection

eg
Reference final variable :
When a final variable is a reference to an object, then this final variable is called reference final variable. For example, a final StringBuffer variable looks like
<pre>
final StringBuffer sb;
</pre>
As you know that a final variable cannot be re-assign. But in case of a reference final variable, internal state of the object pointed by that reference variable can be changed. Note that this is not re-assigning. This property of final is called non-transitivity. 
 
<pre>
class Gfg 
{ 
    public static void main(String[] args)  
    { 
        // a final reference variable sb 
        final StringBuilder sb = new StringBuilder("Geeks"); 
          
        System.out.println(sb); 
          
        // changing internal state of object 
        // reference by final reference variable sb 
        sb.append("ForGeeks"); 
          
        System.out.println(sb); 
    }     
} 
</pre>

 **Local Final Variables**

When a final variable is created inside a method, it’s called a local final variable.

<pre>
void foo(int[] ints) {
	final int x = 10;
	final boolean flag;
	flag = true;

	for (final int i : ints) {
		System.out.println(i);
	}
}
</pre>
We are able to use the final keyword in the enhanced for loop (for each loop) because when the for loop iteration is finished, a new variable is created every time. Since the i variable goes out of scope with each iteration of the loop, it is actually re-declaration each iteration, allowing the same token (i.e. i) to be used to represent multiple variables.The same is not true with the normal for loop, so the below code will throw compile-time error.

<pre>
// The final local variable j cannot be assigned. 
// It must be blank and not using a compound assignment
for(final int j = 0; j< ints.length; j++) {
	System.out.println(j);
}

</pre>
++++++++++++++++++++++++++++++++++++++++++++++++++++
## Final Class

When a class is declared as final, we can't extend it.
 The perfect example of the final class in JDK is the String class.
If you have to create an immutable class, you have to mark it as a final class.
<pre>

final class SecureAccess{
	
}

//compile time error
//class MoreSecureAccess extends SecureAccess {}

</pre>
+++++++++++++++++++++++++++++++++++++++++++++++++

## Final methods

When a method is marked as final, it's called a final method. A final method can't be overridden in the subclass. Therefore, If you want the method implementation to remain same for all the subclasses, mark them as a final method.
 For example, Object class wait() and notify() methods are final and we can't override them in our implementation classes.

Overloading is allowed for the final methods. eg
<pre>
package com.journaldev.examples;

public class Base {
	
	final void foo(int i) {}
	
	//overloading is allowed
	void foo(int i, String s){}
}

class Child extends Base{
	
	@Override
	void foo(int i, String s) {}
	
	@Override
	// void foo(int i) {}
}

</pre>

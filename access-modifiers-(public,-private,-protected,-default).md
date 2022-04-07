## Java Access Modifiers

The access modifiers specifies **the accessibility or scope of a field, method, constructor, or class.**

### I.  Java access modifiers with Classes

 *  <code> We are allowed to use only “public” or “default” access modifiers with java classes. 
* <code> If a class is “public” then we can access it from anywhere, i.e from any other class located in any other packages etc.
* <code> We can have only one “public” class in a source file and file name should be same as the public class name.
* <code> If the class has “default access” then it can be accessed only from other classes in the same package.
* <code> For example, if a class is having default access then it will not be visible in other packages and hence methods and variables of the class will also be not visible. Therefore, member’s access modifier rules get applied after the class level access modifier rules.
_____________________________________________________________________________________________________________________

### II. Java Access Modifiers with Class Members

<table class="alt">
<tr><th>Access Modifier</th><th>within class</th><th>within package</th><th>outside package by subclass only</th><th>outside package</th></tr>
<tr><td><b>Private</b></td><td>Y</td><td>N</td><td>N</td><td>N</td></tr>
<tr><td><b>Default</b></td><td>Y</td><td>Y</td><td>N</td><td>N</td></tr>
<tr><td><b>Protected</b></td><td>Y</td><td>Y</td><td>Y</td><td>N</td></tr>
<tr><td><b>Public</b></td><td>Y</td><td>Y</td><td>Y</td><td>Y</td></tr>
</table>

________________________________________________________________________________________________________________________

### 1. public 

  **If a class member is “public” then it can be accessed from anywhere.** 

[Public Access Modifier Simple Example](https://github.com/ayushmathur94/JavaNotes/tree/master/src/public_access_modifier)

### 2. private 
**If a class member is “private” then it will be accessible only inside the same class.** 

This is **the most restricted access** and the class member will not be visible to the outer world not even to other class of same package

Usually, we keep class variables as private and methods that are **intended to be used only inside the class** as private.

Also in wrapper classes, class variables are kept as private and  getter-setter methods (with public accessmodifiers) are provided to work with them.

[Private Access Modifier Simple Example](https://github.com/ayushmathur94/JavaNotes/tree/master/src/private_access_modifier)

Role of private 

**If you make any class constructor private, you cannot create the instance of that class from outside the class.**

[private constructor Example ](https://github.com/ayushmathur94/JavaNotes/blob/master/src/private_access_modifier/ConstructorConceptPvt.java)

### 3. protected 
**If class member is “protected” then it will be accessible only to the classes in the same package and to the subclasses  or sub classes in different package**

**protected** modifier is **less restricted than private**. 

Usually, we use this keyword to make sure the class variables are accessible only to the subclasses.

[protected access modifier example](https://github.com/ayushmathur94/JavaNotes/tree/master/src/protected_access_modifier)

### 4. default 
If a class member **doesn’t have any access modifier specified, then it’s treated with default access.**

The data members, class or methods  having default access modifier (i.e. doesn’t have any access modifier specified) are **accessible only within the same package.**

default is **more restrictive than protected, and public**.  &nbsp; **_Less restrictive than_ private**.

**(Least Accessible) _private < default < protected < public_ (Most Accessible)**

[default access modifier example](https://github.com/ayushmathur94/JavaNotes/tree/master/src/default_access_modifier)
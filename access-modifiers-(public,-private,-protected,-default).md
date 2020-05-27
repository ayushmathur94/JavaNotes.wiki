## Java Access Modifiers

The access modifiers specifies **the accessibility or scope of a field, method, constructor, or class.**

### I.  Java access modifiers with Classes

 *  <code> We are allowed to use only “public” or “default” access modifiers with java classes. 
* <code> If a class is “public” then we can access it from anywhere, i.e from any other class located in any other packages etc.
* <code> We can have only one “public” class in a source file and file name should be same as the public class name.
* <code> If the class has “default access” then it can be accessed only from other classes in the same package.
* <code> For example, if a class is having default access then it will not be visible in other packages and hence methods and variables of the class will also be not visible. Therefore member access modifier rules get applied after the class level access rules.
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

### 1. public keyword

  If a class member is “public” then it can be accessed from anywhere. 

//save by A.java  
  
package pack;  
public class A{  
public void msg(){System.out.println("Hello");}  
}  
//save by B.java  
  
package mypack;  
import pack.*;  
  
class B{  
  public static void main(String args[]){  
   A obj = new A();  
   obj.msg();  
  }  
}  
Output:Hello

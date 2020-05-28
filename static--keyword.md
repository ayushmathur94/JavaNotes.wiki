## static keyword

**static keyword is used to create a Class level variable in java. &nbsp; i.e. static variables and methods are part of the class, not the instances of the class.**

When a member is declared static, it can be accessed before any objects of its class are created, and without reference to any object.

[static keyword img1](https://drive.google.com/drive/folders/17jEYa9j4hgQ5Zzy1UhGLbFK9De-9MWPr)

__________________________________________________________________________________________________________________________

### static keyword usage
**1. static variables**

Eg:
  static int count;

_____________________________________________________________________________________________________________
**2. static methods** 

Eg:

   static void foo() {

       }
_________________________________________________________________________________________________________________
**3. static block**

Eg:

  static {

    // some code

     }
___________________________________________________________________________________________________________________
**4. static inner class**

Eg: 

class Test{

static class InnerStaticClass{

}

} 
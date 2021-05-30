Java is statically typed and also a **strongly typed language** because in Java, **each type of data is predefined as part of the programming language and all constants or variables defined for a given program must be described with one of the data type.**
This means that, in Java, each data type has its own strict definition. There are no implicit data type conversions when any conflicts occur between the data types. Any change in data types should be explicitly declared by the programmer.


![datatype](https://github.com/ayushmathur94/JavaNotes/blob/master/DataTypesJava.jpg)


**Two categories of Data Types -:**  &nbsp; &nbsp;
**1.)** **Primitive Data Types**  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **2.)** **Non Primitive Data Types / Object Type / Reference Type**



**A variable of a _primitive data type_ contains the value directly in the memory allocated to the variable.** For instance, a number or a character.
 
**A variable of a Non Primitive / object type is also called a reference.** **The variable itself does not contain the object, but contains a reference to the object.** The reference points to somewhere else in memory where the whole object is stored. Via the reference stored in the variable you can access fields and methods of the referenced object. It is possible to have/access many different variables via referencing the same object. This is not possible with primitive data types. &nbsp; Eg-: Wrapper Class Objects, Pojo objects etc.


### PRIMITIVE DATA TYPES 
boolean, char, short, byte, int,  long, float and double

1.) boolean : &nbsp; This is used for storing logical values. boolean data type represents only one bit of information either true or false. This type is generally returned by relational operators. 

* Wrapper Class: Boolean
* This data type is used for simple flags that track true/false conditions.
* Default value is false.
      
      Syntax -:
      boolean isDeleted ;
      boolean isPresent = true;

2.) char : &nbsp; We use this data type to store characters. The char data type is a single 16-bit Unicode character. Java uses a UNICODE, internationally accepted character set. 

* Wrapper Class: Character
* Size : 2 byte ( 16 bits )
* Minimum value: '\u0000' (or 0).
* Maximum value: '\uffff' (or 65,535).
* Default value: null ('\u0000').
* Example: char letterA ='a';

      Why is the size of char is 2 byte in java..?
      In other languages like C/C++ uses only ASCII characters and to represent all ASCII characters 8-bits is enough,
      But java uses Unicode system not ASCII code system and to represent Unicode system 8 bit is not enough to represent all characters 
      so java uses 2 byte for characters.


3.) short : &nbsp; The short data type is a 16-bit signed two’s complement integer.  The short data type can also be used to save memory  in situations where the memory savings actually matters. A short data type is 2 times smaller than an integer.

* Wrapper Class : Short
* Minimum value : -32,768 (-2^15)
* Maximum value : 32,767 (2^15 -1)
* Default value: 0
* Example: short s = 10, short r = -1000;

4.) byte : &nbsp; The byte data type is an 8-bit signed two’s complement integer. The byte data type is used to save memory in large arrays where the memory savings is most required. It saves space because a byte is 4 times smaller than an integer. 

* Wrapper Class: Byte
* Minimum value: -128 (-2^7)
* Maximum value: 127 (2^7 -1)
* Default value: 0
* Example: byte a = 10 , byte b = -50;

5.) int : &nbsp; int data type is a 32-bit signed two’s complement integer. It is generally used as the default data type for integral values.
     
* Wrapper Class: Integer
* Minimum value: (-2^31)
* Maximum value: (2^31 -1)
* The default value: 0
* Example: int a = 50000, int b = -20
     
              Note: In Java SE 8 and later, we can use the int data type to represent an unsigned 32-bit integer, which has value in the 
              range [0, 2^32-1]. Use the Integer class to use int data type as an unsigned integer.

6.) long : &nbsp; Long data type is a 64-bit signed two’s complement integer.

* Wrapper Class: Long
* Minimum value: (-2^63)
* Maximum value: (2^63 -1)
* Default value: 0L
* Example: long a = 100000L, long b = -600000L; 

        Note: In Java SE 8 and later, you can use the long data type to represent an unsigned 64-bit long, which has a minimum value of 
        0 and a maximum value of 264-1. The Long class also contains methods like compareUnsigned, divideUnsigned etc to support 
        arithmetic operations for unsigned long.


7.) float : &nbsp; The float data type is a single-precision 32-bit IEEE 754 floating point. Float is mainly used to save memory in large arrays of floating point numbers.

* Wrapper Class: Float
* Default value: 0.0f
* Values range: upto 7 decimal digits
* size : 4 byte ( 32 bits )

8.) double:  &nbsp; double data type is a double-precision 64-bit IEEE 754 floating point. For decimal values, this data type is generally the default choice. This data type should never be used for precise values, such as currency.

* Wrapper Class: Double
* Default value: 0.0d
* size : 8 byte ( 64 bits )
* Values: upto 16 decimal digits
* Example: double d1 = 123.400778;



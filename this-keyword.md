# What is ‘this’ Keyword in Java?

this keyword returns a reference to the current Object.

We can access object variable, call the method or constructor of the current object using this keyword.

‘this’ keyword can be used to refer to any member of the current object from within an instance method or a constructor.

this keyword is mostly used to avoid the confusion between a class attribute and a parameter. For example, if a parameter of a member function (i.e parameter of a local method) has the same name as that of an object variable (i.e. class variable/instance variable), then without this keyword, functionality may not work properly. &nbsp; [see here](https://github.com/ayushmathur94/JavaNotes/blob/master/src/thiskeyword/thisdemo/ThisKeyword.java)  &nbsp;
However, it is allowed to create one instance variable and one local variable or method parameter with the same name.
In this case, the local variable will hide the instance variable, which is called Variable Shadowing.
To solve this problem, we use this keyword with a field to point to the instance variable instead of the local variable.

1.) Java ‘this’ keyword can be used to refer current class instance variable. &nbsp; [see here ](https://github.com/ayushmathur94/JavaNotes/blob/master/src/thiskeyword/pointone/ThiskeywordCurr.java)

2.) We can use this() to invoke current class constructor. We can also pass parameters in this() statement. &nbsp; [see here](https://github.com/ayushmathur94/JavaNotes/blob/master/src/thiskeyword/pointtwo/ToInvokeCurClassConstructor.java)

3.) We can use ‘this’ keyword to return current class instance. &nbsp; [see here](https://github.com/ayushmathur94/JavaNotes/blob/master/src/thiskeyword/pointthree/CurrClassInstanceusinThis.java)

4.) The ‘this’ keyword can be passed as an argument in method call. &nbsp; [see here](https://github.com/ayushmathur94/JavaNotes/blob/master/src/thiskeyword/pointfour/ArgumentinMethodCallThis.java)

5.) ‘this’ keyword can be used to invoke current class method (implicitly). &nbsp; [see here](https://github.com/ayushmathur94/JavaNotes/blob/master/src/thiskeyword/pointfive/InvokecurrclasmethThis.java)

6.) Using ‘this’ keyword as an argument in the constructor call. &nbsp;[see here](https://github.com/ayushmathur94/JavaNotes/blob/master/src/thiskeyword/pointsix/Bclass.java)





Reference -:
[journaldev](https://www.journaldev.com/30873/java-this-keyword)

[geeksforgeeks](https://www.geeksforgeeks.org/this-reference-in-java/)
**What is an Exception ?**
      
     Exception is an unwanted event that interrupts the normal flow of the program. 

**Exception Hierarchy :**
    
      All exception and error types are sub classes of class Throwable, which is base class of hierarchy. 
      One branch is headed by Exception. This class is used for exceptional conditions that user programs should catch. 
      NullPointerException is an example of such an exception.
      Another branch, Error are used by JVM (Java Vitrual Machine) and JRE (Java Runtime Environment) to indicate errors having related 
      with the runtime environment itself. StackOverflowError is an example of such error.

![exceptionhie](https://github.com/ayushmathur94/JavaNotes/blob/master/ExceptionH.png)


**How Java Handles Exceptions ?**
  
    Java is an object-oriented programming language. So whenever an error occurs while executing a statement, it creates an exception     
    object. The normal flow of the program halts and JRE tries to find someone that can handle the raised exception.
    The exception object contains a lot of debugging information such as method hierarchy, line number where the exception occurred, 
    type of exception, etc. When the exception occurs in a method, the process of creating the exception object and handing it over to 
    the runtime environment is called “throwing the exception”.

    Once the runtime system receives the exception object, it tries to find the handler for the exception. Exception handler is the block of code that can process exception object.
The logic to find the exception handler is simple - starting the search . if methods call statck is A->B->C and exception is raised in method C , then the search for appropriate handler will move from C->B->A.


**
Checked Exceptions – These are recoverable. These are derived from the Exception class. For example, IOException and FileNotFoundException are checked exceptions.


Unchecked Exceptions – These are not recoverable and occur at runtime. These are derived from java.lang.RuntimeException class. For example, NullPointerException and IllegalArgumentException are unchecked exceptions.

Java being an object oriented programming language, whenever an error occurs while executing a statement, creates an exception object and then the normal flow of the program halts
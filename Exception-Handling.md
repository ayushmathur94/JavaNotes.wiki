**What is an Exception ?**
      
     Exception is an unwanted event that interrupts the normal flow of the program. 

**Exception Hierarchy :**
    
      All exception and error types are sub classes of Throwable class, which is base class of hierarchy. 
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
If an appropriate exception handler is found , the exception object is passed to the handler to process it. The handler is said to be catching the exception. If there is no appropriate handler found then the program terminates and prints information about the exception
to the console.


**Java Exception Handling keywords :**
1.) throw : We know that if an error occurs, an exception object is getting created and then Java runtime starts processing to handle 
them. Sometimes we might want to generate exceptions explicitly in our code, for example in a user authentication program we should 
throw exceptions to clients if the password is null. The throw keyword is used to throw exceptions to the runtime to handle it.

2.) throws : When we are throwing an exception in a method and not handling it, then we have to use the throws keyword in the method 
signature to let the caller program know the exceptions that might be thrown by the method. The caller method might handle these exceptions or propagate them to its caller method using the throws keyword. We can provide multiple exceptions in the throws clause 
and it can be used with the main() method also.

3.) try catch : 
We use try-catch block for exception handling in our code. try is the start of the block and contains set of statements where an exception can occur. catch is at the end of the try block to handle the exceptions. We can have multiple catch blocks with a try block.
The try-catch block can be nested too. The catch block requires a parameter that should be of type Exception. 
> A generic catch block can handle all the exceptions. <br/>
 If you are wondering why we need other catch handlers when we have a generic that can handle all. This is because in generic exception handler you can display a message but you are not sure for which type of exception it may trigger so it will display the same message for all the exceptions and user may not be able to understand which exception occurred. Thats the reason you should place is at the end of all the specific exception catch blocks. try-catch blocks can be nested similar to if-else statements.

4.) finally : 
the finally block is optional and can be used only with try-catch block. Since exception halts the process of execution, we might have some resources open that will not get closed, so we can use the finally block. The finally block gets executed always, whether an exception occurred or not. We can have only one finally block with a try-catch statement.



### Errors: 
Errors are exceptional scenarios that are out of the scope of application and it’s not possible to anticipate and recover from them. For example, hardware failure, JVM crash, or out-of-memory error. That’s why we have a separate hierarchy of errors and we should not try to handle these situations. Some of the common Errors are OutOfMemoryError and StackOverflowError.


Checked Exceptions: Checked Exceptions are exceptional scenarios that we can anticipate in a program and try to recover from it. For example, FileNotFoundException. We should catch this exception and provide a useful message to the user and log it properly for debugging purposes. The Exception class is the parent class of all Checked Exceptions. If we are throwing a checked exception, we must catch it in the same method or we have to propagate it to the caller using the throws keyword.


Runtime Exceptions : Runtime Exceptions are caused by bad programming. For example, trying to retrieve an element from the Array. We should check the length of the array first before trying to retrieve the element otherwise it might throw ArrayIndexOutOfBoundException at runtime. RuntimeException class is parent class of all runtime exceptions. If we are throwing any runtime exception in a method, it’s not required to specify them in the method signature throws clause. Runtime exceptions can be avoided with better programming. In Java, exceptions under Error and RuntimeException classes are unchecked exceptions, everything else under throwable is checked.

Java Exception and all of its subclasses don’t provide any specific methods and all of the methods are defined in the base class – Throwable. The Throwable class implements the Serializable interface for interoperability. Some of the useful methods of Throwable class are :

public String getMessage() – This method returns the message String of Throwable and the message can be provided while creating the exception through its constructor.


public String getLocalizedMessage() – This method is provided so that subclasses can override it to provide a locale-specific message to the calling program. Throwable class implementation of this method use getMessage() method to return the exception message.


public synchronized Throwable getCause() – This method returns the cause of the exception or null if the cause is unknown.


public String toString() – This method returns the information about Throwable in String format, the returned String contains the name of Throwable class and localized message.


public void printStackTrace() – This method prints the stack trace information to the standard error stream, this method is overloaded and we can pass PrintStream or PrintWriter as an argument to write the stack trace information to the file or stream.



[Read This For More](https://www.journaldev.com/1696/exception-handling-in-java)

[Also this](https://beginnersbook.com/2013/04/java-exception-handling/)



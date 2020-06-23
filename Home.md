                                                   **Q&A's**

1. What is the difference between **Abstract** and **Interface**? 
  > Basically an abstraction is to represent the essential features rather then implementing or showing every detail. And 
   moreover abstraction is used when you want the thing but you don't know how it is implemented. And also it is used when 
   one have some common functionality. Just take the example of car, so you know what are the features of car and when you 
   want any upgrades for it one can extend it and add new features. 
   Interface is like contract and also it is used to achieve the loose coupling. And interface is pure **abstraction**. 
   A class can extend one abstract class at a time but in case of interface a class can extend any number of interfaces.
2. What are the disadvantages of Inheritance? 
   > 1. Two classes get tightly coupled
     2. Increased time/effort it takes the program to jump through all the levels of overloaded classes. If a given class 
        has ten levels of abstraction above it, then it will essentially take ten jumps to run through a function defined 
        in each of those classes.
     3. Suppose if a method in base class is deleted, then the classes extending it should be refactored, this is quite 
        complicated.
3. Can we **overload a overridden method** from the base class ?
   > In my perspective it is not possible. If I do so, compiler will throw me an error.
4. What is **Static** keyword, what purpose does it serve? 
   > The static makes an item non-instantiable,it means the static item cannot be instantiated. If the static modifier is 
     applied to a class then that class cannot be instantiated using the new keyword. If the static modifier is applied to 
     a variable, method or property of class then they can be accessed without creating an object of the class, just use 
     className.propertyName, className.methodName.
5. what, where and why is **Dependency Injection(DI)** ?
   > It allows the creation of dependent objects outside of a class and provides those objects to a class through 
     different ways. Using DI, we move the creation and binding of the dependent objects outside of the class that depends 
     on them.
     It is used in  assembling loosely coupled components, and at configuring these components. Especially if the 
     association between the components lasts throughout the lifetime of the components.   
     It enables you to replace dependencies without changing the class that uses them. It also reduces the risk that you 
     have to change a class just because one of its dependencies changed


  


**# Principles of object-oriented programming**
These are the four main principles of the object-oriented programming paradigm. 
Understanding them is essential to becoming a successful programmer.

> * Encapsulation
> * Inheritance
> * Abstraction
> * Polymorphism

**## Encapsulation**
Encapsulation is a process of wrapping code and data together into a single unit.

It's like a capsule containing a mix of several medicines, and it is a technique that helps protect instance variables.

This can be achieved by using private access modifiers that can’t be accessed by anything outside the class. To access private states safely, we have to provide public getter and setter methods. (In Java, these methods should follow JavaBeans naming standards.)

## Advantages of encapsulation in Java
We can make a class read-only or write-only: 
For a read-only class, we should provide only a getter method. 
For a write-only class, we should provide only a setter method.
Control over the data: We can control the data by providing logic to setter methods, just like we restricted the stock keeper from assigning negative values in the example.
Data hiding: other classes can’t access private members of a class directly.

**## Inheritance**
Inheritance is a mechanism in which one object acquires all the states and behaviours of a parent object.

Inheritance uses a parent-child relationship (IS-A relationship).

So what exactly is inherited?
Visibility/access modifiers impact what gets inherited from one class to another.

In Java, as a rule of thumb, we make instance variables private and instance methods public.

In this case, we can safely say that the following are inherited:
* public instance methods.
* private instance variables (private instance variables can be accessed only through public getter and setter methods).

There are five types of inheritance in Java. They are single, multilevel, hierarchical, multiple, and hybrid.



Ref:https://www.freecodecamp.org/news/java-object-oriented-programming-system-principles-oops-concepts-for-beginners/
This design pattern restricts the instantiation of a class to one object. This is useful when exactly one object is needed to coordinate the action.

1. Ensure a class only has one instance and provides global access to it.
2. While creating the instance don't allow parameters to the constructors. One private parameter less constructor should be there in class
3. Constructor is private to restrict further extend of class. Mark class sealed to restrict inheritance and improve performance of CLR.

## Advantages

Let's start with the problem of creating multiple instances. When we create a object memory will be allocated in RAM. For multiple object multiple memory cells will be allocated in RAM. 
Both Stack and Heap uses RAM. Stack is used for static memory allocation and Heap is used for dynamic memory allocation.
So creating unnecessary object will just occupy space in RAM

## Disadvantages

1. There can be only one instance which is though the single most feature of this pattern, it is also an inhibiting feature when more than one instance is required. For example, if more than one one logger is needed and logging mechanism is implemented through singleton.
2. Serialization of instantiation is required in-order to make singleton class thread-safe.
3. Global access to singleton object is a bad design practice.
4. Singleton does not support inheritance of the class.


## Extras
- #### Lazy Initialization/Loading
        Object on demand is also called lazy loading. Lazy loading delays the initialization of object.
        Lazy loading refers to the creating and initializing the object when it's required for the first time. This means 
        you can define the object whenever you wish to but it actually gets created only when you access 
        method/properties.
- #### Static vs Singleton
       Static classes are great when you want to collect related pieces of functionality but you don't need to create any 
       instances of the class. Example: utility class can be made be static where different util methods can be added in 
       the static util class.

       A singleton is used when you want to create object but only one instance of class. Example: Shared resources like 
       logging, database where many part of your program might want to use the same resource and you might want to have 
       all access go through a single point.

## Examples
 * https://www.geeksforgeeks.org/java-singleton-design-pattern-practices-examples/

## Links
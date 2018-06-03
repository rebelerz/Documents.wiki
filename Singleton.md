This design pattern restricts the instantiation of a class to one object. This is useful when exactly one object is needed to coordinate the action.

1. Ensure a class only has one instance and provides global access to it.
2. While creating the instance don't allow parameters to the constructors. One private parameter less constructor should be there in class
3. Constructor is private to restrict further extend of class. Mark class sealed to restrict inheritance and improve performance of CLR.

## Advantages

Let's start with the problem of creating multiple instances. 

## DisAdvantages

## Examples

## Links
This pattern define an interface for creating an object, but let the sub class decide which class to instantiate.

Factory pattern creates object without exposing the creation logic to the client and refer to the newly created object using a common interface.

Client (Uses)->Factory (Creates)-> Product

## When to Use

1. The object needs to be extended to sub classes.
2. The classes doesn't know what exact sub classes it has to create.
3. The product implementation tend to change over time and the client remains unchanged.

## Pros

1. Abstraction(Allows to hide implementation in an application, where interfaces make up the application)
2. Allows to easily test the application, as you can mock/stub certain part of your application.
3. Allows to change the application easily because of the decoupled design.
4. It really helps in objects creation & deletion (to control life cycle methods of an object) in dependency injection concepts(This is one of the best design approach with DI)

## Cons

1. Makes code more complex and difficult to understand the flow. Too much abstraction

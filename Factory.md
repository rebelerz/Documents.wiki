This pattern define an interface for creating an object, but let the sub class decide which class to instantiate.

Factory pattern creates object without exposing the creation logic to the client and refer to the newly created object using a common interface.

Client (Uses)->Factory (Creates)-> Product

## When to Use

1. The object needs to be extended to sub classes.
2. The classes doesn't know what exact sub classes it has to create.
3. The product implementation tend to change over time and the client remains unchanged.
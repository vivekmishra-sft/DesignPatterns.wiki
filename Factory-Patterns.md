# Factory Patterns
These patterns fall under the category of creational design patterns. Here are some factory patterns:
## Simple Factory
Simple factory pattern is actually not a pattern, but it may be considered as a pattern. That is why it is called as simple factory. It is a very simple form of a factory that removes duplicate code and keeps you DRY.
## Factory Method Pattern
* The factory method pattern uses factory methods to deal with the problem of creating objects without having to specify the exact class of the object that will be created.
* This is done by creating objects by calling a factory method - either specified in an interface and implemented by child classes, or implemented in a base class and optionally overridden by the derived classes - rather than by calling a constructor.
## The Abstract factory pattern
* The abstract factory pattern provides a way to encapsulate a group of individual factories that have a common theme without specifying their concrete classes.
* In normal usage, the client software creates a concrete implementation of the abstract factory and then uses the generic interface of the factory to create the concrete objects that are part of the theme.
* This pattern separates the details of implementation of a set of objects from their general usage and relies on object composition, as object creation is implemented in methods exposed in the factory interface.

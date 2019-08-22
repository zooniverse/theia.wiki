## Domain Model

The [domain model](Domain-Model) specifies the objects for creating pipeline configurations, as well as objects to track the processing of a particular request.

## Adapters

[Adapters](Adapters) encapsulate the acquisition of imagery from a particular provider. They are responsible for receiving an `ImageryRequest` and producing one or more JobBundle objects for subsequent processing.

## Operations

Each discrete operation on a JobBundle is represented by an [operation](Operations). Operations implement the `AbstractOperation` class.

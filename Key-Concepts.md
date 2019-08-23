## The API

In the `/theia` folder is a Django app that encapsulates access to the configuration objects and allows the creation of imagery requests

### Domain Model

The [domain model](Domain-Model) of the Django app specifies the objects for creating pipeline configurations, as well as objects to track the processing of a particular request.

## Adapters

[Adapters](Adapters) encapsulate the acquisition of imagery from a particular provider. They are responsible for receiving an `ImageryRequest` and producing one or more JobBundle objects for subsequent processing.

## Operations

Each discrete operation on a JobBundle is represented by an [operation](Operations). Operations implement the `AbstractOperation` class.

## Tests

The test suite is in this folder and can be invoked by `pipenv run tests`
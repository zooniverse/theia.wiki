Theia is an image processing pipeline. Initially developed to support the [Floating Forests](https://www.zooniverse.org/projects/zooniverse/floating-forests) project, the idea is to create a multi-tenant/multi-pipeline service for [satellite image](Supported-Satellites) acquisition, processing, and upload into the Zooniverse patterned after [Caesar](http://github.com/zooniverse/caesar). Because GIS and image processing are both done more readily in Python than in Ruby, Python 3 is our implementation language. From Caesar, we retain the [ideas](Key-Concepts) of:

1. Configuration objects stored in the database
1. An API for modifying the configuration objects and making requests
1. Asynchronous workers to perform requests stored in task queues

Theia is a microservice intended to run on the microservices kube. As such, it can either be [run locally](Running-Locally) or can be [run using docker](Run-In-Docker), which will automatically provide database support, an app node, and a worker node. [Libraries](Tech-Stack) were chosen to replace Ruby libraries with similar functionality.

[Resources](Resources)
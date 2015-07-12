# The Fundamentals

## Within the context of the API, please describe the findamental building blokcs of the API

### What is an API End Point ?
And end point in the API represents a resource which client applications can perform actions on.  Each end point can support any number of defined RESTish verbs like POST, GET etc. The minimum set of files an end point requires is a Controller, Model, Entity and Route.

### What is a Model and how is it used?
A model is a normal Phalcon object that you are probably already familiar with.  The API contains an extended version of a [Phalcon Model](https://docs.phalconphp.com/en/latest/reference/models.html) that you should base all models off of from within your application.  A model represents a table from your persistence layer.  Each Phalcon model expects a primary key which is often detected via Phalcon::ORM.  The upstream Entity object depends on a model to perform crud operations.  

### Entities
An entity is a custom contstruct of the API.  It acts as a layer of abstraction that sits on top of and coordinates among models and their relationsionships.  It also takes into account an associated searchHelper object that further describes how the entity should gather and data before turning to the requesting client.

### Controllers
A controller is also a normal Phalcon object with some specific enhancements for performaing it's responsabilities.  It catches requests from a calling client (ie a web browser) and gathers any specific data beforing delegating work to an underlying entity.  The controller also formats data returned from an Entity into the correct format configured in the API.  JSON repsonses are the most tested, but an abstraction layer provides an option to use a different response format.

### The searchHelper
A SearchHelper works in conjunction with an entity to further guide the API in gathering and formating data.  Specifically, a SearhcHelper drives entity behavior around building relationships, filtering data and showing or hiding columns.

### Routes
Used to define the verbs your API supports.  Connects each verb to an action on the controller.

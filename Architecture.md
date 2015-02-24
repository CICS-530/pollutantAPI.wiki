## MVC Architecture

The architecture of this project is an implementation of the MVC (Model-View-Controller) pattern, commonly found in many web applications.

The main model classes are the **Disease**, **Toxin** and **Category** models. There are two intermediary models (one is completely virtual): **Disease_Toxin** and **Category_Disease** which link all the models together. 

There is an option to create other real-time pollution data, but feasibility is still suspect.

There are three controller classes, each of which inherit from the main `AppController` class found in the `app/Controller` folder. All three classes contain the typical REST API methods (although limited to only GET methods for now). 

The main common methods implemented will be:
* `getAll()`
* `getByID()`
* `getByName()`

Each of the above methods will be mapped to a specific URL related to the entity a user is interested in (i.e. the **Category** controller's `getAll()` method will be mapped to the url: `category/findall`). More complex queries will emerge as the relationships between each entity are explored.

The views that exist will only be to generate valid JSON. No actual HTML views will be provided. 

A typical use case of this REST API is similar to the following:

1. User wishes to get certain data (in this case, a disease with the ID of 620) from the service.
2. User goes to the following URL `http://www.example.com/disease/index/620`
3. Website returns the correct JSON representation of the queried disease
4. User takes the data and does whatever transformations he/she needs to do.


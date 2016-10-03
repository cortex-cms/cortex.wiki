## Cortex Glossary of Terms

* ####Content Item
A Content Item is an object created in Cortex that descends from a Content Type. It is created in the system using the fields from its parent Content Type, storing the data into Field Items. 

* ####Content Type
A Content Type in Cortex reflects what a standard table would in a traditional database. Content Types are created and given attributes via their association with Fields, which determine what goes on the Content Type and what the data should be expected to look like. From there Content Types are used as blueprints for creating Content Items, which will reflect individual records of the Content Type.

* ####Contract
A Contract is a collection of similar Content Types in a singular index or grouping. A common example of Contracts in the system would be media. While there may be many very different kinds of Media (Youtube videos, Images, Gifs, etc.) they are all still generically grouped as the Media Contract. Contracts are specified by the Content Type's creator on creation and can be changed anytime.

* ####Decorator
In Cortex Decorators are large data structures that detail how the Content Type creator would want both the Index and Form Wizard displayed for that Content Type. The large decorator hash contains numerous specificities to allow for the customization of CSS Classes, Fields present, Methods called, Column Displays, and much, much more.

* ####Field
Fields exist in Cortex to be paired with a Content Type to represent its attributes. Initially all fields in the system are empty and typeless - only when they're paired with a Field Type do they actually begin to represent the attributes on the Content Type. 
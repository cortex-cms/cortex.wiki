# Cortex API

## Purpose of this document

This document serves as an overview of the Cortex APIs available. As Cortex is still in development, both the API and the document are in a state of flux.

## Swagger

This API is documented via Swagger. This contains specific endpoints, parameters, and response models.

SwaggerUI is provided at [http://docs.api.cbcortex.com/](http://docs.api.cbcortex.com). 

Swagger Endpoints are available at  [http://api.cbcortex.com/api/v1/swagger_doc.json](http://api.cbcortex.com/api/v1/swagger_doc.json) and [http://dev.api.cbcortex.com/api/v1/swagger_doc.json](http://dev.api.cbcortex.com/api/v1/swagger_doc.json). 

## Authorization

Cortex API uses OAuth2 for Authentication and Authorization. All grant types are supported. 

The following scopes are available:

* `public` - View your public information **Default**
* `view:profile` - View your profile information
* `modify:profile` - Make changes to your profile information
* `view:tenants` - View tenants you control
* `modify:tenants` - Make changes to, create and delete, tenants you control
* `view:users` - View users you control
* `modify:users` - Make changes to, create and delete, users you control
* `view:posts` - View posts you control
* `modify:posts` - Make changes to, create and delete, posts you control
* `view:media` - View media you control
* `modify:media` - Make changes to, create and delete, media you control

## Resources

* Categories
* Media
* Occupations
* Posts
* Tenants
* Users

### Categories

Categories act as a nested set, living in a tree-like structure with parents and children. Our API provides both this hierarchy and a flat list of categories, with a minimum depth as an optional parameter.

### Media

Media covers any potential file-type to be stored in or linked to by the Cortex. This includes:

* Audio
* Static Image
* Video
* Youtube Links
* Documents

### Occupations

Occupations act as a nested set of Industries with specific Occupations beneath them. These all contain SOC codes.

### Posts

Posts serve as a distribution medium for other content. They can be categorized, assigned to an occupation, and contain media of any format.

The posts endpoint also includes other posts-specific functionality, such as post filters and post tags.

### Tenants

Tenants are the foundation of the channel-focused distribution of Cortex, but are currently very limited in scope. This will be expanded soon.

### Users

Users are for authorization and authentication.
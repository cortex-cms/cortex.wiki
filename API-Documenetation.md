# Cortex API

## Purpose of this document

This document serves as an overview of the Cortex APIs available. As Cortex is still in development, both the API and the document are in a state of flux.

## Swagger

This API is documented via Swagger. You can find this documentation at [http://api.cbcortex.com/api/v1/swagger_doc.json](http://api.cbcortex.com/api/v1/swagger_doc.json). This contains specific endpoints, parameters, and response models.

## Resources

* Categories
* Media
* Occupations
* Posts
* Tenants
* Users

### Categories

Categories act as a nested set, living in a tree-like structure with parents and children. Our API provides both this hierarchy and a flat list of categories, with a minimum depth as an optional paramter.

### Media

Media covers any potential file-type to be stored in the Cortex.

### Occupations

Occupations act as a nested set of Industries with specific Occupations beneath them. These all contain SOC codes.

### Posts

Posts serve as a distribution medium for other content. They can be categorized, assigned to an occupation, and contain media of any format.

The posts endpoint also includes other posts-specific functionality, such as post filters and post tags.

### Tenants

Tenants.

### Users

Users.
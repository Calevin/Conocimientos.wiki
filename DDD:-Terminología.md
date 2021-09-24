### DDD terminology

* Domain: a company’s overall business domain.
* Subdomain: a fine-grained area of the business domain. All the subdomains together add up to the company’s business domain.
* Ubiquitous language: a language shared by the team, developers, domain experts, and other participants.
* Bounded Context: a logical boundary of the business context in a domain.
* Entity: a domain object that has an identity. For example, a product can be identified using a product id.
* Value Object: an object (for example, money) that’s identified by its value.
* Aggregate: a root entity representing the hierarchy of objects. Generally, it represents a transaction boundary.
* Service: an object that implements some logic that doesn’t fit into a single entity. Services are stateless.
* Repository: objects that retrieve or persist domain objects to or from the data store.
* Factory: a factory is an object with methods for directly creating domain objects.

### Fuente 
https://pankaj02.medium.com/restful-microservices-with-spring-boot-and-kubernetes-2608cf35520b
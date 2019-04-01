The generic documentation on the REST API is available at [http://files.cuba-platform.com/swagger/7.0](http://files.cuba-platform.com/swagger/7.0).

Any running CUBA application also exports the project-specific documentation generated according to the [Swagger specification version 2.0.](https://swagger.io/docs/specification/2-0/basic-structure/)

The documentation is available at the following URLs:

* `/rest/v2/docs/swagger.yaml` - YAML version of generic documentation.
* `/rest/v2/docs/swagger.json` - JSON version of generic documentation.
* `/rest/v2/docs/swaggerDetailed.yaml` - YAML version of project-specific Swagger documentation.
* `/rest/v2/docs/swaggerDetailed.json` - JSON version of project-specific Swagger documentation.

For example:

```
http://localhost:8080/app/rest/v2/docs/swagger.yaml
http://localhost:8080/app/rest/v2/docs/swaggerDetailed.yaml
```

The documentation can be used to visualize, test or generate a client code for the REST API. See the following tools: [Swagger UI](https://swagger.io/tools/swagger-ui/), [Swagger Inspector](https://swagger.io/tools/swagger-inspector/), [Postman](https://www.getpostman.com/), [Swagger Codegen](https://swagger.io/tools/swagger-codegen/).

The generated documentation includes:
1. CRUD operations, such as:
* entity CRUD operations:

![swagger crud](https://doc.cuba-platform.com/manual-7.0/img/swagger_crud.png)

* [Getting an Entity Instances List](https://github.com/cuba-platform/restapi/wiki/Getting-an-Entity-Instances-List),
* filtering entities.

All CRUD parameters and responses have a model available, for example:

![swagger crud model](https://doc.cuba-platform.com/manual-7.0/img/swagger_crud_model.png)

2. Predefined [REST queries](https://github.com/cuba-platform/restapi/wiki/Predefined-JPQL-Queries-Configuration):

![swagger query](https://doc.cuba-platform.com/manual-7.0/img/swagger_query.png)

3. Exposed [services](https://github.com/cuba-platform/restapi/wiki/Services-Configuration):

![swagger service](https://doc.cuba-platform.com/manual-7.0/img/swagger_service.png)

[**Next: Using REST API**](https://github.com/cuba-platform/restapi/wiki/Using-REST-API)
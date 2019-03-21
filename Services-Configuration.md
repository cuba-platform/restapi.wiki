The list of service methods that are available via the REST API must be configured in the CUBA application in files registered in the `cuba.rest.servicesConfig` application property of the **web** or **portal** module (e.g in the `web-app.properties` file):

```
cuba.rest.servicesConfig = +com/company/myapp/rest-services.xml
```

The content of the `rest-services.xml` must be placed in the root package of the **web** or **portal** module (e.g. `com.company.myapp`). Its content is defined by the rest-services-v2.xsd schema, for example:
In the CUBA application, predefined JPQL queries must be specified in files registered in the [cuba.rest.queriesConfig](https://doc.cuba-platform.com/manual-7.0/app_properties_reference.html#cuba.rest.queriesConfig) application property of the **web** or **portal** module (e.g in the `web-app.properties file`):

```
cuba.rest.queriesConfig = +com/company/myapp/rest-queries.xml
```

The [`rest-queries.xml`](http://schemas.haulmont.com/cuba/7.0/rest-queries.xsd) file must be placed in the root package of the **web** or **portal** module (e.g. `com.company.myapp`). Its content is defined by the rest-queries.xsd schema, for example:

```XML


<?xml version="1.0"?>
<queries xmlns="http://schemas.haulmont.com/cuba/rest-queries.xsd">
    <query name="carByVin" entity="sample$Car" view="carEdit">
        <jpql><![CDATA[select c from sample$Car c where c.vin = :vin]]></jpql>
        <params>
            <param name="vin" type="java.lang.String"/>
        </params>
    </query>
    <query name="allColours" entity="sample$Colour" view="_local">
        <jpql><![CDATA[select u from sample$Colour u order by u.name]]></jpql>
    </query>
    <query name="carsByIds" entity="sample$Car" view="carEdit" cacheable="true">
        <jpql><![CDATA[select c from sample$Car c where c.id in :ids]]></jpql>
        <params>
            <param name="ids" type="java.util.UUID[]"/>
        </params>
    </query>
    <query name="myOrders" entity="sample$Order" view="orderBrowse">
        <jpql><![CDATA[select o from sample$Order o where o.createdBy = :session$userLogin]]></jpql>
    </query>
</queries>
```

An example of how to configure and execute a query can be found in the [Executing a JPQL Query (GET)](https://github.com/cuba-platform/restapi/wiki/Executing-a-JPQL-Query-(GET)) and [Executing a JPQL Query (POST)](https://github.com/cuba-platform/restapi/wiki/Executing-a-JPQL-Query-(POST)) chapter.

The platform also provides the predefined `all` query for getting all instances of a specified entity type. It can be used with `/count` to receive the total number of entity instances, for example:

```
http://localhost:8080/app/rest/v2/queries/sales$Order/all/count
```

The `query` element can have the cacheable attribute that enables [caching](https://doc.cuba-platform.com/manual-latest/entity_cache.html) of the query.

A query can contain predefined parameters that take the values of the current user id and login: `session$userId` and `session$userLogin`. You don’t have to declare them in the `params` element (see the example above).

[**Next: Services Configuration**](https://github.com/cuba-platform/restapi/wiki/Services-Configuration)
It is also possible to execute a query with POST HTTP request. POST request can be used when you need to pass a collection as query parameter value. In this case, the type of the query parameter in REST queries configuration file must end with square brackets: `java.lang.String[]`, `java.util.UUID[]`, etc.

```XML
<?xml version="1.0"?>
<queries xmlns="http://schemas.haulmont.com/cuba/rest-queries.xsd">
    <query name="ordersByIds" entity="sales$Order" view="order-edit-view">
        <jpql><![CDATA[select o from sales$Order o where o.id in :ids and o.status = :status]]></jpql>
        <params>
            <param name="ids" type="java.util.UUID[]"/>
            <param name="status" type="java.lang.String"/>
        </params>
    </query>
</queries>
```

Query parameters values must be passed in the request body as JSON map:

```JSON
{
  "ids": ["c273fca1-33c2-0229-2a0c-78bc6d09110a", "e6c04c18-c8a1-b741-7363-a2d58589d800", "d268a4e1-f316-a7c8-7a96-87ba06afbbbd"],
  "status": "ready"
}
```

The POST request URL:

`http://localhost:8080/app/rest/v2/queries/sales$Order/ordersByIds?returnCount=true`

[**Next: Service Method Invocation (GET)**](https://github.com/cuba-platform/restapi/wiki/Service-Method-Invocation-(GET))

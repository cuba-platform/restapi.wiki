Suppose there is an OrderService [service](https://doc.cuba-platform.com/manual-7.0/services.html) in the system. The implementation looks as follows:

```Java
package com.company.sales.service;

import com.haulmont.cuba.core.EntityManager;
import com.haulmont.cuba.core.Persistence;
import com.haulmont.cuba.core.Transaction;
import org.springframework.stereotype.Service;
import javax.inject.Inject;
import java.math.BigDecimal;

@Service(OrderService.NAME)
public class OrderServiceBean implements OrderService {

    @Inject
    private Persistence persistence;

    @Override
    public BigDecimal calculatePrice(String orderNumber) {
        BigDecimal orderPrice = null;
        try (Transaction tx = persistence.createTransaction()) {
            EntityManager em = persistence.getEntityManager();
            orderPrice = (BigDecimal) em.createQuery("select sum(oi.price) from sales$OrderItem oi where oi.order.number = :orderNumber")
                    .setParameter("orderNumber", orderNumber)
                    .getSingleResult();
            tx.commit();
        }

        return orderPrice;
    }
}
```

Before the execution with the REST API a service method invocation must be allowed in the [configuration file](https://doc.cuba-platform.com/manual-7.0/rest_api_v2_services_config.html). The rest-services.xml file must be created in the main package of the **web** module (e.g. `com.company.sales`). Then the file must be defined in the application properties file of the **web** module (web-app.properties).

```Properties
cuba.rest.servicesConfig = +com/company/sales/rest-services.xml
```

`rest-services.xml` content:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<services xmlns="http://schemas.haulmont.com/cuba/rest-services-v2.xsd">
    <service name="sales_OrderService">
        <method name="calculatePrice">
            <param name="orderNumber"/>
        </method>
    </service>
</services>
```

To invoke the service method the following **GET** request must be executed:

`http://localhost:8080/app/rest/v2/services/sales_OrderService/calculatePrice?orderNumber=00001`

The request URL parts:

* `sales_OrderService` - a service name.
* `calculatePrice` - a method name.
* `orderNumber` - an argument name with the value.

An OAuth token must be put in the `Authorization` header with the `Bearer` type.

A service method may return a result of simple datatype, an entity, an entities collection or a serializable POJO. In our case a BigDecimal is returned, so the response body contains just a number:

`39.2`

[**Next: Service Method Invocation (POST)**](https://github.com/cuba-platform/restapi/wiki/Service-Method-Invocation-(POST))
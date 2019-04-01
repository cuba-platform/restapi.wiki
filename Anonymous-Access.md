By default, anonymous access is disabled. To enable it, use the `cuba.rest.anonymousEnabled` application property. A request is considered to be anonymous if it doesn’t contain an `Authentication` header. In this case, the [SecurityContext](https://doc.cuba-platform.com/manual-7.0/securityContext.html) will contain an anonymous user session.

To set up permissions for anonymous user you must define [roles](https://doc.cuba-platform.com/manual-7.0/roles.html) for the user specified by the `cuba.anonymousLogin` application property.

[**Next: Other REST API Settings**](https://github.com/cuba-platform/restapi/wiki/Other-REST-API-Settings)
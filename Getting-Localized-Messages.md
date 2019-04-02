There are methods in the REST API for getting localized messages for entities, their properties and enums.

For example, to get a list of localized messages for the `sec$User` entity you have to execute the following **GET** request:

`http://localhost:8080/app/rest/v2/messages/entities/sec$User`

An OAuth token must be put in the `Authorization` header with the `Bearer` type.

You can explicitly specify the desired locale using the **Accept-Language** http header.

The response will be like this:

```JSON
{
  "sec$User": "User",
  "sec$User.active": "Active",
  "sec$User.changePasswordAtNextLogon": "Change Password at Next Logon",
  "sec$User.createTs": "Created At",
  "sec$User.createdBy": "Created By",
  "sec$User.deleteTs": "Deleted At",
  "sec$User.deletedBy": "Deleted By",
  "sec$User.email": "Email",
  "sec$User.firstName": "First Name",
  "sec$User.group": "Group",
  "sec$User.id": "ID",
  "sec$User.ipMask": "Permitted IP Mask",
  "sec$User.language": "Language",
  "sec$User.lastName": "Last Name",
  "sec$User.login": "Login",
  "sec$User.loginLowerCase": "Login",
  "sec$User.middleName": "Middle Name",
  "sec$User.name": "Name",
  "sec$User.password": "Password",
  "sec$User.position": "Position",
  "sec$User.substitutions": "Substitutions",
  "sec$User.timeZone": "Time Zone",
  "sec$User.timeZoneAuto": "Autodetect Time Zone",
  "sec$User.updateTs": "Updated At",
  "sec$User.updatedBy": "Updated By",
  "sec$User.userRoles": "User Roles",
  "sec$User.version": "Version"
}
```

To get the localization for enum, use the following URL:

`http://localhost:8080/app/rest/v2/messages/enums/com.haulmont.cuba.security.entity.RoleType`

If you omit the entity name or enum name part in the URL, you’ll get the localization for all entities or enums.

[**Next: Data Model Versioning Example**](https://github.com/cuba-platform/restapi/wiki/Data-Model-Versioning-Example)
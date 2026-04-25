# 📋 Okta User Profile — Attribute Schema Reference

Full reference of all attributes configured in the Okta Universal Directory Profile Editor for this project.

---

## Base Attributes (Okta Default)

These attributes are part of Okta's default user profile schema and cannot be deleted.

| Display Name | Variable Name | Data Type | Attribute Type |
|---|---|---|---|
| Username | `login` | string | Base |
| First name | `firstName` | string | Base |
| Last name | `lastName` | string | Base |
| Middle name | `middleName` | string | Base |
| Honorific prefix | `honorificPrefix` | string | Base |
| Honorific suffix | `honorificSuffix` | string | Base |
| Primary email | `email` | string | Base |
| Title | `title` | string | Base |
| Display name | `displayName` | string | Base |
| Nickname | `nickName` | string | Base |
| Profile Url | `profileUrl` | string | Base |
| Secondary email | `secondEmail` | string | Base |
| Mobile phone | `mobilePhone` | string | Base |
| Primary phone | `primaryPhone` | string | Base |
| Street address | `streetAddress` | string | Base |
| City | `city` | string | Base |
| State | `state` | string | Base |
| Zip code | `zipCode` | string | Base |
| Country code | `countryCode` | string | Base |
| Postal Address | `postalAddress` | string | Base |
| Preferred language | `preferredLanguage` | string | Base |
| Locale | `locale` | string | Base |
| Time zone | `timezone` | string | Base |
| User type | `userType` | string | Base |
| Employee number | `employeeNumber` | string | Base |
| Cost center | `costCenter` | string | Base |
| Organization | `organization` | string | Base |
| Division | `division` | string | Base |
| Department | `department` | string | Base |
| ManagerId | `managerId` | string | Base |
| Manager | `manager` | string | Base |

---

## Custom Attributes (Project-Specific)

These attributes were **added manually** during this IAM lab project.

| Display Name | Variable Name | Data Type | Attribute Type | Example Value |
|---|---|---|---|---|
| Working hours | `workingHours` | string | Custom | `9 am - 6 pm` |
| Employee ID | `employeeId` | string | Custom | `EMP-001` |

---

## Sample User Profile Data

Below is an example of how a populated user profile looks in production:

```json
{
  "login": "aliwaqar@cyber.com",
  "firstName": "Ali",
  "lastName": "Waqar",
  "email": "aliwaqar@cyber.com",
  "department": "Engineering",
  "workingHours": "9 am - 6 pm",
  "employeeId": "EMP-001",
  "managerId": "",
  "manager": "",
  "userType": "User",
  "status": "PROVISIONED"
}
```

---

## Notes on Custom Attribute Design

- **Naming convention:** camelCase for variable names (e.g., `workingHours`, `employeeId`)
- **Data type:** `string` used for flexibility; for structured data, consider `array` or `object` types in advanced schemas
- **Attribute type:** `Custom` attributes are project-specific; `Base` attributes are Okta-native
- **Extensibility:** Additional custom attributes can be added for ABAC (Attribute-Based Access Control) use cases such as `clearanceLevel`, `contractType`, `region`, etc.

---

## ABAC Use Case Example

Custom attributes can be used to drive access decisions via Okta Expression Language:

```
// Grant access only during working hours
user.workingHours == "9 am - 6 pm" AND user.department == "Engineering"
```

---

*Schema captured from Okta Integrator Free Plan — Version 2026.04.2 E*

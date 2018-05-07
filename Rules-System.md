The API contains a sub system designed to make it easier to  apply consistent api-wide rules for accessing end points.  The core concept behind the rules system is to define rules for each Model and allow/deny CRUD operations.

The rules are applied in a variety of circumstances:
- Allow/Deny Access to an Endpoint entirely
- Enforce filter rules when an end point is loaded or **side loaded**
- Apply rules in Create/Read/Update/Delete actions


Rule Types and they they are applied:
### Deny Rule
Operate in Controllers to enforce broad deny conditions

### Filter Rule
Operation on the SearchHelper using syntax very similar to Query params filters

### Query Rule
Operate on QueryBuilder to enforce more complicated PHQL based rules


### API Rule Support
Event | Deny | Filter | Query
--- | --- | --- | ---
GET | Y | Y | Y
Side Loading | - | Y | Y
POST | - | N/A | N/A
Delete | - | - | -
PUT/PATCH | - | - | -



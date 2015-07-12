# Example Calls
What follows are several example calls to the API.  Each example should be matched by an example call in the demo project.

The examples will work on a fictional end point USERS and demonstrated in the siste app.

## GET

### /
This URL will show a sort of sitemap for the API.  It describes all routes and VERBS supported by the api.

Notice that the API supports versioning, all subsequent examples will use a default "v1" incorporated into the URL but this is arbitrary and defined by YOU the developer.

### /v1/users
Show all available records stored in the API

### /v1/users/1
Show only the user record with an ID of 1.

### /v1/users?limit=5
Show the first 5 user records.
**(Aliases: per_page, perPage)**

### /v1/users/?limit=5&offset=2
Show the 2nd 5 user records.  
**(Aliases: page)**

### /v1/users/??sort=last_name
Sort the resulting records by any value known to that table or tables related by a hasOne relationship.  Default is to sort in descending order.  To sort in ascending order, prefix the field name with a dash. ie. /v1/users/??sort=-last_name
**(Aliases: sort_field, sortField)**

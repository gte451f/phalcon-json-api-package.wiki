# Working with related tables

Often times, your API will need to display related records based on underlying Phalcon relationships.  In these cases, the API is built to optionally "sideload" this data depending on how the API is configured or what the client requests.

The API leverages Phalcon's ORM to determine what data should be side loaded or not.  Consider the following example from the Demo app.

```
<?php
namespace PhalconRest\Models;

class Users extends \PhalconRest\API\BaseModel
{
    ...
    public function initialize()
    {
        parent::initialize();

        $this->hasMany("id", "PhalconRest\Models\Addresses", "user_id", array(
            'alias' => 'Addresses'
        ));
    }
}
```

One mode, Users has a one-to-many relationship with addresses based on the user_id foreign key.  This relationship can be used to side load a given users related addresses.  You as the developer can the API to always side related data requests or leave it up to the client application.

### Force side loading
To for an end point to always or never side load records from a particular relationship, configure your Entity's searchHelper in a special hook called configureSearchHelper.

```
<?php
namespace PhalconRest\Entities;

class UserEntity extends \PhalconRest\API\Entity
{

    /**
     * side load addresses by default
     */
    public function configureSearchHelper()
    {
        $this->searchHelper->entityWith = 'addresses';
    }
}
```

### Parent tables

In some cases you may create a particular kind of hasOne relationship between two tables.  This type of relationship is characterized by one table being the "parent" and another table being a child.  The child record only exists if a parent record already exists and could be thought of as an extension on the parent record.  Suppose your database schema has a table for users (acting as a parent) along with child tables such as customers, suppliers and employees.  Each table represents a particular kind of user and would have a hasOne relationship pointing from the child table back up to the parent.

The API supports additional CRUD behavior to work with this type of relationship in mind.  Enhancements include:

- Merge parent table columns into the child end point as if these fields are part of the child end point.
- Save a merged object to the API and the server will cascade a save operation to the parent model before attempting to save the child record.

Consider the following model example:

```
<?php
namespace PhalconRest\Models;

class Customers extends \PhalconRest\API\BaseModel
{
    ...

    /**
     * this model's parent model name
     *
     * @var string
     */
    public static $parentModel = 'Users';

    public function initialize()
    {
        parent::initialize();

        $this->hasOne("user_id", "PhalconRest\Models\Users", "id", array(
            'alias' => 'Users'
        ));

        ....
    }
}
```

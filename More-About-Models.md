The API's concept of a model maps directly to a table and is concerned with your application's data.  It is still a [Phalcon Model](https://docs.phalconphp.com/en/latest/reference/models.html) as has all the attributes and features they contain.  Things like validation, relationships and CRUD events should be referenced on the Phalcon site.


### Show/Hide Fields on endpoints
Use the model to show or hide fields (even when sideloading).  The basic approach the API takes is to build a list of all available fields in the model and remove anything explicitly blocked.

A hook is provided where you may specify a list of fields to block statically or dynamically.  Here is an example of hiding a specific field
```php
    /**
     * hide user_id in favor of parent id
     *
     * {@inheritDoc}
     *
     * @see \PhalconRest\API\BaseModel::loadBlockColumns()
     */
    public function loadBlockColumns()
    {
        $this->setBlockColumns([
            'user_id'
        ]);
    }
```
## Overview 

This page explains how to set up classes to populate linked child objects. 

## Linking SQL queries to PHP object property values

In a case similar to 

```text
+-+- Parent
  |
  +--- id
  +--- name
  +-+- child_id --> Child(id)
    |
    +--- id
    +--- first_name
    +--- last_name
```

**Parent table**

```text
  id    |  name       |  child_id 
--------+-------------+--------------
  1     |  'foo'      |  12
  2     |  'bar'      |  14
--------+-------------+--------------
```

Child table

```text
  id    |  first_name    |  last_name 
--------+----------------+--------------
  12    |  'Joe'         |  'Smith'
  14    |  'Becky'       |  'Jones'
--------+----------------+--------------
```

First, define a query or procedure that retrieves both parent and child data in one flattened record.

```mysql
SELECT 
    p.name,
    c.first_name as c_first_name,
    c.last_name as c_last_name,
    p.child_id
FROM parent p 
INNER JOIN child c on p.child_id = c.id
WHERE p.id = @parent_id;
```

Create the parent class, derived from `SerializedContent`.

```php
class Parent extends SerializedContent
{
    public StringTextField $name;
    public Child $child;

    protected static string $table_name = 'parent';

    public function __construct(?int id=null)
    {
        parent::__construct($id);
        $this->name = new StringTextField('Name', 'nameKey', true, '', 50);
        $this->child = (new Child())
            ->setRecordsetPrefix(['c_', 'child_']);
    }

    protected function formatRecordSelectPreparedStmt(): array
    {
        // where this query is something analogous to the SQL above, returning flattened data of joined parent and child records
        return ['CALL parentRecordSelect(?)', 'i', $this->id->value];
    } 
}
```

Now the `read()` method of `Parent` will fill the values of the properties of `$child` so long as the fields returned by the SQL match the property names of the `$child` object.

```php
$p = (new Parent())->setRecordId(2);
$p->read();
print ($p->id->value);                   /* 2       */
print ($p->name->value);                 /* "bar"   */
print ($p->child->id->value);            /* 14      */
print ($p->child->first_name->value);    /* "Becky" */
```

### SerializedContentUtils::setRecordsetPrefix()

In the example above, these things hook up with:

(SQL) `SELECT c.first_name as c_first_name` => (PHP) `Child::$first_name` plus `Child::setRecordsetPrefix('c_')` 

`SerializedContent` classes have a $id property of type `IntegerInput`. A prefix of `'child_'` plus the property name `$id` will cause `child_id` from the recordset row to be assigned to the child `$id` property.

(SQL) `SELECT p.child_id` => (PHP) `Child::setRecordsetPrefix('child_')` 

### RequestInput::setColumnName()

The `$column_name` property of `RequestInput` objects can be used to override the property name. 

If the child's "first name" property was defined like this:

```php
$this->first_name = (new StringInput('First name', 'cFName', true, '', 50))
                        ->setColumnName('fname');
```

The values from recordset fields named `c_fname` would be assigned to `$parent->child->first_name->value`.

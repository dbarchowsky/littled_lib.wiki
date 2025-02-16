## Overview 

E.g. `Contact` > `Address`

Simple foreign key link between parent and child record. 

## Sample database structure

```mermaid
classDiagram
  class contact {
    INT PK id
    INT FK address_id
    VARCHAR organization
    ...
  }
  class address {
    INT PK id
    VARCHAR first_name
    VARCHAR last_name
    ...
  }
  contact -- address : contact(address_id) -> address(id)
```

## littled_lib content objects

Both the parent and child are `SerializedContent` types. The parent will often be `SectionContent`, which is derived from SerializedContent. 

The parent will contain a property representing the child object.

```php
class Contact
{
    public Address $address;
```

The name of the field in the parent record that links to the child record is configured in the parent object's constructor.

Also, rename the key of the primary key property of the child record to avoid clashes with the primary key property of the parent.

```php
class Contact
{
    public function __construct()
    {
        $this->address = (new Address())->setRecordsetPrefix('address_');
        $this->address->id->setKey('addrId');
```

With that, any calls to `$contact->save()` or `$contact->read()` or `$contact->collectRequestData()` will automatically loop in the address id, assuming that the table structure in the database is like the following. Other properties of the address object will also be assigned values if corresponding fields are found in the recordset.

`setRecordsetPrefix()` maps fields returned from a query with property values of child objects. 

So, for example, if a query returns a field `address_first_name`, the values of the field will be mapped to `$contact->address->first_name->value` by virtue of the fact that the `$address` property has `'address_'` as its recordset prefix and a property named `$first_name`.

Recordset field `$row->address_first_name` maps to => recordset_prefix `'address_'` + property name `$first_name`.

N.B., when an object has been assigned a recordset prefix, do not change the column name of its primary key with `->setColumnName()`. Doing so  will interfere with the PK field mapping. 

## Pointers to child content properties

If the parent class contains properties that are pointers to fields of the child record, the names of the parent and child properties must correspond for data retrieval methods to work correctly.

For example 

```mermaid
classDiagram
  class ContactHistory {
    PrimaryKeyInput $id
    ForeignKeyInput $primary_id
    ForeignKeyInput $link_id
    StringTextField $date
    StringTextField $notes
    ClassEvent $event_obj
    StringTextField $event
    IntegerTextField $slot --> ContactEvent
 }
  class ContactEvent {
    PrimaryKeyInput $id
    StringTextInput $event
    IntegerTextInput $slot
}
ContactHistory -- ContactEvent : $event_obj
ContactHistory .. ContactEvent : $event (pointer)
ContactHistory .. ContactEvent : $slot (pointer)
```

`ContactEvent` has a `RequestInput` property named `$event` that maps to a column in its table. Therefore, any pointer to that property in `ContactHistory` must also be named `$event`. In this case, that in turn requires that the `ContactEvent` property of `ContactHistory` must be named something else, e.g. `$event_obj`.
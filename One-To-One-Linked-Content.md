E.g. `Contact` > `Address`

Simple foreign key link between parent and child record. 

Both the parent and child are `SerializedContent` types. The parent will often be `SectionContent`, which is derived from SerializedContent. 

The parent will contain a property representing the child object.

```php
class Contact
{
    public Address $address;
```php

The name of the field in the parent record that links to the child record is configured in the parent object's constructor.

```php
class Contact
{
    public function __construct()
    {
        $this->address = new Address();
        $this->address->id
            ->setKey('addressId')
            ->setColumnName('address_id');
```

With that, any calls to `$contact->save()` or `$contact->read()` or `$contact->collectRequestData()` will automatically loop in the address id, assuming that the table structure in the database is like the following.

| `contact` | 
|---------| 
| `id`      |
| `address_id` --> `address(id)` |
| `company` |
| etc...  |

| `address` |
|---------|
| `id`      |
| `first_name` |
| `last_name`  |
| etc...     |

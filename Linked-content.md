## Types

### [One to one linked content](#one-to-one-linked-content)

A one-to-one relationship between two tables where one is the parent to a single child record, e.g. `contact` > `address`.

### [One to many linked content](#one-to-many-linked-content)

A one-to-many relationship between two tables where the parent links to a series of child records, e.g. `article` > `keywords`.

## Using linked content

See [Linked Content](https://github.com/dbarchowsky/littled-cms/wiki/Linked-Content-(foreign-keys)) on the `littled-cms` wiki. 

(Consider moving the content of that page here, at least the overview and relationship between `LinkedContent` and `SerializedContent`).

## Structure

`Littled\PageContent\Serialized\LinkedContent`

Extends [`Littled\PageContent\Serialized\SerializedContentIO`](Record-classes#SerializedContentIO) to store and retrieve content linked in a one-to-many relationship.

**Properties**

| type | property | purpose |
| --- | --- | --- |
| IntegerInput | `$primary_id` | Record id of the parent record |
| ForeignKeyInput | `$link_id` | Record id of a single linked record |
| array | `$listings_data` | Recordset containing data for all linked records to be used in front-end templates |

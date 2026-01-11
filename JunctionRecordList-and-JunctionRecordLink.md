## Overview

### Example

```mermaid
erDiagram
    link_table ||--o{ table_one : id
    link_table ||--o{ table_two : id
    table_one {
        PK_int id
    }
    table_two {
        PK_int id
    }
    link_table {
        FK_int table_one_id
        FK_int table_two_id
        varchar(50) other_data
    }
```

### Without any extra data

E.g. `Contact` > `ContactType`

There can be multiple contact types, but there won't be duplicate links between the two tables. 

And in the link table there are only two foreign keys, e.g. `contact_id` and `type_id`.

In this case the parent object has a `LinkedContent` property that holds an array of integer values in its `$link_id` property.

`ContactType` 
| contact_id > contact(id) | type_id > type(id) |
|------------|---------|
| 1          | 13      |
| 1          | 16      |

### With extra data associated with the link

E.g. `Contact` > `ContactHistoryLinks` > `ContactHistory[]` > `ContactEvent`

The same event can be linked to the parent record multiple times. `ContactHistory` contains a date field indicating when the status was updated. So a contact can change from "emailed" to "on hiatus" to "made purchase" and back to "on hiatus". 

## Database structure

| `contact` | 
|-----------| 
| `id`      | 
| etc...    | 

| `contact_history` | 
|-------------------|
| `id` (optional)   |
| `contact_id` --> `contact(id)` |
| `event_id` --> `contact_event(id)` |
| `date` |
| `notes` |

| `contact_event` |
|-----------------|
| `id`            |
| `name`          |

```mysql
SELECT 
    c.name AS `contact`,
    e.event,
    h.date,
    h.notes,
    h.contact_id,
    h.event_id
FROM contact_history h 
INNER JOIN contact c ON h.contact_id = c.id
INNER JOIN contact_event e ON h.event_id = e.id;
```

| contact | event| date | notes | contact_id | event_id |
|---------|------|------|-------|------------|----------|
| Damien Barch | "emailed" | 2024-01-03| "Send proposal" | 1 | 8 |
| Damien Barch | "received response" | 2024-01-13 | "Received rude email telling me to go to hell" | 1 | 9|
| Damien Barch | "suspended" | 2024-01-14 | "I never want to work with them again!" | 1 | 13|
| Damien Barch | "received response" | 2024-01-21 | "Said they were sorry." | 1 | 9| 
| Damien Barch | "reactivated" | 2024-01-22 | | 1 | 16 |

### Naming

In the `LinkedContent` derived class, the `$link_id` property holds the record id value of the linked record. 

`ForeignKeyInput::setColumnName()` defines the column name for this field in the link table. 

```php
    public function __construct()
    {
        /* ... */
        $this->link_id->setColumnName('b_id'); // <-- table a_b_link's column holding the linked record id is named "b_id"
```

The `LinkedContent` derived class will also contain an property for the object corresponding to the linked record. 

In stored procedures used to retrieve listings linked to the parent record, child records will use aliases with a prefix matching the prefix of the link id column.

```php
    public function __construct()
    {
        /* ... */
        $this->my_link = (new MyLink())
            ->setRecordsetPrefix('b_');
```

## PHP classes

Primary content class (`SectionContent`). This is the top-level parent record. It will have `SerializedContent` properties as one-to-one links to child records, or `OneToManyContentLink` properties as one-to-many links to child records.

### Top-level parent record

```php
class Contact extends SectionContent
{
    public ContactHistoryLinks $history;
    
    protected static string $table_name = 'contact';
    protected static int $contact_type_id = self::CONTENT_TYPE_ID;

    public function __construct()
    {
        $this->history = new ContactHistoryLinks();
```

#### Assigning values

Assigning a record id value to the parent content class will also assign that value to the linked content class's primary id property.

```php
$content->setRecordId(20);
var_dump($content->linked->primary_id->value); /* value: 20 */
```

Assign linked record ids to the linked content class with `LinkedContent->setLinkId()`.

```php
$content->linked->setLinkId(20);
$content->linked->setLinkId([4, 8, 23, 16])
```

### Junction record links

Junction links are managed by `JunctionRecordLink`. This manages the array of child records.

A stored procedure should be defined to retrieve the list of records linked to the parent record. 

The class should implement its own version of the `::formatRecordSelectPreparedStmt()` routine that calls the stored procedure. 

```php 
class ContactHistoryTypes extends JunctionRecordList
{
    /** @var ContactType[] */
    protected array $records = [];
    /* Declare this in the derived class so it can maintain a value independent from the parent class */
    protected static string $content_class;

    public function __construct()
    {
        parent::__construct();

        /* 
         * Override the type of object loaded into the $records property.
         * If nothing is specified here, the default value of self::$content_class will be used.
         */
        $this->types_lut['records'] = ContactTypeLink::class;

        /*
         * Configure the foreign key properties.
         */
        $this->parent_id 
            ->setLabel('Contact id')
            ->setColumnName('contact_id');

        /* Indicate if records can share primary and link record ids */
        $this->setAllowDuplicates();

        /* Call this at runtime instead of assigning it directly. */
        static::getContentClass();
    }

    /* [snip...] */

    protected function formatRecordSelectQuery(): array
    {
        /*
         * Override JunctionRecordLink's default SQL SELECT statement with procedure, if desired 
         */
        return ['CALL contactTypeListingsSelect(?)', 'ii', $this->getParentId(), $this->getLinkedId()];
    }
```

### Linked content

The individual links of a one-to-many relationship are managed with `LinkedContent` objects. This stores the parent and child record ids along with any data associated specifically with the link, e.g. time the link was created, or notes about the link.  

```php
class ContactTypeLink extends JunctionRecordLink
{
    public ContactType           $type;
    public StringTextField       $date;
    public StringTextField       $notes;

    protected static string $table_name = 'contact_type_link';

    public function __construct()
    {
        /*
         * JunctionRecordLink calls $this->id->setIsDatabaseField(false) to take that property out of 
         * equation when retrieving records.
         */ 
        parent::__construct();

        $this->parent_id
            ->setLabel('Contact id')
            ->setColumnName('contact_id');

        $this->type = (new ContactType())->shareConnection($this);
        $this->type->id
            ->setAsNotRequired()
            ->setKey('ctId')
            ->setColumnName('type_id');

        /*
         * The RequestInput properties of this object are excluded when collecting request data.
         */
        $this->type->setAsNotRequired();

        /*
         * Point the link_id property at the child record object.
         */
        $this->link_id = &$this->type->id;

        /*
         * Set up request data collection for any additional columns in the link table.
         */
        $this->notes = new StringTextField('Notes', 'chNotes', false, '', 100);

        /*
         * Additional pointers to the child record can be added for convenience.
         */
        $this->date = &$this->type->date;
```

#### Linked content without primary keys

Disable the inherited `$id` property.

```php
    public function __construct()
    {
        $this->id->setAsNotRequired()->setIsDatabaseField(false);
```

### Bottom-level child

The bottom-level child record is `SerializedContent` which automatically assumes a primary key record id property along with the other fields in the child record.

```php 
class ContactType extends SerializedContent
{
    protected static string $table_name = 'contact_event';
    protected static int $content_type_id = 35; /* < Corresponding site_section.id value from the database. */
```

## Employing in CMS

See [Linked Content (foreign keys)](https://github.com/dbarchowsky/littled-cms/wiki/Linked-Content-(foreign-keys)) on the littled-cms wiki.

## Working example

```mermaid
---
title: Example of JunctionRecordList class relationships
---
classDiagram
    SerializedContentIO <|-- SerializedContent
    SerializedContent <|-- SiteSection
    SerializedContent : PrimaryKeyInput $id
    SiteSection <|-- Contact
    SiteSection : ContentProperties $content_properties
    class Contact {
        ContactTypeLinks $types
        mixed ...OtherDatabaseProperties
    }
    Contact --> ContactTypeLinks
    SerializedContentIO <|-- SerializedRecordList
    SerializedRecordList <|-- ManyToManyLinkedContent
    SerializedRecordList : array $records
    ManyToManyLinkedContent <|--ContactTypeLinks
    ManyToManyLinkedContent : array $records
    ManyToManyLinkedContent : static string $content_class
    class ContactTypeLinks {
        ContactTypeLink[] $records
        static string $content_class='ContactTypeLink'
    }
    ContactTypeLinks --> ContactTypeLink
    SerializedContent <|-- LinkedContent
    LinkedContent <|-- ManyToManySerializedRecordLink
    ManyToManySerializedRecordLink <|-- ContactTypeLink
    ManyToManySerializedRecordLink : ForeignKeyInput $primary_id
    ManyToManySerializedRecordLink : ForeignKeyInput $link_id
    class ContactTypeLink {
        ContactType $type
        StringTextField $notes
        setLinkedPointer()
    }    
    ContactTypeLink --> ContactType
    SerializedContent <|-- ContactType
    class ContactType {
        StringTextField $name
        IntegerTextField $slot
    }
```
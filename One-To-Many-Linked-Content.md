## Overview 

There is a top-level parent with a series of child records linked to it. 

The parent record doesn't contain any fields or properties that link it to individual records.

The child records contain have a primary key and a foreign key that links them to the parent record in addition to whatever extra data they hold.

## Top-level parent

Top-level parent class inherits from `SerializedContent`. 

The top-level parent has a property derived from `OneToManyLinkedContent` that manages all the records linked to the parent record. 

E.g. A contact with a list of categories, or a content record with links to a series of keywords.

## OneToManyLinkedContent

This class doesn't stand in for any database object itself. It only maintains the list of linked records. 

The `OneToManyLinkedContent` class has a `$records` property storing a list of the records linked to the parent record. 

Each of the items in the `$records` list is derived from `OneToManySerializedRecordLink`. 

### Derived class configuration 

```php
class PaymentTransactionLinks extends OneToManyRecordList
{
    /** @var PaymentTransaction[] */
    public array $records;
    /* Declare in derived class to allow it to maintain a value independent of the parent class */
    protected static string $content_class;

    public function __construct()
    {
        parent::__construct();
        
        /* configure link to parent record */
        $this->parent_id
            ->setLabel('Sale id')          /* label to display on frontend */
            ->setColumnName('sale_id');    /* name of column storing this value in database */

        /*
         * Configure any additional fields for this record type here...
         */

        /* Set this value at runtime */
        static::getContentClass();
    }

    /**
     * @inheritDoc
     */
    public static function getContentClass(): string
    {
        static::$content_class ??= PaymentTransaction::class;
        return parent::getContentClass();
    }

    /**
     * @inheritdoc
     * Identify the object type stored in the $records property for code completion purposes
     * @return PaymentTransaction|PaymentTransaction[]
     */
    public function items(?int $index = null): PaymentTransaction|array
    {
        return parent::items($index);
    }
}
```

## OneToManySerializedRecordLink

Derived from `\Littled\PageContent\Serialized\LinkedContent` which in turn inherits from `\Littled\PageContent\SerializedContent`. 

The class defines the following properties: 

* `PrimaryKeyInput $id` 
* `ForeignKeyInput $parent_id`

Content classes that inherit from this type will add any properties representing additional database fields and define a `$table_name` property value. 

Inherited classes will implement the abstract method `setLinkedPointer()` which points `OneToManySerializedRecordLink::$link` to the content property of the inherited class.

### Derived class configuration 

```php
class PaymentTransaction extends OneToManySerializedRecordLink
{
    /* [... data properties specific to this object] */

    public function __construct()
    {
        parent::__construct();

        /* this object gets its own key for its id because each linked record in the list has its own unique id */
        $this->id->setKey('ptId');

        /* Set the frontend display label and the name of database column that links to the parent record */
        $this->parent_id
            ->setLabel('Sale')
            ->setColumnName('sale_id');

        /* for convenience, set point to plain-english property that links to the parent record */
        $this->sale_id = &$this->parent_id;

        /* [... configure other database properties specific to this object] */
    }
```

## Working example

```mermaid
---
title: Example of OneToManyLinkedContent class relationships
---
classDiagram
    SerializedContentIO <|-- SerializedContent
    SerializedContent <|-- SiteSection
    SerializedContent : PrimaryKeyInput $id
    SiteSection <|-- Sales
    SiteSection : ContentProperties $content_properties
    class Sales {
        PaymentTransactionLinks $transaction
        mixed ...OtherDatabaseProperties
    }
    Sales --> PaymentTransactionLinks
    SerializedContentIO <|-- SerializedRecordList
    SerializedRecordList <|-- OneToManyLinkedContent
    class SerializedRecordList {
        ForeignKeyInput $parent_id
        array $records
        static string $content_class
    }
    OneToManyLinkedContent <|-- PaymentTransactionLinks
    class PaymentTransactionLinks {
        PaymentTransaction[] $records
        static string $content_class='PaymentTransaction'
    }
    PaymentTransactionLinks --> PaymentTransaction
    OneToManyLinkedContent : array $records
    SerializedContent <|-- LinkedContent
    LinkedContent <|-- OneToManySerializedRecordLink
    class OneToManySerializedRecordLink {
        PrimaryKeyInput $id
        ForeignKeyInput $parent_id
        SerializedContent $link
    }
    OneToManySerializedRecordLink <|-- PaymentTransaction
    class PaymentTransaction {
        ForeignKeyInput $sale_id
        mixed ...OtherDatabaseProperties
    }
```
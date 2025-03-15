## Overview 

There is a top-level parent with a series of child records linked to it. 

The parent record doesn't contain any fields or properties that link it to individual records.

The child records contain have a primary key and a foreign key that links them to the parent record in addition to whatever extra data they hold.

## Top-level parent

Top-level parent class inherits from `SerializedContent`. 

The top-level parent has a property derived from `OneToManyLinkedContent` that manages all the records linked to the parent record. 

E.g. A contact with a list of categories, or a content record with links to a series of keywords.

## OneToManyLinkedContent

The `OneToManyLinkedContent` class has a `$records` property storing a list of the records linked to the parent record. 

Each of the items in the `$records` list is derived from `OneToManySerializedRecordLink`. 

### Derived class configuration 

```php
class PaymentTransactionLinks extends OneToManyLinkedContent
{
    /* configure the type of object stored in the $records property */
    protected static string $content_class = PaymentTransaction::class;

    public function __construct()
    {
        parent::__construct();
        
        /* configure link to parent record */
        $this->parent_id
            ->setLabel('Sale id')          /* label to display on frontend */
            ->setColumnName('sale_id');    /* name of column storing this value in database */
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

## Bottom-level child content record

That bottom-level child record is represented by a class derived from `SerializedContent` or `SectionContent`.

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
# Data

## `SerializedContent`

Routines for fetching and committing database records.

## `ContentProperties`

Properties of different content types, e.g. content type id, table name, routes, and templates.

## `SectionContent`

Extends [SerializedContent](#SerializedContent) by adding properties of the serialized content.

### Properties

- [ContentProperties](#ContentProperties) `$content_properties` - Properties of the content being retrieved and committed.

# Page Content

## `PageContent`

Handles requests for page content. 

- Processes client requests. 
- Fetches record data.
- Stores listings filters.
- Fills templates with record data.

### Properties

- [SectionContent](#SectionContent) `$content` - Page content stored in a database.
- [ContentFilters](#ContentFilters) `$filters` - Filters applied to listings records.

# Filters

## `FilterCollection

Collection of core filters used for navigation.

### Properties

- `BooleanContentFilter $display_listings` - Flag determining if listings data is retrieved by default or not.
- `IntegerContentFilter $listings_length` - The number of records displayed on each page of a set of listings pages.
- `StringContentFilter $next` - Token indicating what operation to take after committing changes to a record.
- `int $next_record_id` - Record id of the record immediately after the current record in a set of filtered listings.
- `IntegerContentFilter $page` - Current page number of the page being viewed in a set of listings pages. 
- `int $page_count` - Number of pages in a set of listings pages.
- `int $previous_record_id` - Record id of the record immediately before the current record in a set of filtered listings.
- `int $record_count` - Total number number of records in a set of filtered listings pages.

## ContentFilters

Extends [FilterCollection](#FilterCollection) to add properties that provide information about the content being retrieved for listings data. 

### Properties

- [ContentProperties](#ContentProperties) `$content_properties` - Properties of the type of content being managed with this set of filters.
- `static int $content_type_id` - Numeric id of the content type being managed with this set of filters.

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

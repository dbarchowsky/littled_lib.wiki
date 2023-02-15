Page content should be thought of being in either listings format or single record format. 

The `$filters` property is used to retrieve records for listings pages.

The `$content` property is for retrieving and committing records for single record pages.

# PageContent

Handles requests for page content. 

- Processes client requests. 
- Fetches record data.
- Stores listings filters.
- Fills templates with record data.

**Properties** 

- [SectionContent](Record-classes#SectionContent) `$content` - Page content stored in a database.
- [ContentFilters](Filters-classes#ContentFilters) `$filters` - Filters applied to listings records.

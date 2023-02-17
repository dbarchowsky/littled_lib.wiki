# SerializedContent

Routines for fetching and committing database records.

**Properties**

| type | property | purpose |
| --- | --- | --- |
| static int | `$content_type_id` | Numeric identifier of the record's content type |
| static string | `$table_name` | Name of the table in the database that stores records for this content type |
| IntegerInput | `$id` | Numeric identifier of a requested record | 

# ContentProperties

Properties of different content types, e.g. content type id, table name, routes, and templates.

**Properties**

| type | property | purpose |
| --- | --- | --- |
| ImageProperties[] | `$image_properties` | (Proposed) List of properties of all image sizes associated with the principal content type |
| StringTextField | `$name` | Plain English descriptor of the content type |
| IntegerSelect | `$parent_id` | Numeric identifier of the content type that is a parent of the principal content type |
| ContentRoutes[] | `$routes` | List of routes to pages displaying record data |
| ContentTemplate[] | `$templates` | List of templates used to render pages displaying record data |

# SectionContent

Extends [SerializedContent](#SerializedContent) by adding properties of the serialized content.

**Derived class setup**

| property | purpose |
| --- | --- |
| `ID_KEY` | Key to use to collect record id values from client request data |
| `$content_type_id` | Numeric identifier of the content type of this object |
| `$table_name` | Name of the database table that holds data for this object |

**Properties**

| type | property | purpose |
| --- | --- | --- |
| [ContentProperties](#ContentProperties) | `$content_properties` | Properties of the content being retrieved and committed. |

# KeywordSectionContent

Extends [SectionContent](#SectionContent) by adding keyword properties that standardize retrieving and committing keyword terms associated with a content record.

**Properties**

| type | property | function |
| --- | --- | --- |
| StringTextarea | `$keyword_input` | Collect keyword terms from request data |
| Keyword[] | `$keywords` | List of keywords linked to a record |
| string | `$keyword_cell_template` | Path to template used to display individual keyword terms on frontend pages |
| string | `$keyword_list_template` | Path to template used to display a list of all keyword terms on frontend pages |

# Album

Extends [KeywordSectionContent](#KeywordSectionContent) to add lists of images that together make up album content.
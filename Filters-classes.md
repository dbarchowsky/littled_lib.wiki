# FilterCollection

Collection of core filters used for navigation.

**Properties**

| type | property | purpose |
| --- | --- | -- |
| [BooleanContentFilter](Request-classes) | `$display_listings` | Flag determining if listings data is retrieved by default or not |
| [IntegerContentFilter](Request-classes) | `$listings_length` | The number of records displayed on each page of a set of listings pages |
| [StringContentFilter](Request-classes) | `$next`  |Token indicating what operation to take after committing changes to a record |
| `int` | `$next_record_id` | Record id of the record immediately after the current record in a set of filtered listings |
| [IntegerContentFilter](Request-classes) | `$page` | Current page number of the page being viewed in a set of listings pages |
| `int` | `$page_count` | Number of pages in a set of listings pages |
| `int` | `$previous_record_id` | Record id of the record immediately before the current record in a set of filtered listings |
| `int` | `$record_count` | Total number number of records in a set of filtered listings pages |

# ContentFilters

Extends [FilterCollection](#FilterCollection) to add properties that provide information about the content being retrieved for listings data. 

**Properties**

| type | property | purpose |
| --- | --- | -- |
| [ContentProperties](Record-classes#ContentProperties) | `$content_properties` | Properties of the type of content being managed with this set of filters |
| `static int` | `$content_type_id` | Numeric id of the content type being managed with this set of filters |
| `static int` | `$default_listings_length` | Default number of records to display on a single listings page |
| `static int` | `$cookie_key` | Key to use to store filter values in cookies |

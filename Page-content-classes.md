Page content should be thought of being in either listings format or single record format. 

The `$filters` property is used to retrieve records for listings pages.

The `$content` property is for retrieving and committing records for single record pages.

# PageContent

Handles requests for page content by retrieving data and using it to render content using content templates.

- Processes client requests. 
- Fetches record data.
- Stores listings filters.
- Fills templates with record data.

**Properties** 

| type | property | function |
| --- | --- | --- |
| [SectionContent](Record-classes#SectionContent) | `$content` | Page content stored in a database |
| [ContentFilters](Filters-classes#ContentFilters) | `$filters` | Filters applied to listings records |

# RoutedPageContent

Extends [PageContent](#PageContent) to add methods to register and load [[record classes|Record-classes]], [[filter classes|Filters-classes]], and [[routes|Route-classes]] for a specific content type.

**Properties** 

| type | property | function |
| --- | --- | --- |
| static string | `$content_class` | The name of the [SectionContent](Record-classes#SectionContent) record class to be associated with this page |
| static string | `$filters_class` | The name of the [ContentFilters](Filters-classes#ContentFilters) filters class to be associated with this page |
| static string | `$route_class` | The name of the [SectionNavigationRoutes](Route-classes#SectionNavigationRoutes) routes class to be associated with this page |
| static string | `$template_filename` | The filename of the template used to render the page content |
| [SectionNavigationRoutes](Route-classes#SectionNavigationRoutes) | `$routes` | Properties of all the routes available to this content type. Used to format links to those routes within page content |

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

| type | property | purpose |
| --- | --- | --- |
| [SectionContent](Record-classes#SectionContent) | `$content` | Page content stored in a database |
| [ContentFilters](Filters-classes#ContentFilters) | `$filters` | Filters applied to listings records |

# RoutedPageContent

Extends [PageContent](#PageContent) to add methods to register and load [[record classes|Record-classes]], [[filter classes|Filters-classes]], and [[routes|Route-classes]] for a specific content type.

**Properties** 

| type | property | purpose |
| --- | --- | --- |
| static string | `$content_class` | The name of the [SectionContent](Record-classes#SectionContent) record class to be associated with this page |
| static string | `$filters_class` | The name of the [ContentFilters](Filters-classes#ContentFilters) filters class to be associated with this page |
| static string | `$route_class` | The name of the [SectionNavigationRoutes](Route-classes#SectionNavigationRoutes) routes class to be associated with this page |
| static string | `$template_filename` | The filename of the template used to render the page content |
| [SectionNavigationRoutes](Route-classes#SectionNavigationRoutes) | `$routes` | Properties of all the routes available to this content type. Used to format links to those routes within page content |

# APIRoute

Extends [PageContent](#PageContent) to add a JSONRecordResponse property used to convert the page content from the content normally sent as an HTML response to content sent as JSON. 

**Properties** 

| type | property | purpose |
| --- | --- | --- |
| static string | `$controller_class` | The name of the [ContentController](Controller-classes#ContentController) class to use as the content controller.
| JSONRecordResponse | `$json` | Send page content as JSON response |
| [ContentProperties](Content-classes$ContentProperties) | `getContentProperties()` | Abstract method returning content properties for the content type being manipulated |
| `static string` | `$base_route` | Base component of the this API route |

# APIListingsRoute

Extends [APIRoute](#APIRoute) to handle api requests for pages containing content derived from multiple records.

**Properties**

| type | property | purpose |
| --- | --- | --- |
| [ContentFilters](Filters-classes#ContentFilters) | `$filters` | Filters used to retrieve listings data |

**Derived classes configuration**

| property | type| purpose |
| --- | --- | --- |
| `$controller_class` | `static string` | Class name of the route's [ContentController](Routes-classes#ContentController) content controller class |
| `$base_route` | `static string` | Top-level component of this route |

# APIRecordRoute

Extends [APIRoute](#APIRoute) to handle api requests for pages containing single record derived content.

**Properties**

| type | property | purpose |
| --- | --- | --- |
| [SectionContent](Content-classes$SectionContent) | `$content` | Record content used to fill out content templates |
| [ContentFilters](Filters-classes#ContentFilters) | `$filters` | Collect and persist filter values |

**Derived classes configuration**

| property | type| purpose |
| --- | --- | --- |
| `$controller_class` | `static string` | Class name of the route's [ContentController](Routes-classes#ContentController) content controller class |
| `$base_route` | `static string` | Top-level component of this route |


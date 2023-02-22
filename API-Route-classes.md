# APIRoute

Extends [PageContent](Page-content-classes#PageContent) to add a JSONRecordResponse property used to convert the page content from the content normally sent as an HTML response to content sent as JSON. 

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
| `$controller_class` | `static string` | Class name of the route's [ContentController](Controller-classes#ContentController) content controller class |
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
| `$controller_class` | `static string` | Class name of the route's [ContentController](Controller-classes#ContentController) content controller class |
| `$base_route` | `static string` | Top-level component of this route |
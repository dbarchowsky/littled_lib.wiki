# ContentRoute

Extends [SerializedContent](Record-classes#SerializedContent) to store and retrieve content route properties.

**Properties**

| type | property | purpose |
| --- | --- | --- |
| IntegerSelect | `$site_section_id` | Numeric identifier of a content type |
| StringTextField | `$operation` | Token representing the operation performed by the route |
| StringTextField | `$route` | Frontend content route, potentially containing placeholders for record ids |
| URLTextField | `$url` | API route used to update frontend content |

# SectionNavigationRoutes

Stores routes to listings, details and edit pages within a section of a site dedicated to a single content type.

**Properties**

| type | property | purpose |
| --- | --- | --- |
| `static string` | `$details_page_class` | | 
| `static string` | `$details_route` | | 
| `static string` | `$edit_page_class` | | 
| `static string` | `$listings_page_class` | | 
| `static string` | `$listings_route` | | 
| `static string` | `$template_dir` | | 

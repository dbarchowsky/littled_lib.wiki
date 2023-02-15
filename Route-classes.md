# ContentRoute

Extends [SerializedContent](Record-classes#SerializedContent) to store and retrieve content route properties.

**Properties**

| type | property | purpose |
| --- | --- | --- |
| IntegerSelect | `$site_section_id` | Numeric identifier of a content type |
| StringTextField | `$operation` | Token representing the operation performed by the route |
| StringTextField | `$route` | Frontend content route, potentially containing placeholders for record ids |
| URLTextField | `$url` | API route used to update frontend content |

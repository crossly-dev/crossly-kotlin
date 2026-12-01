# TemplatesApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createMeTemplate**](TemplatesApi.md#createMeTemplate) | **POST** /v1/me/templates | Create a template.
[**createMeTemplateApplyBulk**](TemplatesApi.md#createMeTemplateApplyBulk) | **POST** /v1/me/templates/{id}/apply-bulk | Apply a template to many listings.
[**createMeTemplateImport**](TemplatesApi.md#createMeTemplateImport) | **POST** /v1/me/templates/import | Bulk-create templates from an exported payload.
[**createMeTemplateRender**](TemplatesApi.md#createMeTemplateRender) | **POST** /v1/me/templates/{id}/render | Render a template&#39;s title + description against a context.
[**createMeTemplateShare**](TemplatesApi.md#createMeTemplateShare) | **POST** /v1/me/templates/{id}/share | Mint or return an existing share token for a template.
[**deleteMeTemplate**](TemplatesApi.md#deleteMeTemplate) | **DELETE** /v1/me/templates/{id} | Delete a template.
[**deleteMeTemplateShare**](TemplatesApi.md#deleteMeTemplateShare) | **DELETE** /v1/me/templates/{id}/share | Revoke a template share link.
[**getMeTemplate**](TemplatesApi.md#getMeTemplate) | **GET** /v1/me/templates/{id} | Fetch one template in full.
[**getMeTemplateSuggest**](TemplatesApi.md#getMeTemplateSuggest) | **GET** /v1/me/templates/suggest | The seller&#39;s default template for a category (no category: the default for all new listings).
[**getPublicTemplate**](TemplatesApi.md#getPublicTemplate) | **GET** /v1/public/templates/{token} | A shared template by its share token (public, no auth).
[**listMeTemplates**](TemplatesApi.md#listMeTemplates) | **GET** /v1/me/templates | List the seller&#39;s templates.
[**updateMeTemplate**](TemplatesApi.md#updateMeTemplate) | **PATCH** /v1/me/templates/{id} | Patch a template.


<a name="createMeTemplate"></a>
# **createMeTemplate**
> ListMeTemplatesItem createMeTemplate(createMeTemplateRequest)

Create a template.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
val createMeTemplateRequest : CreateMeTemplateRequest =  // CreateMeTemplateRequest | 
try {
    val result : ListMeTemplatesItem = apiInstance.createMeTemplate(createMeTemplateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#createMeTemplate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#createMeTemplate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMeTemplateRequest** | **CreateMeTemplateRequest**|  |

### Return type

**ListMeTemplatesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createMeTemplateApplyBulk"></a>
# **createMeTemplateApplyBulk**
> CreateMeTemplateApplyBulkResponse createMeTemplateApplyBulk(id, createMeTemplateApplyBulkRequest)

Apply a template to many listings.

Writes the template into each listing in &#x60;ids&#x60; (up to 500, the caller&#39;s own). &#x60;mode&#x60; fill_empty (the default) fills only the fields a listing has no value for; overwrite replaces every field the template fills. Title and description render against each listing ({brand}, {size}, …) and are pushed to the marketplaces the listing is live on through a bulk job (&#x60;bulkJobId&#x60;); the other fields land on the listing and go out with its next publish or sync. Returns { matched, updated, unchanged, bulkJobId }.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createMeTemplateApplyBulkRequest : CreateMeTemplateApplyBulkRequest =  // CreateMeTemplateApplyBulkRequest | 
try {
    val result : CreateMeTemplateApplyBulkResponse = apiInstance.createMeTemplateApplyBulk(id, createMeTemplateApplyBulkRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#createMeTemplateApplyBulk")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#createMeTemplateApplyBulk")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createMeTemplateApplyBulkRequest** | **CreateMeTemplateApplyBulkRequest**|  | [optional]

### Return type

**CreateMeTemplateApplyBulkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createMeTemplateImport"></a>
# **createMeTemplateImport**
> CreateMeTemplateImportResponse createMeTemplateImport()

Bulk-create templates from an exported payload.

Accepts one template object or an array of them. Entries that fail validation are SKIPPED rather than failing the batch — an import is usually someone else&#39;s export, and rejecting fifty good templates over one bad row helps nobody. The response reports how many landed, so a short count is visible rather than silent.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
try {
    val result : CreateMeTemplateImportResponse = apiInstance.createMeTemplateImport()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#createMeTemplateImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#createMeTemplateImport")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateMeTemplateImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createMeTemplateRender"></a>
# **createMeTemplateRender**
> CreateMeTemplateRenderResponse createMeTemplateRender(id, createMeTemplateRenderRequest)

Render a template&#39;s title + description against a context.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createMeTemplateRenderRequest : CreateMeTemplateRenderRequest =  // CreateMeTemplateRenderRequest | 
try {
    val result : CreateMeTemplateRenderResponse = apiInstance.createMeTemplateRender(id, createMeTemplateRenderRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#createMeTemplateRender")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#createMeTemplateRender")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createMeTemplateRenderRequest** | **CreateMeTemplateRenderRequest**|  | [optional]

### Return type

**CreateMeTemplateRenderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createMeTemplateShare"></a>
# **createMeTemplateShare**
> TokenObject createMeTemplateShare(id)

Mint or return an existing share token for a template.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : TokenObject = apiInstance.createMeTemplateShare(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#createMeTemplateShare")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#createMeTemplateShare")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**TokenObject**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteMeTemplate"></a>
# **deleteMeTemplate**
> OkResponse deleteMeTemplate(id)

Delete a template.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteMeTemplate(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#deleteMeTemplate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#deleteMeTemplate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteMeTemplateShare"></a>
# **deleteMeTemplateShare**
> SuccessResponse deleteMeTemplateShare(id)

Revoke a template share link.

Clears the share token, so the public link stops resolving. The template itself is untouched. Sharing again mints a NEW token — the old link is dead for good, which is the point of revoking.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : SuccessResponse = apiInstance.deleteMeTemplateShare(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#deleteMeTemplateShare")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#deleteMeTemplateShare")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**SuccessResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getMeTemplate"></a>
# **getMeTemplate**
> ListMeTemplatesItem getMeTemplate(id)

Fetch one template in full.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListMeTemplatesItem = apiInstance.getMeTemplate(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#getMeTemplate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#getMeTemplate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListMeTemplatesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getMeTemplateSuggest"></a>
# **getMeTemplateSuggest**
> GetMeTemplateSuggestResponse getMeTemplateSuggest()

The seller&#39;s default template for a category (no category: the default for all new listings).

Returns { template: null } rather than 404 when the seller has no default for that category — \&quot;no default\&quot; is a normal answer, not an error, and callers hydrate a form from it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
try {
    val result : GetMeTemplateSuggestResponse = apiInstance.getMeTemplateSuggest()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#getMeTemplateSuggest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#getMeTemplateSuggest")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetMeTemplateSuggestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPublicTemplate"></a>
# **getPublicTemplate**
> GetPublicTemplateResponse getPublicTemplate(token)

A shared template by its share token (public, no auth).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
val token : kotlin.String = token_example // kotlin.String | 
try {
    val result : GetPublicTemplateResponse = apiInstance.getPublicTemplate(token)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#getPublicTemplate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#getPublicTemplate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **kotlin.String**|  |

### Return type

**GetPublicTemplateResponse**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listMeTemplates"></a>
# **listMeTemplates**
> ListMeTemplatesResponse listMeTemplates(scope, category)

List the seller&#39;s templates.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
val scope : kotlin.String = scope_example // kotlin.String | 
val category : kotlin.String = category_example // kotlin.String | 
try {
    val result : ListMeTemplatesResponse = apiInstance.listMeTemplates(scope, category)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#listMeTemplates")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#listMeTemplates")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **kotlin.String**|  | [optional] [enum: description, listing]
 **category** | **kotlin.String**|  | [optional]

### Return type

**ListMeTemplatesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateMeTemplate"></a>
# **updateMeTemplate**
> ListMeTemplatesItem updateMeTemplate(id, createMeTemplateRequest)

Patch a template.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TemplatesApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createMeTemplateRequest : CreateMeTemplateRequest =  // CreateMeTemplateRequest | 
try {
    val result : ListMeTemplatesItem = apiInstance.updateMeTemplate(id, createMeTemplateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TemplatesApi#updateMeTemplate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TemplatesApi#updateMeTemplate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createMeTemplateRequest** | **CreateMeTemplateRequest**|  |

### Return type

**ListMeTemplatesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


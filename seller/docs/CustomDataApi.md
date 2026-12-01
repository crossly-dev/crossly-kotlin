# CustomDataApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createCustomChannel**](CustomDataApi.md#createCustomChannel) | **POST** /v1/custom-channels | Add a custom channel to the store: name, an optional chip colour (#rrggbb) and an optional URL template with {sku} / {listing_id} that pre-fills each listing’s link there.
[**createCustomField**](CustomDataApi.md#createCustomField) | **POST** /v1/custom-fields | Add a custom listing field to the store: key (lowercase, e.g. lot_number; fixed once made), label, type (text, number, select, date), the choices of a select, and whether the listings grid shows it.
[**deleteCustomChannel**](CustomDataApi.md#deleteCustomChannel) | **DELETE** /v1/custom-channels/{id} | Remove a custom channel. Listings’ live and ended rows on it go; sold rows stay as sale history.
[**deleteCustomField**](CustomDataApi.md#deleteCustomField) | **DELETE** /v1/custom-fields/{id} | Remove a custom field and every listing’s value of it.
[**getCustomChannel**](CustomDataApi.md#getCustomChannel) | **GET** /v1/custom-channels/{id} | Get one custom channel of the store.
[**getCustomField**](CustomDataApi.md#getCustomField) | **GET** /v1/custom-fields/{id} | Get one custom listing field of the store.
[**getListingCustomData**](CustomDataApi.md#getListingCustomData) | **GET** /v1/listings/{id}/custom-data | A listing&#39;s custom data: its status on each of its store&#39;s custom channels (null &#x3D; not on it) and its custom field values by key.
[**listCustomChannels**](CustomDataApi.md#listCustomChannels) | **GET** /v1/custom-channels | List the store&#39;s custom channels: marketplaces Crossly has no integration for (Amazon, a consignment shop) whose listing status the seller sets by hand. Each carries its &#x60;custom:&lt;id&gt;&#x60; platform key.
[**listCustomFields**](CustomDataApi.md#listCustomFields) | **GET** /v1/custom-fields | List the store&#39;s custom listing fields in form order: key (the &#x60;cf&#x60; filter and CSV column name), label, type (text, number, select, date), the choices of a select and whether the listings grid shows it.
[**updateCustomChannel**](CustomDataApi.md#updateCustomChannel) | **PATCH** /v1/custom-channels/{id} | Rename a custom channel or change its colour or URL template.
[**updateCustomField**](CustomDataApi.md#updateCustomField) | **PATCH** /v1/custom-fields/{id} | Change a custom field’s label, choices (a removed choice is cleared from listings), grid column or order.
[**updateListingCustomChannel**](CustomDataApi.md#updateListingCustomChannel) | **PUT** /v1/listings/{id}/custom-channels/{channelId} | Mark a listing listed, sold or ended on a custom channel, with its link and price there. The first sold records a manual sale of one unit, which ends the item on every other marketplace.
[**updateListingCustomField**](CustomDataApi.md#updateListingCustomField) | **PUT** /v1/listings/{id}/custom-fields | Set a listing&#39;s custom field values by key; null or an empty string clears one. Keys not sent are kept.


<a name="createCustomChannel"></a>
# **createCustomChannel**
> CustomChannelResponse createCustomChannel()

Add a custom channel to the store: name, an optional chip colour (#rrggbb) and an optional URL template with {sku} / {listing_id} that pre-fills each listing’s link there.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
try {
    val result : CustomChannelResponse = apiInstance.createCustomChannel()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#createCustomChannel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#createCustomChannel")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CustomChannelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createCustomField"></a>
# **createCustomField**
> CustomFieldResponse createCustomField()

Add a custom listing field to the store: key (lowercase, e.g. lot_number; fixed once made), label, type (text, number, select, date), the choices of a select, and whether the listings grid shows it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
try {
    val result : CustomFieldResponse = apiInstance.createCustomField()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#createCustomField")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#createCustomField")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CustomFieldResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteCustomChannel"></a>
# **deleteCustomChannel**
> DeleteCustomChannelResponse deleteCustomChannel(id)

Remove a custom channel. Listings’ live and ended rows on it go; sold rows stay as sale history.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : DeleteCustomChannelResponse = apiInstance.deleteCustomChannel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#deleteCustomChannel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#deleteCustomChannel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**DeleteCustomChannelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteCustomField"></a>
# **deleteCustomField**
> DeleteCustomFieldResponse deleteCustomField(id)

Remove a custom field and every listing’s value of it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : DeleteCustomFieldResponse = apiInstance.deleteCustomField(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#deleteCustomField")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#deleteCustomField")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**DeleteCustomFieldResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getCustomChannel"></a>
# **getCustomChannel**
> CustomChannelResponse getCustomChannel(id)

Get one custom channel of the store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CustomChannelResponse = apiInstance.getCustomChannel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#getCustomChannel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#getCustomChannel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CustomChannelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getCustomField"></a>
# **getCustomField**
> CustomFieldResponse getCustomField(id)

Get one custom listing field of the store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CustomFieldResponse = apiInstance.getCustomField(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#getCustomField")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#getCustomField")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CustomFieldResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingCustomData"></a>
# **getListingCustomData**
> GetListingCustomDataResponse getListingCustomData(id)

A listing&#39;s custom data: its status on each of its store&#39;s custom channels (null &#x3D; not on it) and its custom field values by key.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetListingCustomDataResponse = apiInstance.getListingCustomData(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#getListingCustomData")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#getListingCustomData")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetListingCustomDataResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listCustomChannels"></a>
# **listCustomChannels**
> ListCustomChannelsResponse listCustomChannels()

List the store&#39;s custom channels: marketplaces Crossly has no integration for (Amazon, a consignment shop) whose listing status the seller sets by hand. Each carries its &#x60;custom:&lt;id&gt;&#x60; platform key.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
try {
    val result : ListCustomChannelsResponse = apiInstance.listCustomChannels()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#listCustomChannels")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#listCustomChannels")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListCustomChannelsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listCustomFields"></a>
# **listCustomFields**
> ListCustomFieldsResponse listCustomFields()

List the store&#39;s custom listing fields in form order: key (the &#x60;cf&#x60; filter and CSV column name), label, type (text, number, select, date), the choices of a select and whether the listings grid shows it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
try {
    val result : ListCustomFieldsResponse = apiInstance.listCustomFields()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#listCustomFields")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#listCustomFields")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListCustomFieldsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateCustomChannel"></a>
# **updateCustomChannel**
> CustomChannelResponse updateCustomChannel(id)

Rename a custom channel or change its colour or URL template.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CustomChannelResponse = apiInstance.updateCustomChannel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#updateCustomChannel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#updateCustomChannel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CustomChannelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateCustomField"></a>
# **updateCustomField**
> CustomFieldResponse updateCustomField(id)

Change a custom field’s label, choices (a removed choice is cleared from listings), grid column or order.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CustomFieldResponse = apiInstance.updateCustomField(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#updateCustomField")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#updateCustomField")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CustomFieldResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateListingCustomChannel"></a>
# **updateListingCustomChannel**
> UpdateListingCustomChannelResponse updateListingCustomChannel(id, channelId)

Mark a listing listed, sold or ended on a custom channel, with its link and price there. The first sold records a manual sale of one unit, which ends the item on every other marketplace.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val channelId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : UpdateListingCustomChannelResponse = apiInstance.updateListingCustomChannel(id, channelId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#updateListingCustomChannel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#updateListingCustomChannel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **channelId** | **java.util.UUID**|  |

### Return type

**UpdateListingCustomChannelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateListingCustomField"></a>
# **updateListingCustomField**
> GetListingCustomDataResponse updateListingCustomField(id)

Set a listing&#39;s custom field values by key; null or an empty string clears one. Keys not sent are kept.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomDataApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetListingCustomDataResponse = apiInstance.updateListingCustomField(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomDataApi#updateListingCustomField")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomDataApi#updateListingCustomField")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetListingCustomDataResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


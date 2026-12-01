# ProductFeedsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createProductFeed**](ProductFeedsApi.md#createProductFeed) | **POST** /v1/product-feeds | Create a hosted product feed in the store for a channel. Returns its secret URL.
[**createProductFeedCopy**](ProductFeedsApi.md#createProductFeedCopy) | **POST** /v1/product-feeds/{id}/copy | Copy the feed’s settings to other stores as new feeds, each with its own URL.
[**createProductFeedRefresh**](ProductFeedsApi.md#createProductFeedRefresh) | **POST** /v1/product-feeds/{id}/refresh | Drop a scheduled feed’s stored copy so the next fetch builds it fresh.
[**createProductFeedRevokePrevious**](ProductFeedsApi.md#createProductFeedRevokePrevious) | **POST** /v1/product-feeds/{id}/revoke-previous | End a rotation’s grace window now: the previous URL stops answering.
[**createProductFeedRotate**](ProductFeedsApi.md#createProductFeedRotate) | **POST** /v1/product-feeds/{id}/rotate | Give the feed a new secret URL. The old URL keeps answering for graceHours (default: the feed’s setting; 0 &#x3D; stops at once).
[**deleteProductFeed**](ProductFeedsApi.md#deleteProductFeed) | **DELETE** /v1/product-feeds/{id} | Delete a feed. Its URL stops answering immediately.
[**deleteProductFeedItem**](ProductFeedsApi.md#deleteProductFeedItem) | **DELETE** /v1/product-feeds/{id}/items/{listingId} | Remove one listing’s override from this feed.
[**getProductFeed**](ProductFeedsApi.md#getProductFeed) | **GET** /v1/product-feeds/{id} | One feed: its settings, URLs, store and domain, and when it was last fetched and by whom.
[**getProductFeedFetch**](ProductFeedsApi.md#getProductFeedFetch) | **GET** /v1/product-feeds/{id}/fetches | Who fetched the feed and when (90 days): the channel, status, served from copy or live, item count, size.
[**getProductFeedIssue**](ProductFeedsApi.md#getProductFeedIssue) | **GET** /v1/product-feeds/{id}/issues | The feed’s flagged items one page at a time, by issue code and severity. Pass nextCursor back as after.
[**getProductFeedItem**](ProductFeedsApi.md#getProductFeedItem) | **GET** /v1/product-feeds/{id}/items | The feed’s per-item overrides (title, GTIN, category, custom labels… for this feed only).
[**getProductFeedPreview**](ProductFeedsApi.md#getProductFeedPreview) | **GET** /v1/product-feeds/{id}/preview | A page of the feed exactly as the channel reads it: every column per item, and the raw document text.
[**getProductFeedReport**](ProductFeedsApi.md#getProductFeedReport) | **GET** /v1/product-feeds/{id}/report | Validate a feed: counts per issue, items with errors (held back) and warnings (sent, limited reach), sample items, store domain and currency.
[**listProductFeeds**](ProductFeedsApi.md#listProductFeeds) | **GET** /v1/product-feeds | List the store’s hosted product feeds (Google, Meta, TikTok, Pinterest, Bing, Snapchat, RSS/Atom, JSON, CSV) with their URLs and last-fetch stats.
[**updateProductFeed**](ProductFeedsApi.md#updateProductFeed) | **PATCH** /v1/product-feeds/{id} | Edit a feed: name, format, on/paused, which listings (filters), field mapping, currency and region, images, UTM, refresh schedule.
[**updateProductFeedItem**](ProductFeedsApi.md#updateProductFeedItem) | **PUT** /v1/product-feeds/{id}/items/{listingId} | Set one listing’s override in this feed (the listing itself is unchanged). All fields empty removes it.


<a name="createProductFeed"></a>
# **createProductFeed**
> ListProductFeedsItem createProductFeed(createProductFeedRequest)

Create a hosted product feed in the store for a channel. Returns its secret URL.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val createProductFeedRequest : CreateProductFeedRequest =  // CreateProductFeedRequest | 
try {
    val result : ListProductFeedsItem = apiInstance.createProductFeed(createProductFeedRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#createProductFeed")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#createProductFeed")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createProductFeedRequest** | **CreateProductFeedRequest**|  |

### Return type

**ListProductFeedsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createProductFeedCopy"></a>
# **createProductFeedCopy**
> CreateProductFeedCopyResponse createProductFeedCopy(id, createProductFeedCopyRequest)

Copy the feed’s settings to other stores as new feeds, each with its own URL.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createProductFeedCopyRequest : CreateProductFeedCopyRequest =  // CreateProductFeedCopyRequest | 
try {
    val result : CreateProductFeedCopyResponse = apiInstance.createProductFeedCopy(id, createProductFeedCopyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#createProductFeedCopy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#createProductFeedCopy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createProductFeedCopyRequest** | **CreateProductFeedCopyRequest**|  |

### Return type

**CreateProductFeedCopyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createProductFeedRefresh"></a>
# **createProductFeedRefresh**
> ListProductFeedsItem createProductFeedRefresh(id)

Drop a scheduled feed’s stored copy so the next fetch builds it fresh.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListProductFeedsItem = apiInstance.createProductFeedRefresh(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#createProductFeedRefresh")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#createProductFeedRefresh")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListProductFeedsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createProductFeedRevokePrevious"></a>
# **createProductFeedRevokePrevious**
> ListProductFeedsItem createProductFeedRevokePrevious(id)

End a rotation’s grace window now: the previous URL stops answering.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListProductFeedsItem = apiInstance.createProductFeedRevokePrevious(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#createProductFeedRevokePrevious")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#createProductFeedRevokePrevious")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListProductFeedsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createProductFeedRotate"></a>
# **createProductFeedRotate**
> ListProductFeedsItem createProductFeedRotate(id, createProductFeedRotateRequest)

Give the feed a new secret URL. The old URL keeps answering for graceHours (default: the feed’s setting; 0 &#x3D; stops at once).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createProductFeedRotateRequest : CreateProductFeedRotateRequest =  // CreateProductFeedRotateRequest | 
try {
    val result : ListProductFeedsItem = apiInstance.createProductFeedRotate(id, createProductFeedRotateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#createProductFeedRotate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#createProductFeedRotate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createProductFeedRotateRequest** | **CreateProductFeedRotateRequest**|  | [optional]

### Return type

**ListProductFeedsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteProductFeed"></a>
# **deleteProductFeed**
> OkResponse deleteProductFeed(id)

Delete a feed. Its URL stops answering immediately.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteProductFeed(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#deleteProductFeed")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#deleteProductFeed")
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

<a name="deleteProductFeedItem"></a>
# **deleteProductFeedItem**
> OkResponse deleteProductFeedItem(id, listingId)

Remove one listing’s override from this feed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val listingId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteProductFeedItem(id, listingId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#deleteProductFeedItem")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#deleteProductFeedItem")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **listingId** | **java.util.UUID**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getProductFeed"></a>
# **getProductFeed**
> GetProductFeedResponse getProductFeed(id)

One feed: its settings, URLs, store and domain, and when it was last fetched and by whom.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetProductFeedResponse = apiInstance.getProductFeed(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#getProductFeed")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#getProductFeed")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetProductFeedResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getProductFeedFetch"></a>
# **getProductFeedFetch**
> GetProductFeedFetchResponse getProductFeedFetch(id, before, limit)

Who fetched the feed and when (90 days): the channel, status, served from copy or live, item count, size.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val before : java.time.OffsetDateTime = 2013-10-20T19:20:30+01:00 // java.time.OffsetDateTime | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : GetProductFeedFetchResponse = apiInstance.getProductFeedFetch(id, before, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#getProductFeedFetch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#getProductFeedFetch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **before** | **java.time.OffsetDateTime**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**GetProductFeedFetchResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getProductFeedIssue"></a>
# **getProductFeedIssue**
> GetProductFeedIssueResponse getProductFeedIssue(id, code, severity, after, limit)

The feed’s flagged items one page at a time, by issue code and severity. Pass nextCursor back as after.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val code : kotlin.String = code_example // kotlin.String | 
val severity : kotlin.String = severity_example // kotlin.String | 
val after : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : GetProductFeedIssueResponse = apiInstance.getProductFeedIssue(id, code, severity, after, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#getProductFeedIssue")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#getProductFeedIssue")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **code** | **kotlin.String**|  | [optional]
 **severity** | **kotlin.String**|  | [optional] [enum: error, warning]
 **after** | **java.util.UUID**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**GetProductFeedIssueResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getProductFeedItem"></a>
# **getProductFeedItem**
> GetProductFeedItemResponse getProductFeedItem(id)

The feed’s per-item overrides (title, GTIN, category, custom labels… for this feed only).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetProductFeedItemResponse = apiInstance.getProductFeedItem(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#getProductFeedItem")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#getProductFeedItem")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetProductFeedItemResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getProductFeedPreview"></a>
# **getProductFeedPreview**
> GetProductFeedPreviewResponse getProductFeedPreview(id, format, after, limit)

A page of the feed exactly as the channel reads it: every column per item, and the raw document text.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val format : kotlin.String = format_example // kotlin.String | 
val after : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : GetProductFeedPreviewResponse = apiInstance.getProductFeedPreview(id, format, after, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#getProductFeedPreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#getProductFeedPreview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **format** | **kotlin.String**|  | [optional] [enum: xml, tsv, csv, atom, json]
 **after** | **java.util.UUID**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**GetProductFeedPreviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getProductFeedReport"></a>
# **getProductFeedReport**
> GetProductFeedReportResponse getProductFeedReport(id)

Validate a feed: counts per issue, items with errors (held back) and warnings (sent, limited reach), sample items, store domain and currency.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetProductFeedReportResponse = apiInstance.getProductFeedReport(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#getProductFeedReport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#getProductFeedReport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetProductFeedReportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listProductFeeds"></a>
# **listProductFeeds**
> ListProductFeedsResponse listProductFeeds()

List the store’s hosted product feeds (Google, Meta, TikTok, Pinterest, Bing, Snapchat, RSS/Atom, JSON, CSV) with their URLs and last-fetch stats.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
try {
    val result : ListProductFeedsResponse = apiInstance.listProductFeeds()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#listProductFeeds")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#listProductFeeds")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListProductFeedsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateProductFeed"></a>
# **updateProductFeed**
> ListProductFeedsItem updateProductFeed(id, updateProductFeedRequest)

Edit a feed: name, format, on/paused, which listings (filters), field mapping, currency and region, images, UTM, refresh schedule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateProductFeedRequest : UpdateProductFeedRequest =  // UpdateProductFeedRequest | 
try {
    val result : ListProductFeedsItem = apiInstance.updateProductFeed(id, updateProductFeedRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#updateProductFeed")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#updateProductFeed")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateProductFeedRequest** | **UpdateProductFeedRequest**|  |

### Return type

**ListProductFeedsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateProductFeedItem"></a>
# **updateProductFeedItem**
> UpdateProductFeedItemResponse updateProductFeedItem(id, listingId, updateProductFeedItemRequest)

Set one listing’s override in this feed (the listing itself is unchanged). All fields empty removes it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProductFeedsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val listingId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateProductFeedItemRequest : UpdateProductFeedItemRequest =  // UpdateProductFeedItemRequest | 
try {
    val result : UpdateProductFeedItemResponse = apiInstance.updateProductFeedItem(id, listingId, updateProductFeedItemRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProductFeedsApi#updateProductFeedItem")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProductFeedsApi#updateProductFeedItem")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **listingId** | **java.util.UUID**|  |
 **updateProductFeedItemRequest** | **UpdateProductFeedItemRequest**|  |

### Return type

**UpdateProductFeedItemResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


# SavedViewsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createSavedView**](SavedViewsApi.md#createSavedView) | **POST** /v1/saved-views | Create a saved view in the store (private or shared, optionally pinned).
[**deleteSavedView**](SavedViewsApi.md#deleteSavedView) | **DELETE** /v1/saved-views/{id} | Delete a saved view.
[**listSavedViews**](SavedViewsApi.md#listSavedViews) | **GET** /v1/saved-views | List the seller&#39;s saved views in the store (private ones of the caller + the store&#39;s shared ones).
[**updateSavedView**](SavedViewsApi.md#updateSavedView) | **PATCH** /v1/saved-views/{id} | Update a saved view, or set it as your default.


<a name="createSavedView"></a>
# **createSavedView**
> ListSavedViewsItem createSavedView(createSavedViewRequest)

Create a saved view in the store (private or shared, optionally pinned).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SavedViewsApi()
val createSavedViewRequest : CreateSavedViewRequest =  // CreateSavedViewRequest | 
try {
    val result : ListSavedViewsItem = apiInstance.createSavedView(createSavedViewRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SavedViewsApi#createSavedView")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SavedViewsApi#createSavedView")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSavedViewRequest** | **CreateSavedViewRequest**|  |

### Return type

**ListSavedViewsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteSavedView"></a>
# **deleteSavedView**
> OkResponse deleteSavedView(id)

Delete a saved view.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SavedViewsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteSavedView(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SavedViewsApi#deleteSavedView")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SavedViewsApi#deleteSavedView")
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

<a name="listSavedViews"></a>
# **listSavedViews**
> ListSavedViewsResponse listSavedViews(resource)

List the seller&#39;s saved views in the store (private ones of the caller + the store&#39;s shared ones).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SavedViewsApi()
val resource : kotlin.String = resource_example // kotlin.String | 
try {
    val result : ListSavedViewsResponse = apiInstance.listSavedViews(resource)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SavedViewsApi#listSavedViews")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SavedViewsApi#listSavedViews")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **resource** | **kotlin.String**|  | [optional]

### Return type

**ListSavedViewsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateSavedView"></a>
# **updateSavedView**
> ListSavedViewsItem updateSavedView(id, updateSavedViewRequest)

Update a saved view, or set it as your default.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SavedViewsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateSavedViewRequest : UpdateSavedViewRequest =  // UpdateSavedViewRequest | 
try {
    val result : ListSavedViewsItem = apiInstance.updateSavedView(id, updateSavedViewRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SavedViewsApi#updateSavedView")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SavedViewsApi#updateSavedView")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateSavedViewRequest** | **UpdateSavedViewRequest**|  |

### Return type

**ListSavedViewsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


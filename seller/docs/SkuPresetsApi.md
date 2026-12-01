# SkuPresetsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createSkuPreset**](SkuPresetsApi.md#createSkuPreset) | **POST** /v1/sku-presets | Create a named SKU preset in the store (optionally the default).
[**createSkuPresetPreview**](SkuPresetsApi.md#createSkuPresetPreview) | **POST** /v1/sku-presets/preview | Generate a SKU from a saved preset (presetId) or an unsaved template, for the given listing fields (or a sample listing when fields is omitted). Nothing is written.
[**deleteSkuPreset**](SkuPresetsApi.md#deleteSkuPreset) | **DELETE** /v1/sku-presets/{id} | Delete a SKU preset of the store.
[**getSkuPreset**](SkuPresetsApi.md#getSkuPreset) | **GET** /v1/sku-presets/{id} | Get one SKU preset of the store.
[**listSkuPresets**](SkuPresetsApi.md#listSkuPresets) | **GET** /v1/sku-presets | List the store&#39;s SKU presets, which one is the default, and the template new listings auto-fill their SKU from (meta.autoFill).
[**updateSkuPreset**](SkuPresetsApi.md#updateSkuPreset) | **PATCH** /v1/sku-presets/{id} | Rename a SKU preset, change its template, or make it the store&#39;s default.
[**updateSkuPresetDefault**](SkuPresetsApi.md#updateSkuPresetDefault) | **PUT** /v1/sku-presets/default | Choose the store&#39;s default SKU preset, which auto-fills the SKU of new listings created without one. presetId null clears it (manual SKUs).


<a name="createSkuPreset"></a>
# **createSkuPreset**
> ListSkuPresetsItem createSkuPreset(createSkuPresetRequest)

Create a named SKU preset in the store (optionally the default).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SkuPresetsApi()
val createSkuPresetRequest : CreateSkuPresetRequest =  // CreateSkuPresetRequest | 
try {
    val result : ListSkuPresetsItem = apiInstance.createSkuPreset(createSkuPresetRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SkuPresetsApi#createSkuPreset")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SkuPresetsApi#createSkuPreset")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSkuPresetRequest** | **CreateSkuPresetRequest**|  |

### Return type

**ListSkuPresetsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createSkuPresetPreview"></a>
# **createSkuPresetPreview**
> CreateSkuPresetPreviewResponse createSkuPresetPreview(createSkuPresetPreviewRequest)

Generate a SKU from a saved preset (presetId) or an unsaved template, for the given listing fields (or a sample listing when fields is omitted). Nothing is written.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SkuPresetsApi()
val createSkuPresetPreviewRequest : CreateSkuPresetPreviewRequest =  // CreateSkuPresetPreviewRequest | 
try {
    val result : CreateSkuPresetPreviewResponse = apiInstance.createSkuPresetPreview(createSkuPresetPreviewRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SkuPresetsApi#createSkuPresetPreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SkuPresetsApi#createSkuPresetPreview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSkuPresetPreviewRequest** | **CreateSkuPresetPreviewRequest**|  |

### Return type

**CreateSkuPresetPreviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteSkuPreset"></a>
# **deleteSkuPreset**
> DeleteSkuPresetResponse deleteSkuPreset(id)

Delete a SKU preset of the store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SkuPresetsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : DeleteSkuPresetResponse = apiInstance.deleteSkuPreset(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SkuPresetsApi#deleteSkuPreset")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SkuPresetsApi#deleteSkuPreset")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**DeleteSkuPresetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSkuPreset"></a>
# **getSkuPreset**
> ListSkuPresetsItem getSkuPreset(id)

Get one SKU preset of the store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SkuPresetsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListSkuPresetsItem = apiInstance.getSkuPreset(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SkuPresetsApi#getSkuPreset")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SkuPresetsApi#getSkuPreset")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListSkuPresetsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSkuPresets"></a>
# **listSkuPresets**
> ListSkuPresetsResponse listSkuPresets()

List the store&#39;s SKU presets, which one is the default, and the template new listings auto-fill their SKU from (meta.autoFill).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SkuPresetsApi()
try {
    val result : ListSkuPresetsResponse = apiInstance.listSkuPresets()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SkuPresetsApi#listSkuPresets")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SkuPresetsApi#listSkuPresets")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListSkuPresetsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateSkuPreset"></a>
# **updateSkuPreset**
> ListSkuPresetsItem updateSkuPreset(id, updateSkuPresetRequest)

Rename a SKU preset, change its template, or make it the store&#39;s default.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SkuPresetsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateSkuPresetRequest : UpdateSkuPresetRequest =  // UpdateSkuPresetRequest | 
try {
    val result : ListSkuPresetsItem = apiInstance.updateSkuPreset(id, updateSkuPresetRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SkuPresetsApi#updateSkuPreset")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SkuPresetsApi#updateSkuPreset")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateSkuPresetRequest** | **UpdateSkuPresetRequest**|  |

### Return type

**ListSkuPresetsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateSkuPresetDefault"></a>
# **updateSkuPresetDefault**
> UpdateSkuPresetDefaultResponse updateSkuPresetDefault(updateSkuPresetDefaultRequest)

Choose the store&#39;s default SKU preset, which auto-fills the SKU of new listings created without one. presetId null clears it (manual SKUs).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SkuPresetsApi()
val updateSkuPresetDefaultRequest : UpdateSkuPresetDefaultRequest =  // UpdateSkuPresetDefaultRequest | 
try {
    val result : UpdateSkuPresetDefaultResponse = apiInstance.updateSkuPresetDefault(updateSkuPresetDefaultRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SkuPresetsApi#updateSkuPresetDefault")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SkuPresetsApi#updateSkuPresetDefault")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateSkuPresetDefaultRequest** | **UpdateSkuPresetDefaultRequest**|  |

### Return type

**UpdateSkuPresetDefaultResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


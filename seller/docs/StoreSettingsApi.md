# StoreSettingsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createStoreSettingCopy**](StoreSettingsApi.md#createStoreSettingCopy) | **POST** /v1/store-settings/copy | Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.
[**createStoreSettingImport**](StoreSettingsApi.md#createStoreSettingImport) | **POST** /v1/store-settings/import | Import a settings file (from the export) into one of your stores.
[**createStoreSettingImportPreview**](StoreSettingsApi.md#createStoreSettingImportPreview) | **POST** /v1/store-settings/import/preview | Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.
[**getStoreSettingCopyPreview**](StoreSettingsApi.md#getStoreSettingCopyPreview) | **GET** /v1/store-settings/copy/preview | Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.
[**getStoreSettingExport**](StoreSettingsApi.md#getStoreSettingExport) | **GET** /v1/store-settings/export | Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.


<a name="createStoreSettingCopy"></a>
# **createStoreSettingCopy**
> CreateStoreSettingCopyResponse createStoreSettingCopy(createStoreSettingCopyRequest)

Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StoreSettingsApi()
val createStoreSettingCopyRequest : CreateStoreSettingCopyRequest =  // CreateStoreSettingCopyRequest | 
try {
    val result : CreateStoreSettingCopyResponse = apiInstance.createStoreSettingCopy(createStoreSettingCopyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StoreSettingsApi#createStoreSettingCopy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StoreSettingsApi#createStoreSettingCopy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStoreSettingCopyRequest** | **CreateStoreSettingCopyRequest**|  |

### Return type

**CreateStoreSettingCopyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStoreSettingImport"></a>
# **createStoreSettingImport**
> CreateStoreSettingImportResponse createStoreSettingImport(createStoreSettingImportRequest)

Import a settings file (from the export) into one of your stores.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StoreSettingsApi()
val createStoreSettingImportRequest : CreateStoreSettingImportRequest =  // CreateStoreSettingImportRequest | 
try {
    val result : CreateStoreSettingImportResponse = apiInstance.createStoreSettingImport(createStoreSettingImportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StoreSettingsApi#createStoreSettingImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StoreSettingsApi#createStoreSettingImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStoreSettingImportRequest** | **CreateStoreSettingImportRequest**|  |

### Return type

**CreateStoreSettingImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStoreSettingImportPreview"></a>
# **createStoreSettingImportPreview**
> CreateStoreSettingImportResponse createStoreSettingImportPreview(createStoreSettingImportRequest)

Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StoreSettingsApi()
val createStoreSettingImportRequest : CreateStoreSettingImportRequest =  // CreateStoreSettingImportRequest | 
try {
    val result : CreateStoreSettingImportResponse = apiInstance.createStoreSettingImportPreview(createStoreSettingImportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StoreSettingsApi#createStoreSettingImportPreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StoreSettingsApi#createStoreSettingImportPreview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStoreSettingImportRequest** | **CreateStoreSettingImportRequest**|  |

### Return type

**CreateStoreSettingImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getStoreSettingCopyPreview"></a>
# **getStoreSettingCopyPreview**
> CreateStoreSettingCopyResponse getStoreSettingCopyPreview(fromStorefrontId, toStorefrontIds, families, mode)

Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StoreSettingsApi()
val fromStorefrontId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val toStorefrontIds : kotlin.String = toStorefrontIds_example // kotlin.String | Target store ids, comma-separated (at most 50).
val families : kotlin.String = families_example // kotlin.String | Comma-separated groups, or 'all' (default).
val mode : kotlin.String = mode_example // kotlin.String | 
try {
    val result : CreateStoreSettingCopyResponse = apiInstance.getStoreSettingCopyPreview(fromStorefrontId, toStorefrontIds, families, mode)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StoreSettingsApi#getStoreSettingCopyPreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StoreSettingsApi#getStoreSettingCopyPreview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **fromStorefrontId** | **java.util.UUID**|  |
 **toStorefrontIds** | **kotlin.String**| Target store ids, comma-separated (at most 50). |
 **families** | **kotlin.String**| Comma-separated groups, or &#39;all&#39; (default). | [optional]
 **mode** | **kotlin.String**|  | [optional] [default to merge] [enum: merge, replace]

### Return type

**CreateStoreSettingCopyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStoreSettingExport"></a>
# **getStoreSettingExport**
> GetStoreSettingExportResponse getStoreSettingExport(storefrontId, families)

Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StoreSettingsApi()
val storefrontId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val families : kotlin.String = families_example // kotlin.String | Comma-separated groups, or 'all' (default).
try {
    val result : GetStoreSettingExportResponse = apiInstance.getStoreSettingExport(storefrontId, families)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StoreSettingsApi#getStoreSettingExport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StoreSettingsApi#getStoreSettingExport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefrontId** | **java.util.UUID**|  |
 **families** | **kotlin.String**| Comma-separated groups, or &#39;all&#39; (default). | [optional]

### Return type

**GetStoreSettingExportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


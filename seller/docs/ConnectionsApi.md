# ConnectionsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**deleteDevice**](ConnectionsApi.md#deleteDevice) | **DELETE** /v1/devices/{id} | Unpair a machine. Its access ends at once and any waiting print job is cancelled.
[**getConnectionHealth**](ConnectionsApi.md#getConnectionHealth) | **GET** /v1/connection-health | Health of each connected marketplace account, with a plain-English diagnosis.
[**getDeviceOverview**](ConnectionsApi.md#getDeviceOverview) | **GET** /v1/devices/overview | Everything Crossly runs on: the browser extension, paired computers, the seller app and print agents.
[**getDeviceSetting**](ConnectionsApi.md#getDeviceSetting) | **GET** /v1/devices/{id}/settings | A paired computer&#39;s own controls: keep-warm accounts, backups, printing defaults.
[**listDeviceActivity**](ConnectionsApi.md#listDeviceActivity) | **GET** /v1/devices/{id}/activity | What a paired computer did: keep-warm visits, backups and print jobs, newest first.
[**listDevices**](ConnectionsApi.md#listDevices) | **GET** /v1/devices | Machines paired to this account, and what each can do.
[**updateDevice**](ConnectionsApi.md#updateDevice) | **PATCH** /v1/devices/{id} | Rename a paired machine.
[**updateDeviceSetting**](ConnectionsApi.md#updateDeviceSetting) | **PATCH** /v1/devices/{id}/settings | Change a paired computer&#39;s controls. Any subset; null resets a field to Crossly&#39;s default.


<a name="deleteDevice"></a>
# **deleteDevice**
> DeleteDeviceResponse deleteDevice(id)

Unpair a machine. Its access ends at once and any waiting print job is cancelled.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ConnectionsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteDeviceResponse = apiInstance.deleteDevice(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ConnectionsApi#deleteDevice")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ConnectionsApi#deleteDevice")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteDeviceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getConnectionHealth"></a>
# **getConnectionHealth**
> GetConnectionHealthResponse getConnectionHealth(includeUnconnected)

Health of each connected marketplace account, with a plain-English diagnosis.

One entry per ACCOUNT, not per platform — a healthy slot 1 must not speak for a dead slot 2. States that were never measured are reported as \&quot;unknown\&quot; rather than as failures.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ConnectionsApi()
val includeUnconnected : kotlin.Boolean = true // kotlin.Boolean | 
try {
    val result : GetConnectionHealthResponse = apiInstance.getConnectionHealth(includeUnconnected)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ConnectionsApi#getConnectionHealth")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ConnectionsApi#getConnectionHealth")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **includeUnconnected** | **kotlin.Boolean**|  | [optional]

### Return type

**GetConnectionHealthResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getDeviceOverview"></a>
# **getDeviceOverview**
> GetDeviceOverviewResponse getDeviceOverview()

Everything Crossly runs on: the browser extension, paired computers, the seller app and print agents.

extension: the newest release, whether a browser is talking to Crossly now, each browser profile with its last heartbeat and build, and the cookie accounts the extension keeps signed in. desktop: the paired computers. phones: the seller-app sign-ins (null when they could not be read) and the phones with alerts on. print: the paired computers that can print.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ConnectionsApi()
try {
    val result : GetDeviceOverviewResponse = apiInstance.getDeviceOverview()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ConnectionsApi#getDeviceOverview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ConnectionsApi#getDeviceOverview")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetDeviceOverviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getDeviceSetting"></a>
# **getDeviceSetting**
> GetDeviceSettingResponse getDeviceSetting(id)

A paired computer&#39;s own controls: keep-warm accounts, backups, printing defaults.

Also returns what each control may choose from: the connected accounts the computer can keep signed in, its printers, the label sizes it can print, and Crossly’s defaults. A null setting follows the default.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ConnectionsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetDeviceSettingResponse = apiInstance.getDeviceSetting(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ConnectionsApi#getDeviceSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ConnectionsApi#getDeviceSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetDeviceSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listDeviceActivity"></a>
# **listDeviceActivity**
> ListDeviceActivityResponse listDeviceActivity(id, kind, limit)

What a paired computer did: keep-warm visits, backups and print jobs, newest first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ConnectionsApi()
val id : kotlin.String = id_example // kotlin.String | 
val kind : kotlin.String = kind_example // kotlin.String | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListDeviceActivityResponse = apiInstance.listDeviceActivity(id, kind, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ConnectionsApi#listDeviceActivity")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ConnectionsApi#listDeviceActivity")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **kind** | **kotlin.String**|  | [optional] [enum: keep_warm, backup, print]
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**ListDeviceActivityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listDevices"></a>
# **listDevices**
> ListDevicesResponse listDevices()

Machines paired to this account, and what each can do.

Capabilities are what the machine DECLARED it can do at pairing — print, scan_watch, browser, cookie_jar, proxy_bind, scale. A machine only declares \&quot;scale\&quot; when one actually answered, never on the assumption that one might.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ConnectionsApi()
try {
    val result : ListDevicesResponse = apiInstance.listDevices()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ConnectionsApi#listDevices")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ConnectionsApi#listDevices")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListDevicesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateDevice"></a>
# **updateDevice**
> UpdateDeviceResponse updateDevice(id, updateDeviceRequest)

Rename a paired machine.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ConnectionsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateDeviceRequest : UpdateDeviceRequest =  // UpdateDeviceRequest | 
try {
    val result : UpdateDeviceResponse = apiInstance.updateDevice(id, updateDeviceRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ConnectionsApi#updateDevice")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ConnectionsApi#updateDevice")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateDeviceRequest** | **UpdateDeviceRequest**|  |

### Return type

**UpdateDeviceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateDeviceSetting"></a>
# **updateDeviceSetting**
> UpdateDeviceSettingResponse updateDeviceSetting(id, updateDeviceSettingRequest)

Change a paired computer&#39;s controls. Any subset; null resets a field to Crossly&#39;s default.

keepWarmAccountIds: null &#x3D; every eligible connected account, [] &#x3D; none. The computer picks the change up on its next policy refresh (within the hour); print defaults apply to the next job queued.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ConnectionsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateDeviceSettingRequest : UpdateDeviceSettingRequest =  // UpdateDeviceSettingRequest | 
try {
    val result : UpdateDeviceSettingResponse = apiInstance.updateDeviceSetting(id, updateDeviceSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ConnectionsApi#updateDeviceSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ConnectionsApi#updateDeviceSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateDeviceSettingRequest** | **UpdateDeviceSettingRequest**|  |

### Return type

**UpdateDeviceSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


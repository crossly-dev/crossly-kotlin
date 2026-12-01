# ChannelInventoryApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**deleteChannelAccountSetting**](ChannelInventoryApi.md#deleteChannelAccountSetting) | **DELETE** /v1/channel-accounts/{accountId}/settings | Reset a platform account&#39;s settings in the store to the defaults (no cap, no buffer, sync on, end on sell-out, republish automatically).
[**deleteChannelInventory**](ChannelInventoryApi.md#deleteChannelInventory) | **DELETE** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of DELETE /api/v1/channel-accounts/:accountId/settings (removed next release).
[**getChannelAccountDefault**](ChannelInventoryApi.md#getChannelAccountDefault) | **GET** /v1/channel-accounts/defaults | Get the store&#39;s channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.
[**getChannelAccountSetting**](ChannelInventoryApi.md#getChannelAccountSetting) | **GET** /v1/channel-accounts/{accountId}/settings | Get one platform account&#39;s inventory and restock settings in the store.
[**getChannelInventory**](ChannelInventoryApi.md#getChannelInventory) | **GET** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of GET /api/v1/channel-accounts/:accountId/settings (removed next release).
[**listChannelAccounts**](ChannelInventoryApi.md#listChannelAccounts) | **GET** /v1/channel-accounts | List every platform account of the store with its inventory and restock settings.
[**listChannelInventory**](ChannelInventoryApi.md#listChannelInventory) | **GET** /v1/channel-inventory | Deprecated alias of GET /api/v1/channel-accounts (removed next release).
[**updateChannelAccountDefault**](ChannelInventoryApi.md#updateChannelAccountDefault) | **PUT** /v1/channel-accounts/defaults | Set the store&#39;s channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.
[**updateChannelAccountSetting**](ChannelInventoryApi.md#updateChannelAccountSetting) | **PUT** /v1/channel-accounts/{accountId}/settings | Set a platform account&#39;s quantity cap, buffer, sync toggle, out-of-stock action, exclusions, restock auto-republish and stockPush (always | ask | never; null &#x3D; the store default) in the store (merge write).
[**updateChannelInventory**](ChannelInventoryApi.md#updateChannelInventory) | **PUT** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of PUT /api/v1/channel-accounts/:accountId/settings (removed next release).


<a name="deleteChannelAccountSetting"></a>
# **deleteChannelAccountSetting**
> ListChannelAccountsItem deleteChannelAccountSetting(accountId)

Reset a platform account&#39;s settings in the store to the defaults (no cap, no buffer, sync on, end on sell-out, republish automatically).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ChannelInventoryApi()
val accountId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListChannelAccountsItem = apiInstance.deleteChannelAccountSetting(accountId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ChannelInventoryApi#deleteChannelAccountSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ChannelInventoryApi#deleteChannelAccountSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **java.util.UUID**|  |

### Return type

**ListChannelAccountsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteChannelInventory"></a>
# **deleteChannelInventory**
> ListChannelAccountsItem deleteChannelInventory(platform, slot)

Deprecated alias of DELETE /api/v1/channel-accounts/:accountId/settings (removed next release).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ChannelInventoryApi()
val platform : kotlin.String = platform_example // kotlin.String | 
val slot : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListChannelAccountsItem = apiInstance.deleteChannelInventory(platform, slot)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ChannelInventoryApi#deleteChannelInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ChannelInventoryApi#deleteChannelInventory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**|  |
 **slot** | **kotlin.Int**|  |

### Return type

**ListChannelAccountsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getChannelAccountDefault"></a>
# **getChannelAccountDefault**
> GetChannelAccountDefaultResponse getChannelAccountDefault()

Get the store&#39;s channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ChannelInventoryApi()
try {
    val result : GetChannelAccountDefaultResponse = apiInstance.getChannelAccountDefault()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ChannelInventoryApi#getChannelAccountDefault")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ChannelInventoryApi#getChannelAccountDefault")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetChannelAccountDefaultResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getChannelAccountSetting"></a>
# **getChannelAccountSetting**
> ListChannelAccountsItem getChannelAccountSetting(accountId)

Get one platform account&#39;s inventory and restock settings in the store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ChannelInventoryApi()
val accountId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListChannelAccountsItem = apiInstance.getChannelAccountSetting(accountId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ChannelInventoryApi#getChannelAccountSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ChannelInventoryApi#getChannelAccountSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **java.util.UUID**|  |

### Return type

**ListChannelAccountsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getChannelInventory"></a>
# **getChannelInventory**
> ListChannelAccountsItem getChannelInventory(platform, slot)

Deprecated alias of GET /api/v1/channel-accounts/:accountId/settings (removed next release).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ChannelInventoryApi()
val platform : kotlin.String = platform_example // kotlin.String | 
val slot : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListChannelAccountsItem = apiInstance.getChannelInventory(platform, slot)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ChannelInventoryApi#getChannelInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ChannelInventoryApi#getChannelInventory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**|  |
 **slot** | **kotlin.Int**|  |

### Return type

**ListChannelAccountsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listChannelAccounts"></a>
# **listChannelAccounts**
> ListChannelAccountsResponse listChannelAccounts()

List every platform account of the store with its inventory and restock settings.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ChannelInventoryApi()
try {
    val result : ListChannelAccountsResponse = apiInstance.listChannelAccounts()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ChannelInventoryApi#listChannelAccounts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ChannelInventoryApi#listChannelAccounts")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListChannelAccountsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listChannelInventory"></a>
# **listChannelInventory**
> ListChannelAccountsResponse listChannelInventory()

Deprecated alias of GET /api/v1/channel-accounts (removed next release).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ChannelInventoryApi()
try {
    val result : ListChannelAccountsResponse = apiInstance.listChannelInventory()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ChannelInventoryApi#listChannelInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ChannelInventoryApi#listChannelInventory")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListChannelAccountsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateChannelAccountDefault"></a>
# **updateChannelAccountDefault**
> GetChannelAccountDefaultResponse updateChannelAccountDefault(updateChannelAccountDefaultRequest)

Set the store&#39;s channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ChannelInventoryApi()
val updateChannelAccountDefaultRequest : UpdateChannelAccountDefaultRequest =  // UpdateChannelAccountDefaultRequest | 
try {
    val result : GetChannelAccountDefaultResponse = apiInstance.updateChannelAccountDefault(updateChannelAccountDefaultRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ChannelInventoryApi#updateChannelAccountDefault")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ChannelInventoryApi#updateChannelAccountDefault")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateChannelAccountDefaultRequest** | **UpdateChannelAccountDefaultRequest**|  |

### Return type

**GetChannelAccountDefaultResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateChannelAccountSetting"></a>
# **updateChannelAccountSetting**
> ListChannelAccountsItem updateChannelAccountSetting(accountId, updateChannelInventoryRequest)

Set a platform account&#39;s quantity cap, buffer, sync toggle, out-of-stock action, exclusions, restock auto-republish and stockPush (always | ask | never; null &#x3D; the store default) in the store (merge write).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ChannelInventoryApi()
val accountId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateChannelInventoryRequest : UpdateChannelInventoryRequest =  // UpdateChannelInventoryRequest | 
try {
    val result : ListChannelAccountsItem = apiInstance.updateChannelAccountSetting(accountId, updateChannelInventoryRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ChannelInventoryApi#updateChannelAccountSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ChannelInventoryApi#updateChannelAccountSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **java.util.UUID**|  |
 **updateChannelInventoryRequest** | **UpdateChannelInventoryRequest**|  |

### Return type

**ListChannelAccountsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateChannelInventory"></a>
# **updateChannelInventory**
> ListChannelAccountsItem updateChannelInventory(platform, slot, updateChannelInventoryRequest)

Deprecated alias of PUT /api/v1/channel-accounts/:accountId/settings (removed next release).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ChannelInventoryApi()
val platform : kotlin.String = platform_example // kotlin.String | 
val slot : kotlin.Int = 56 // kotlin.Int | 
val updateChannelInventoryRequest : UpdateChannelInventoryRequest =  // UpdateChannelInventoryRequest | 
try {
    val result : ListChannelAccountsItem = apiInstance.updateChannelInventory(platform, slot, updateChannelInventoryRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ChannelInventoryApi#updateChannelInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ChannelInventoryApi#updateChannelInventory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**|  |
 **slot** | **kotlin.Int**|  |
 **updateChannelInventoryRequest** | **UpdateChannelInventoryRequest**|  |

### Return type

**ListChannelAccountsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


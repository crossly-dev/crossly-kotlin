# PartnerApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createPartnerConnectSessionCooky**](PartnerApi.md#createPartnerConnectSessionCooky) | **POST** /v1/partner/connect-sessions/{id}/cookies | Upload the signed-in session (from the app, with the upload token)
[**createPartnerConnectSessionRelay**](PartnerApi.md#createPartnerConnectSessionRelay) | **POST** /v1/partner/connect-sessions/{id}/relay | Renew the relay route (from the app, with the upload token)
[**createPartnerSeller**](PartnerApi.md#createPartnerSeller) | **POST** /v1/partner/sellers | Create a managed seller (idempotent on externalId)
[**createPartnerSellerConnectSession**](PartnerApi.md#createPartnerSellerConnectSession) | **POST** /v1/partner/sellers/{id}/connect-sessions | Start connecting a managed seller to a marketplace
[**createPartnerSellerToken**](PartnerApi.md#createPartnerSellerToken) | **POST** /v1/partner/sellers/{id}/tokens | Mint a 15-minute seller token
[**createPartnerWebhookRotateSecret**](PartnerApi.md#createPartnerWebhookRotateSecret) | **POST** /v1/partner/webhook/rotate-secret | Rotate the webhook signing secret
[**deletePartnerSeller**](PartnerApi.md#deletePartnerSeller) | **DELETE** /v1/partner/sellers/{id} | Delete a managed seller and its data (GDPR)
[**getPartnerConnectSession**](PartnerApi.md#getPartnerConnectSession) | **GET** /v1/partner/connect-sessions/{id} | A connect session&#39;s status
[**getPartnerSeller**](PartnerApi.md#getPartnerSeller) | **GET** /v1/partner/sellers/{id} | A managed seller and its marketplace connections
[**getPartnerUsage**](PartnerApi.md#getPartnerUsage) | **GET** /v1/partner/usage | Daily usage and month-to-date monthly active sellers
[**getPartnerWebhook**](PartnerApi.md#getPartnerWebhook) | **GET** /v1/partner/webhook | The partner webhook URL
[**listPartnerSellers**](PartnerApi.md#listPartnerSellers) | **GET** /v1/partner/sellers | List managed sellers
[**updatePartnerAiKey**](PartnerApi.md#updatePartnerAiKey) | **PUT** /v1/partner/ai-key | Set the partner&#39;s AI key (BYOK)
[**updatePartnerSeller**](PartnerApi.md#updatePartnerSeller) | **PATCH** /v1/partner/sellers/{id} | Suspend or resume a managed seller
[**updatePartnerWebhook**](PartnerApi.md#updatePartnerWebhook) | **PUT** /v1/partner/webhook | Set the partner webhook URL


<a name="createPartnerConnectSessionCooky"></a>
# **createPartnerConnectSessionCooky**
> CreatePartnerConnectSessionCookyResponse createPartnerConnectSessionCooky(id, createPartnerConnectSessionCookyRequest)

Upload the signed-in session (from the app, with the upload token)

Authorization: Bearer &lt;uploadToken&gt;. Single use. Answers &#x60;uploaded&#x60;; the connection is verified with one server-side read and the partner hears connection.active or connection.failed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val id : kotlin.String = id_example // kotlin.String | 
val createPartnerConnectSessionCookyRequest : CreatePartnerConnectSessionCookyRequest =  // CreatePartnerConnectSessionCookyRequest | 
try {
    val result : CreatePartnerConnectSessionCookyResponse = apiInstance.createPartnerConnectSessionCooky(id, createPartnerConnectSessionCookyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#createPartnerConnectSessionCooky")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#createPartnerConnectSessionCooky")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createPartnerConnectSessionCookyRequest** | **CreatePartnerConnectSessionCookyRequest**|  |

### Return type

**CreatePartnerConnectSessionCookyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPartnerConnectSessionRelay"></a>
# **createPartnerConnectSessionRelay**
> CreatePartnerConnectSessionRelayResponse createPartnerConnectSessionRelay(id)

Renew the relay route (from the app, with the upload token)

Authorization: Bearer &lt;uploadToken&gt;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreatePartnerConnectSessionRelayResponse = apiInstance.createPartnerConnectSessionRelay(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#createPartnerConnectSessionRelay")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#createPartnerConnectSessionRelay")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreatePartnerConnectSessionRelayResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createPartnerSeller"></a>
# **createPartnerSeller**
> CreatePartnerSellerResponse createPartnerSeller(createPartnerSellerRequest)

Create a managed seller (idempotent on externalId)

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val createPartnerSellerRequest : CreatePartnerSellerRequest =  // CreatePartnerSellerRequest | 
try {
    val result : CreatePartnerSellerResponse = apiInstance.createPartnerSeller(createPartnerSellerRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#createPartnerSeller")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#createPartnerSeller")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPartnerSellerRequest** | **CreatePartnerSellerRequest**|  |

### Return type

**CreatePartnerSellerResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPartnerSellerConnectSession"></a>
# **createPartnerSellerConnectSession**
> GetPartnerConnectSessionResponse createPartnerSellerConnectSession(id, createPartnerSellerConnectSessionRequest)

Start connecting a managed seller to a marketplace

Cookie marketplaces: a login page, logged-in matchers and a 15-minute relay route (the app must route the login through it; there is no direct path). OAuth marketplaces: an authorizeUrl. Hand the session to the app; its uploadToken is shown once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val id : kotlin.String = id_example // kotlin.String | 
val createPartnerSellerConnectSessionRequest : CreatePartnerSellerConnectSessionRequest =  // CreatePartnerSellerConnectSessionRequest | 
try {
    val result : GetPartnerConnectSessionResponse = apiInstance.createPartnerSellerConnectSession(id, createPartnerSellerConnectSessionRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#createPartnerSellerConnectSession")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#createPartnerSellerConnectSession")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createPartnerSellerConnectSessionRequest** | **CreatePartnerSellerConnectSessionRequest**|  |

### Return type

**GetPartnerConnectSessionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPartnerSellerToken"></a>
# **createPartnerSellerToken**
> CreatePartnerSellerTokenResponse createPartnerSellerToken(id, createPartnerSellerTokenRequest)

Mint a 15-minute seller token

Use it as the Bearer on the /v1 seller API (and in a white-label extension) to act as this seller.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val id : kotlin.String = id_example // kotlin.String | 
val createPartnerSellerTokenRequest : CreatePartnerSellerTokenRequest =  // CreatePartnerSellerTokenRequest | 
try {
    val result : CreatePartnerSellerTokenResponse = apiInstance.createPartnerSellerToken(id, createPartnerSellerTokenRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#createPartnerSellerToken")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#createPartnerSellerToken")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createPartnerSellerTokenRequest** | **CreatePartnerSellerTokenRequest**|  |

### Return type

**CreatePartnerSellerTokenResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPartnerWebhookRotateSecret"></a>
# **createPartnerWebhookRotateSecret**
> CreatePartnerWebhookRotateSecretResponse createPartnerWebhookRotateSecret()

Rotate the webhook signing secret

The new secret is returned once; the old one stops at once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
try {
    val result : CreatePartnerWebhookRotateSecretResponse = apiInstance.createPartnerWebhookRotateSecret()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#createPartnerWebhookRotateSecret")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#createPartnerWebhookRotateSecret")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreatePartnerWebhookRotateSecretResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deletePartnerSeller"></a>
# **deletePartnerSeller**
> DeleteStoryResponse deletePartnerSeller(id)

Delete a managed seller and its data (GDPR)

Releases every proxy the seller holds, sends seller.deleted, then erases the account. Irreversible.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteStoryResponse = apiInstance.deletePartnerSeller(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#deletePartnerSeller")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#deletePartnerSeller")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteStoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPartnerConnectSession"></a>
# **getPartnerConnectSession**
> GetPartnerConnectSessionResponse getPartnerConnectSession(id)

A connect session&#39;s status

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetPartnerConnectSessionResponse = apiInstance.getPartnerConnectSession(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#getPartnerConnectSession")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#getPartnerConnectSession")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetPartnerConnectSessionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPartnerSeller"></a>
# **getPartnerSeller**
> GetPartnerSellerResponse getPartnerSeller(id)

A managed seller and its marketplace connections

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetPartnerSellerResponse = apiInstance.getPartnerSeller(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#getPartnerSeller")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#getPartnerSeller")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetPartnerSellerResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPartnerUsage"></a>
# **getPartnerUsage**
> GetPartnerUsageResponse getPartnerUsage()

Daily usage and month-to-date monthly active sellers

from/to: UTC days; default this month.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
try {
    val result : GetPartnerUsageResponse = apiInstance.getPartnerUsage()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#getPartnerUsage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#getPartnerUsage")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetPartnerUsageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPartnerWebhook"></a>
# **getPartnerWebhook**
> GetPartnerWebhookResponse getPartnerWebhook()

The partner webhook URL

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
try {
    val result : GetPartnerWebhookResponse = apiInstance.getPartnerWebhook()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#getPartnerWebhook")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#getPartnerWebhook")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetPartnerWebhookResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPartnerSellers"></a>
# **listPartnerSellers**
> ListPartnerSellersResponse listPartnerSellers()

List managed sellers

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
try {
    val result : ListPartnerSellersResponse = apiInstance.listPartnerSellers()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#listPartnerSellers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#listPartnerSellers")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListPartnerSellersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updatePartnerAiKey"></a>
# **updatePartnerAiKey**
> UpdatePartnerAiKeyResponse updatePartnerAiKey(updatePartnerAiKeyRequest)

Set the partner&#39;s AI key (BYOK)

Used for every managed seller with no AI key of its own. Stored encrypted; never returned.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val updatePartnerAiKeyRequest : UpdatePartnerAiKeyRequest =  // UpdatePartnerAiKeyRequest | 
try {
    val result : UpdatePartnerAiKeyResponse = apiInstance.updatePartnerAiKey(updatePartnerAiKeyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#updatePartnerAiKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#updatePartnerAiKey")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updatePartnerAiKeyRequest** | **UpdatePartnerAiKeyRequest**|  |

### Return type

**UpdatePartnerAiKeyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePartnerSeller"></a>
# **updatePartnerSeller**
> CreatePartnerSellerResponse updatePartnerSeller(id, updatePartnerSellerRequest)

Suspend or resume a managed seller

A suspended seller&#39;s tokens answer 401 seller_suspended.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val id : kotlin.String = id_example // kotlin.String | 
val updatePartnerSellerRequest : UpdatePartnerSellerRequest =  // UpdatePartnerSellerRequest | 
try {
    val result : CreatePartnerSellerResponse = apiInstance.updatePartnerSeller(id, updatePartnerSellerRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#updatePartnerSeller")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#updatePartnerSeller")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updatePartnerSellerRequest** | **UpdatePartnerSellerRequest**|  |

### Return type

**CreatePartnerSellerResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePartnerWebhook"></a>
# **updatePartnerWebhook**
> UpdatePartnerWebhookResponse updatePartnerWebhook(updatePartnerWebhookRequest)

Set the partner webhook URL

Events are POSTed signed with Crossly-Signature: t&#x3D;&lt;unix&gt;,v1&#x3D;&lt;hex HMAC-SHA256(secret, \&quot;&lt;t&gt;.&lt;body&gt;\&quot;)&gt;. The first URL set also returns the signing secret, once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PartnerApi()
val updatePartnerWebhookRequest : UpdatePartnerWebhookRequest =  // UpdatePartnerWebhookRequest | 
try {
    val result : UpdatePartnerWebhookResponse = apiInstance.updatePartnerWebhook(updatePartnerWebhookRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PartnerApi#updatePartnerWebhook")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PartnerApi#updatePartnerWebhook")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updatePartnerWebhookRequest** | **UpdatePartnerWebhookRequest**|  |

### Return type

**UpdatePartnerWebhookResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


# WebhooksApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createWebhook**](WebhooksApi.md#createWebhook) | **POST** /v1/webhooks | Register a webhook of any type (kind: json|slack|discord|teams|telegram|google_chat|mattermost|basecamp|zapier; default json). eventDelivery false &#x3D; automation only (notify.* steps). Returns the signing secret once (json).
[**createWebhookDeliveryRedeliver**](WebhooksApi.md#createWebhookDeliveryRedeliver) | **POST** /v1/webhooks/{id}/deliveries/{deliveryId}/redeliver | Redeliver one past delivery: a new delivery (new Crossly-Delivery-Id) of the same event id and payload.
[**createWebhookRotateSecret**](WebhooksApi.md#createWebhookRotateSecret) | **POST** /v1/webhooks/{id}/rotate-secret | Rotate a signed (json) webhook’s signing secret. Returns the new secret once; for 24 h every delivery is signed with the old and the new secret (two v1 values in Crossly-Signature), so you can swap it without missing a delivery.
[**createWebhookTest**](WebhooksApi.md#createWebhookTest) | **POST** /v1/webhooks/{id}/test | Fire a test to one webhook: test.ping (json/zapier) or a test message (chat types), or a sample of any event (body {\&quot;event\&quot;:\&quot;order.created\&quot;}, payload marked test: true).
[**deleteWebhook**](WebhooksApi.md#deleteWebhook) | **DELETE** /v1/webhooks/{id} | Delete a webhook endpoint.
[**getWebhookDelivery**](WebhooksApi.md#getWebhookDelivery) | **GET** /v1/webhooks/{id}/deliveries/{deliveryId} | Get one delivery to a webhook: event, status, attempts, the request sent (body and non-secret headers) and the response (HTTP status, body truncated to 2,000 characters, latency).
[**getWebhookStream**](WebhooksApi.md#getWebhookStream) | **GET** /v1/webhooks/stream | Stream this account&#39;s webhook events as they happen (SSE).
[**listWebhookDeliveries**](WebhooksApi.md#listWebhookDeliveries) | **GET** /v1/webhooks/{id}/deliveries | List deliveries to one webhook (30 days, newest first): event, status, attempts, last HTTP status and error, payload.
[**listWebhookEvents**](WebhooksApi.md#listWebhookEvents) | **GET** /v1/webhooks/events | List every webhook event you can subscribe to: id, group (family), label, description, and whether a workflow can start on it.
[**listWebhookTypes**](WebhooksApi.md#listWebhookTypes) | **GET** /v1/webhooks/types | List webhook types (json, slack, discord, teams, telegram, google_chat, mattermost, basecamp, zapier) with their fields and hosts.
[**listWebhooks**](WebhooksApi.md#listWebhooks) | **GET** /v1/webhooks | List your webhooks of every type. Optional: q (url, name, label or app), status (healthy|failing|disabled), event, kind, failing&#x3D;true, page, pageSize.
[**updateWebhook**](WebhooksApi.md#updateWebhook) | **PATCH** /v1/webhooks/{id} | Edit a webhook: name, description, events, enabled, eventDelivery, and its destination fields (url, botToken, chatId, channel, headers). The type never changes.


<a name="createWebhook"></a>
# **createWebhook**
> CreateWebhookResponse createWebhook(createWebhookRequest)

Register a webhook of any type (kind: json|slack|discord|teams|telegram|google_chat|mattermost|basecamp|zapier; default json). eventDelivery false &#x3D; automation only (notify.* steps). Returns the signing secret once (json).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
val createWebhookRequest : CreateWebhookRequest =  // CreateWebhookRequest | 
try {
    val result : CreateWebhookResponse = apiInstance.createWebhook(createWebhookRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#createWebhook")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#createWebhook")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWebhookRequest** | **CreateWebhookRequest**|  |

### Return type

**CreateWebhookResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWebhookDeliveryRedeliver"></a>
# **createWebhookDeliveryRedeliver**
> CreateWebhookDeliveryRedeliverResponse createWebhookDeliveryRedeliver(id, deliveryId)

Redeliver one past delivery: a new delivery (new Crossly-Delivery-Id) of the same event id and payload.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val deliveryId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateWebhookDeliveryRedeliverResponse = apiInstance.createWebhookDeliveryRedeliver(id, deliveryId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#createWebhookDeliveryRedeliver")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#createWebhookDeliveryRedeliver")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **deliveryId** | **java.util.UUID**|  |

### Return type

**CreateWebhookDeliveryRedeliverResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWebhookRotateSecret"></a>
# **createWebhookRotateSecret**
> CreateWebhookRotateSecretResponse createWebhookRotateSecret(id)

Rotate a signed (json) webhook’s signing secret. Returns the new secret once; for 24 h every delivery is signed with the old and the new secret (two v1 values in Crossly-Signature), so you can swap it without missing a delivery.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateWebhookRotateSecretResponse = apiInstance.createWebhookRotateSecret(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#createWebhookRotateSecret")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#createWebhookRotateSecret")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateWebhookRotateSecretResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWebhookTest"></a>
# **createWebhookTest**
> CreateWebhookTestResponse createWebhookTest(id, createWebhookTestRequest)

Fire a test to one webhook: test.ping (json/zapier) or a test message (chat types), or a sample of any event (body {\&quot;event\&quot;:\&quot;order.created\&quot;}, payload marked test: true).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createWebhookTestRequest : CreateWebhookTestRequest =  // CreateWebhookTestRequest | 
try {
    val result : CreateWebhookTestResponse = apiInstance.createWebhookTest(id, createWebhookTestRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#createWebhookTest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#createWebhookTest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createWebhookTestRequest** | **CreateWebhookTestRequest**|  | [optional]

### Return type

**CreateWebhookTestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteWebhook"></a>
# **deleteWebhook**
> OkResponse deleteWebhook(id)

Delete a webhook endpoint.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteWebhook(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#deleteWebhook")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#deleteWebhook")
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

<a name="getWebhookDelivery"></a>
# **getWebhookDelivery**
> GetWebhookDeliveryResponse getWebhookDelivery(id, deliveryId)

Get one delivery to a webhook: event, status, attempts, the request sent (body and non-secret headers) and the response (HTTP status, body truncated to 2,000 characters, latency).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val deliveryId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetWebhookDeliveryResponse = apiInstance.getWebhookDelivery(id, deliveryId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#getWebhookDelivery")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#getWebhookDelivery")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **deliveryId** | **java.util.UUID**|  |

### Return type

**GetWebhookDeliveryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWebhookStream"></a>
# **getWebhookStream**
> kotlin.String getWebhookStream()

Stream this account&#39;s webhook events as they happen (SSE).

A long-lived text/event-stream. Each event is one &#x60;data:&#x60; line of JSON: {eventName, eventId, createdAt, payload}. Used by &#x60;crossly dev&#x60; to forward live events to a local URL without exposing the machine to the internet. Does not replay history — you see what happens from the moment you connect.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
try {
    val result : kotlin.String = apiInstance.getWebhookStream()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#getWebhookStream")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#getWebhookStream")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**kotlin.String**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWebhookDeliveries"></a>
# **listWebhookDeliveries**
> ListWebhookDeliveriesResponse listWebhookDeliveries(id, status, limit)

List deliveries to one webhook (30 days, newest first): event, status, attempts, last HTTP status and error, payload.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val status : kotlin.String = status_example // kotlin.String | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListWebhookDeliveriesResponse = apiInstance.listWebhookDeliveries(id, status, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#listWebhookDeliveries")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#listWebhookDeliveries")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **status** | **kotlin.String**|  | [optional] [enum: pending, succeeded, failed]
 **limit** | **kotlin.Int**|  | [optional] [default to 25]

### Return type

**ListWebhookDeliveriesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWebhookEvents"></a>
# **listWebhookEvents**
> ListWebhookEventsResponse listWebhookEvents()

List every webhook event you can subscribe to: id, group (family), label, description, and whether a workflow can start on it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
try {
    val result : ListWebhookEventsResponse = apiInstance.listWebhookEvents()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#listWebhookEvents")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#listWebhookEvents")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWebhookEventsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWebhookTypes"></a>
# **listWebhookTypes**
> ListWebhookTypesResponse listWebhookTypes()

List webhook types (json, slack, discord, teams, telegram, google_chat, mattermost, basecamp, zapier) with their fields and hosts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
try {
    val result : ListWebhookTypesResponse = apiInstance.listWebhookTypes()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#listWebhookTypes")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#listWebhookTypes")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWebhookTypesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWebhooks"></a>
# **listWebhooks**
> ListWebhooksResponse listWebhooks()

List your webhooks of every type. Optional: q (url, name, label or app), status (healthy|failing|disabled), event, kind, failing&#x3D;true, page, pageSize.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
try {
    val result : ListWebhooksResponse = apiInstance.listWebhooks()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#listWebhooks")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#listWebhooks")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWebhooksResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateWebhook"></a>
# **updateWebhook**
> UpdateWebhookResponse updateWebhook(id, updateWebhookRequest)

Edit a webhook: name, description, events, enabled, eventDelivery, and its destination fields (url, botToken, chatId, channel, headers). The type never changes.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = WebhooksApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateWebhookRequest : UpdateWebhookRequest =  // UpdateWebhookRequest | 
try {
    val result : UpdateWebhookResponse = apiInstance.updateWebhook(id, updateWebhookRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling WebhooksApi#updateWebhook")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling WebhooksApi#updateWebhook")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateWebhookRequest** | **UpdateWebhookRequest**|  | [optional]

### Return type

**UpdateWebhookResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


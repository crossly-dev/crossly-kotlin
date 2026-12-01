# HubApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createHubAgentChange**](HubApi.md#createHubAgentChange) | **POST** /v1/hub/agent-changes | Stage a Hub write for the seller to approve instead of running it: &#x60;tool&#x60; (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), &#x60;params&#x60; (path ids the tool needs), &#x60;fields&#x60; (the body its own /v1 route takes), &#x60;summary&#x60; (one line the seller reads) and &#x60;reason&#x60;. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.
[**createHubAgentChangeApply**](HubApi.md#createHubAgentChangeApply) | **POST** /v1/hub/agent-changes/{id}/apply | Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). &#x60;statusCode&#x60; and &#x60;response&#x60; are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.
[**createHubAgentChangeWithdraw**](HubApi.md#createHubAgentChangeWithdraw) | **POST** /v1/hub/agent-changes/{id}/withdraw | Withdraw an agent change nobody applied yet (pending or approved): it never runs.
[**getHubAgentChange**](HubApi.md#getHubAgentChange) | **GET** /v1/hub/agent-changes/{id} | One agent change: what it does, its status, the decision and, once applied, the route’s answer.
[**getHubAgentGuardrail**](HubApi.md#getHubAgentGuardrail) | **GET** /v1/hub/agent-guardrails | The store’s agent guardrails: &#x60;maxDiscountPct&#x60; (the biggest discount an agent may stage), &#x60;offerFloorPct&#x60; (no price under this % of list), &#x60;maxBatchItems&#x60; (most items one change touches), &#x60;expiryHours&#x60; (how long a change waits for a decision). The seller sets them in the app.
[**listHubAgentChanges**](HubApi.md#listHubAgentChanges) | **GET** /v1/hub/agent-changes | The store’s agent changes, newest first: &#x60;status&#x60; open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). This is the Hub’s attention queue for agents.


<a name="createHubAgentChange"></a>
# **createHubAgentChange**
> HubAgentChangeResponse createHubAgentChange(createHubAgentChangeRequest)

Stage a Hub write for the seller to approve instead of running it: &#x60;tool&#x60; (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), &#x60;params&#x60; (path ids the tool needs), &#x60;fields&#x60; (the body its own /v1 route takes), &#x60;summary&#x60; (one line the seller reads) and &#x60;reason&#x60;. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = HubApi()
val createHubAgentChangeRequest : CreateHubAgentChangeRequest =  // CreateHubAgentChangeRequest | 
try {
    val result : HubAgentChangeResponse = apiInstance.createHubAgentChange(createHubAgentChangeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling HubApi#createHubAgentChange")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling HubApi#createHubAgentChange")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createHubAgentChangeRequest** | **CreateHubAgentChangeRequest**|  | [optional]

### Return type

**HubAgentChangeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createHubAgentChangeApply"></a>
# **createHubAgentChangeApply**
> CreateHubAgentChangeApplyResponse createHubAgentChangeApply(id)

Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). &#x60;statusCode&#x60; and &#x60;response&#x60; are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = HubApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateHubAgentChangeApplyResponse = apiInstance.createHubAgentChangeApply(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling HubApi#createHubAgentChangeApply")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling HubApi#createHubAgentChangeApply")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateHubAgentChangeApplyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createHubAgentChangeWithdraw"></a>
# **createHubAgentChangeWithdraw**
> HubAgentChangeResponse createHubAgentChangeWithdraw(id)

Withdraw an agent change nobody applied yet (pending or approved): it never runs.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = HubApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : HubAgentChangeResponse = apiInstance.createHubAgentChangeWithdraw(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling HubApi#createHubAgentChangeWithdraw")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling HubApi#createHubAgentChangeWithdraw")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**HubAgentChangeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getHubAgentChange"></a>
# **getHubAgentChange**
> HubAgentChangeResponse getHubAgentChange(id)

One agent change: what it does, its status, the decision and, once applied, the route’s answer.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = HubApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : HubAgentChangeResponse = apiInstance.getHubAgentChange(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling HubApi#getHubAgentChange")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling HubApi#getHubAgentChange")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**HubAgentChangeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getHubAgentGuardrail"></a>
# **getHubAgentGuardrail**
> GetHubAgentGuardrailResponse getHubAgentGuardrail()

The store’s agent guardrails: &#x60;maxDiscountPct&#x60; (the biggest discount an agent may stage), &#x60;offerFloorPct&#x60; (no price under this % of list), &#x60;maxBatchItems&#x60; (most items one change touches), &#x60;expiryHours&#x60; (how long a change waits for a decision). The seller sets them in the app.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = HubApi()
try {
    val result : GetHubAgentGuardrailResponse = apiInstance.getHubAgentGuardrail()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling HubApi#getHubAgentGuardrail")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling HubApi#getHubAgentGuardrail")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetHubAgentGuardrailResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listHubAgentChanges"></a>
# **listHubAgentChanges**
> ListHubAgentChangesResponse listHubAgentChanges(status, page, pageSize)

The store’s agent changes, newest first: &#x60;status&#x60; open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). This is the Hub’s attention queue for agents.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = HubApi()
val status : kotlin.String = status_example // kotlin.String | open = pending + approved (default), all, or one status.
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListHubAgentChangesResponse = apiInstance.listHubAgentChanges(status, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling HubApi#listHubAgentChanges")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling HubApi#listHubAgentChanges")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**| open &#x3D; pending + approved (default), all, or one status. | [optional] [enum: all, expired, pending, cancelled, open, failed, applied, rejected, approved]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListHubAgentChangesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


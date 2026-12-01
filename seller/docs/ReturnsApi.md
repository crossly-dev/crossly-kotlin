# ReturnsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createPolicyReturnReceived**](ReturnsApi.md#createPolicyReturnReceived) | **POST** /v1/policy-returns/{id}/received | Mark a return received: refunds the buyer, less the restocking or try fee you keep. &#x60;refundAs: \&quot;store_credit\&quot;&#x60; refunds it as store credit at your store (plus your return bonus) instead of to the card.
[**createReturn**](ReturnsApi.md#createReturn) | **POST** /v1/returns | Open a return record on an order (rejects if another open return exists).
[**createReturnAccept**](ReturnsApi.md#createReturnAccept) | **POST** /v1/returns/{id}/accept | Accept a Crossly-marketplace return request: a prepaid return label to your return address (the buyer has 14 days to ship), a return record linked to it, and optionally a refund now (refund: { amount? } in dollars; needs orders:refund). Without one, the rest is refunded when the return is delivered. Safe to repeat. Crossposted orders: not_supported_on_platform.
[**createReturnDecline**](ReturnsApi.md#createReturnDecline) | **POST** /v1/returns/{id}/decline | Decline a Crossly-marketplace return request with a reason (required, 8-2000 chars), posted to the buyer as your response. It does not close the request: the buyer can reply or ask Crossly to decide. Not after the label is issued.
[**createReturnLabel**](ReturnsApi.md#createReturnLabel) | **POST** /v1/returns/{id}/label | Buy a prepaid return label for a return record on any order (the order addresses swapped, paid from the shipping wallet). Returns the buyer-shareable label link; sendToBuyer posts it to the buyer through the order messages. A return that has its label returns it (alreadyPurchased).
[**createReturnLabelSend**](ReturnsApi.md#createReturnLabelSend) | **POST** /v1/returns/{id}/label/send | Send a return record&#39;s label link to the buyer through the order messages.
[**getReturn**](ReturnsApi.md#getReturn) | **GET** /v1/returns/{id} | Get one return record.
[**getReturnBackToSelling**](ReturnsApi.md#getReturnBackToSelling) | **GET** /v1/returns/{id}/back-to-selling | What an inspected or restocked return can do next (\&quot;Back to selling\&quot;): relist on the marketplaces it came off (restockPrompt: republish with POST /v1/restock-prompts/{id}/republish), the condition downgrades (apply with the listing bulk update), and whether grading (worth &gt;&#x3D; $100), rentals and wholesale apply. choices lists what applies now. Read-only.
[**getReturnRefundQuote**](ReturnsApi.md#getReturnRefundQuote) | **GET** /v1/returns/{id}/refund-quote | What a refund on this return sends back, in cents: what is left on the order (capCents less refundedCents) less the restocking fee, plus the fee the store return policy would set (policy.percent / policy.cents).
[**listPolicyReturns**](ReturnsApi.md#listPolicyReturns) | **GET** /v1/policy-returns | Returns Crossly buyers opened under your return policy or try at home; filter by orderId.
[**listReturns**](ReturnsApi.md#listReturns) | **GET** /v1/returns | List returns. Default: your return records (the physical-return workflow), status&#x3D;open|closed|&lt;exact&gt;. source&#x3D;request: the OPEN return requests buyers made on the Crossly marketplace, newest first; accept or decline each with POST /v1/returns/{id}/accept | decline.
[**updateReturn**](ReturnsApi.md#updateReturn) | **PATCH** /v1/returns/{id} | Transition return status (received/inspected/restocked) and bump inventory on restock.
[**updateReturnAssignee**](ReturnsApi.md#updateReturnAssignee) | **PATCH** /v1/returns/assignee | Assign many returns to a teammate, round robin across several, or unassign them (null).
[**updateReturnAssigneeById**](ReturnsApi.md#updateReturnAssigneeById) | **PATCH** /v1/returns/{id}/assignee | Assign one return to a teammate, or unassign it (null).


<a name="createPolicyReturnReceived"></a>
# **createPolicyReturnReceived**
> CreatePolicyReturnReceivedResponse createPolicyReturnReceived(id, createPolicyReturnReceivedRequest)

Mark a return received: refunds the buyer, less the restocking or try fee you keep. &#x60;refundAs: \&quot;store_credit\&quot;&#x60; refunds it as store credit at your store (plus your return bonus) instead of to the card.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createPolicyReturnReceivedRequest : CreatePolicyReturnReceivedRequest =  // CreatePolicyReturnReceivedRequest | 
try {
    val result : CreatePolicyReturnReceivedResponse = apiInstance.createPolicyReturnReceived(id, createPolicyReturnReceivedRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#createPolicyReturnReceived")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#createPolicyReturnReceived")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createPolicyReturnReceivedRequest** | **CreatePolicyReturnReceivedRequest**|  | [optional]

### Return type

**CreatePolicyReturnReceivedResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createReturn"></a>
# **createReturn**
> GetReturnResponse createReturn(createReturnRequest)

Open a return record on an order (rejects if another open return exists).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val createReturnRequest : CreateReturnRequest =  // CreateReturnRequest | 
try {
    val result : GetReturnResponse = apiInstance.createReturn(createReturnRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#createReturn")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#createReturn")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createReturnRequest** | **CreateReturnRequest**|  |

### Return type

**GetReturnResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createReturnAccept"></a>
# **createReturnAccept**
> CreateReturnAcceptResponse createReturnAccept(id, createReturnAcceptRequest)

Accept a Crossly-marketplace return request: a prepaid return label to your return address (the buyer has 14 days to ship), a return record linked to it, and optionally a refund now (refund: { amount? } in dollars; needs orders:refund). Without one, the rest is refunded when the return is delivered. Safe to repeat. Crossposted orders: not_supported_on_platform.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createReturnAcceptRequest : CreateReturnAcceptRequest =  // CreateReturnAcceptRequest | 
try {
    val result : CreateReturnAcceptResponse = apiInstance.createReturnAccept(id, createReturnAcceptRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#createReturnAccept")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#createReturnAccept")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createReturnAcceptRequest** | **CreateReturnAcceptRequest**|  | [optional]

### Return type

**CreateReturnAcceptResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createReturnDecline"></a>
# **createReturnDecline**
> ListReturnsItem createReturnDecline(id, createReturnDeclineRequest)

Decline a Crossly-marketplace return request with a reason (required, 8-2000 chars), posted to the buyer as your response. It does not close the request: the buyer can reply or ask Crossly to decide. Not after the label is issued.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createReturnDeclineRequest : CreateReturnDeclineRequest =  // CreateReturnDeclineRequest | 
try {
    val result : ListReturnsItem = apiInstance.createReturnDecline(id, createReturnDeclineRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#createReturnDecline")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#createReturnDecline")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createReturnDeclineRequest** | **CreateReturnDeclineRequest**|  |

### Return type

**ListReturnsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createReturnLabel"></a>
# **createReturnLabel**
> CreateReturnLabelResponse createReturnLabel(id, createReturnLabelRequest)

Buy a prepaid return label for a return record on any order (the order addresses swapped, paid from the shipping wallet). Returns the buyer-shareable label link; sendToBuyer posts it to the buyer through the order messages. A return that has its label returns it (alreadyPurchased).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createReturnLabelRequest : CreateReturnLabelRequest =  // CreateReturnLabelRequest | 
try {
    val result : CreateReturnLabelResponse = apiInstance.createReturnLabel(id, createReturnLabelRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#createReturnLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#createReturnLabel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createReturnLabelRequest** | **CreateReturnLabelRequest**|  | [optional]

### Return type

**CreateReturnLabelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createReturnLabelSend"></a>
# **createReturnLabelSend**
> CreateReturnLabelResponse createReturnLabelSend(id)

Send a return record&#39;s label link to the buyer through the order messages.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateReturnLabelResponse = apiInstance.createReturnLabelSend(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#createReturnLabelSend")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#createReturnLabelSend")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateReturnLabelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getReturn"></a>
# **getReturn**
> GetReturnResponse getReturn(id)

Get one return record.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetReturnResponse = apiInstance.getReturn(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#getReturn")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#getReturn")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetReturnResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getReturnBackToSelling"></a>
# **getReturnBackToSelling**
> GetReturnBackToSellingResponse getReturnBackToSelling(id)

What an inspected or restocked return can do next (\&quot;Back to selling\&quot;): relist on the marketplaces it came off (restockPrompt: republish with POST /v1/restock-prompts/{id}/republish), the condition downgrades (apply with the listing bulk update), and whether grading (worth &gt;&#x3D; $100), rentals and wholesale apply. choices lists what applies now. Read-only.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetReturnBackToSellingResponse = apiInstance.getReturnBackToSelling(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#getReturnBackToSelling")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#getReturnBackToSelling")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetReturnBackToSellingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getReturnRefundQuote"></a>
# **getReturnRefundQuote**
> GetReturnRefundQuoteResponse getReturnRefundQuote(id)

What a refund on this return sends back, in cents: what is left on the order (capCents less refundedCents) less the restocking fee, plus the fee the store return policy would set (policy.percent / policy.cents).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetReturnRefundQuoteResponse = apiInstance.getReturnRefundQuote(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#getReturnRefundQuote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#getReturnRefundQuote")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetReturnRefundQuoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPolicyReturns"></a>
# **listPolicyReturns**
> ListPolicyReturnsResponse listPolicyReturns(orderId)

Returns Crossly buyers opened under your return policy or try at home; filter by orderId.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val orderId : kotlin.String = orderId_example // kotlin.String | 
try {
    val result : ListPolicyReturnsResponse = apiInstance.listPolicyReturns(orderId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#listPolicyReturns")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#listPolicyReturns")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orderId** | **kotlin.String**|  | [optional]

### Return type

**ListPolicyReturnsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listReturns"></a>
# **listReturns**
> ListReturnsResponse listReturns(status, source, page, limit, assignee)

List returns. Default: your return records (the physical-return workflow), status&#x3D;open|closed|&lt;exact&gt;. source&#x3D;request: the OPEN return requests buyers made on the Crossly marketplace, newest first; accept or decline each with POST /v1/returns/{id}/accept | decline.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val status : kotlin.String = status_example // kotlin.String | 'open' (requested … inspected), 'closed' (restocked, damaged, resold, cancelled) or one exact status.
val source : kotlin.String = source_example // kotlin.String | 'request': the open buyer return requests from the Crossly marketplace instead of your return records.
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | Page size, at most 100.
val assignee : kotlin.String = assignee_example // kotlin.String | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id.
try {
    val result : ListReturnsResponse = apiInstance.listReturns(status, source, page, limit, assignee)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#listReturns")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#listReturns")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**| &#39;open&#39; (requested … inspected), &#39;closed&#39; (restocked, damaged, resold, cancelled) or one exact status. | [optional]
 **source** | **kotlin.String**| &#39;request&#39;: the open buyer return requests from the Crossly marketplace instead of your return records. | [optional] [enum: request]
 **page** | **kotlin.Int**|  | [optional] [default to 1]
 **limit** | **kotlin.Int**| Page size, at most 100. | [optional] [default to 25]
 **assignee** | **kotlin.String**| Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | [optional]

### Return type

**ListReturnsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateReturn"></a>
# **updateReturn**
> GetReturnResponse updateReturn(id, updateReturnRequest)

Transition return status (received/inspected/restocked) and bump inventory on restock.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateReturnRequest : UpdateReturnRequest =  // UpdateReturnRequest | 
try {
    val result : GetReturnResponse = apiInstance.updateReturn(id, updateReturnRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#updateReturn")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#updateReturn")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateReturnRequest** | **UpdateReturnRequest**|  |

### Return type

**GetReturnResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateReturnAssignee"></a>
# **updateReturnAssignee**
> UpdateOrderAssigneeResponse updateReturnAssignee()

Assign many returns to a teammate, round robin across several, or unassign them (null).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
try {
    val result : UpdateOrderAssigneeResponse = apiInstance.updateReturnAssignee()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#updateReturnAssignee")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#updateReturnAssignee")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**UpdateOrderAssigneeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateReturnAssigneeById"></a>
# **updateReturnAssigneeById**
> UpdateOrderAssigneeByIdResponse updateReturnAssigneeById(id)

Assign one return to a teammate, or unassign it (null).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ReturnsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : UpdateOrderAssigneeByIdResponse = apiInstance.updateReturnAssigneeById(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ReturnsApi#updateReturnAssigneeById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ReturnsApi#updateReturnAssigneeById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**UpdateOrderAssigneeByIdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


# GradingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createGradingRunReserve**](GradingApi.md#createGradingRunReserve) | **POST** /v1/grading/runs/{id}/reserve | Hold a slot in a Grading Run. Free now; charged on your saved card only if the run locks. Full-access token and Idempotency-Key required.
[**createGradingSubmissionCancel**](GradingApi.md#createGradingSubmissionCancel) | **POST** /v1/grading/submissions/{id}/cancel | Pull a reserved card out of its run. Only while it is reserved; nothing was charged.
[**createGradingSubmissionShipped**](GradingApi.md#createGradingSubmissionShipped) | **POST** /v1/grading/submissions/{id}/shipped | Say you mailed a charged card to the hub, with optional tracking.
[**createGradingVerifyCert**](GradingApi.md#createGradingVerifyCert) | **POST** /v1/grading/verify-cert | Look a cert number up with its grader. found&#x3D;false when the grader has no record.
[**createVaultMarketGradingOrder**](GradingApi.md#createVaultMarketGradingOrder) | **POST** /v1/vault-markets/grading/orders | Start a grading submission: cards (vault units or inventory items) to one grader at one service. Priced from the price book; vault units are held. Nothing is charged until you pay.
[**createVaultMarketGradingOrderCancel**](GradingApi.md#createVaultMarketGradingOrderCancel) | **POST** /v1/vault-markets/grading/orders/{id}/cancel | Cancel a draft submission; its vault units go back on their shelf. A paid submission cannot be cancelled here.
[**createVaultMarketGradingOrderPay**](GradingApi.md#createVaultMarketGradingOrderPay) | **POST** /v1/vault-markets/grading/orders/{id}/pay | Pay for a draft submission. savedCard: true charges your saved card (paid, or requires_action with a client secret for 3-D Secure). Full-access token and Idempotency-Key required.
[**createVaultMarketGradingOrderPayConfirm**](GradingApi.md#createVaultMarketGradingOrderPayConfirm) | **POST** /v1/vault-markets/grading/orders/{id}/pay/confirm | After a 3-D Secure step or a card form: confirm the PaymentIntent with Stripe and mark the submission paid.
[**getGradingPriceBook**](GradingApi.md#getGradingPriceBook) | **GET** /v1/grading/price-book | The grading price book: every grader, its services (per-card price, minimum cards, max declared value, turnaround) and add-ons, plus Crossly handling. The same data the dashboard prices from.
[**getGradingSetting**](GradingApi.md#getGradingSetting) | **GET** /v1/grading/settings | Your grading defaults: defaultGrader (null &#x3D; ask each time), defaultMissMode (roll_over | release, if a run does not fill), defaultReturnMode (always vault: every graded card goes into your vault) and defaultPrescreen.
[**getGradingWorth**](GradingApi.md#getGradingWorth) | **GET** /v1/grading/worth/{inventoryItemId} | Worth grading? Raw value vs what each grade is worth at each grader, against the cost. Never predicts the grade.
[**getVaultMarketGradingOrder**](GradingApi.md#getVaultMarketGradingOrder) | **GET** /v1/vault-markets/grading/orders/{id} | One grading submission: its timeline, every card with its grade, cert number and photos, the costs and the tracking.
[**listGradingRateCard**](GradingApi.md#listGradingRateCard) | **GET** /v1/grading/rate-card | Every grader and tier Crossly can send to, with the per-card price in cents (null &#x3D; paused at the grader).
[**listGradingRuns**](GradingApi.md#listGradingRuns) | **GET** /v1/grading/runs | Grading Runs taking reservations now, soonest cutoff first. meta.open is false while runs are switched off.
[**listGradingSubmissions**](GradingApi.md#listGradingSubmissions) | **GET** /v1/grading/submissions | Your cards out for grading (runs and Direct), newest first. active&#x3D;1 keeps only the ones still in flight.
[**listVaultMarketGradingCandidates**](GradingApi.md#listVaultMarketGradingCandidates) | **GET** /v1/vault-markets/grading/candidates | What you can send to grading: raw units already in your vault and inventory items, each with a declared value to start from and the reason when one cannot go.
[**listVaultMarketGradingOrders**](GradingApi.md#listVaultMarketGradingOrders) | **GET** /v1/vault-markets/grading/orders | Your grading submissions, newest first. Filter by status, active, grader, tier and dates; q searches the number, card names and cert numbers.
[**updateGradingSetting**](GradingApi.md#updateGradingSetting) | **PUT** /v1/grading/settings | Change your grading defaults (any of defaultGrader, defaultMissMode, defaultPrescreen; defaultReturnMode is always vault, and an old \&quot;return\&quot; is saved as vault). Logged to Activity. Returns the saved defaults.


<a name="createGradingRunReserve"></a>
# **createGradingRunReserve**
> IdResponse createGradingRunReserve(id, createGradingRunReserveRequest)

Hold a slot in a Grading Run. Free now; charged on your saved card only if the run locks. Full-access token and Idempotency-Key required.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val id : kotlin.String = id_example // kotlin.String | 
val createGradingRunReserveRequest : CreateGradingRunReserveRequest =  // CreateGradingRunReserveRequest | 
try {
    val result : IdResponse = apiInstance.createGradingRunReserve(id, createGradingRunReserveRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#createGradingRunReserve")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#createGradingRunReserve")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createGradingRunReserveRequest** | **CreateGradingRunReserveRequest**|  | [optional]

### Return type

**IdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createGradingSubmissionCancel"></a>
# **createGradingSubmissionCancel**
> OkResponse createGradingSubmissionCancel(id)

Pull a reserved card out of its run. Only while it is reserved; nothing was charged.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : OkResponse = apiInstance.createGradingSubmissionCancel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#createGradingSubmissionCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#createGradingSubmissionCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createGradingSubmissionShipped"></a>
# **createGradingSubmissionShipped**
> OkResponse createGradingSubmissionShipped(id, createGradingSubmissionShippedRequest)

Say you mailed a charged card to the hub, with optional tracking.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val id : kotlin.String = id_example // kotlin.String | 
val createGradingSubmissionShippedRequest : CreateGradingSubmissionShippedRequest =  // CreateGradingSubmissionShippedRequest | 
try {
    val result : OkResponse = apiInstance.createGradingSubmissionShipped(id, createGradingSubmissionShippedRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#createGradingSubmissionShipped")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#createGradingSubmissionShipped")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createGradingSubmissionShippedRequest** | **CreateGradingSubmissionShippedRequest**|  | [optional]

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createGradingVerifyCert"></a>
# **createGradingVerifyCert**
> CreateGradingVerifyCertResponse createGradingVerifyCert(createGradingVerifyCertRequest)

Look a cert number up with its grader. found&#x3D;false when the grader has no record.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val createGradingVerifyCertRequest : CreateGradingVerifyCertRequest =  // CreateGradingVerifyCertRequest | 
try {
    val result : CreateGradingVerifyCertResponse = apiInstance.createGradingVerifyCert(createGradingVerifyCertRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#createGradingVerifyCert")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#createGradingVerifyCert")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createGradingVerifyCertRequest** | **CreateGradingVerifyCertRequest**|  | [optional]

### Return type

**CreateGradingVerifyCertResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVaultMarketGradingOrder"></a>
# **createVaultMarketGradingOrder**
> CreateVaultMarketGradingOrderResponse createVaultMarketGradingOrder(createVaultMarketGradingOrderRequest)

Start a grading submission: cards (vault units or inventory items) to one grader at one service. Priced from the price book; vault units are held. Nothing is charged until you pay.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val createVaultMarketGradingOrderRequest : CreateVaultMarketGradingOrderRequest =  // CreateVaultMarketGradingOrderRequest | 
try {
    val result : CreateVaultMarketGradingOrderResponse = apiInstance.createVaultMarketGradingOrder(createVaultMarketGradingOrderRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#createVaultMarketGradingOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#createVaultMarketGradingOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVaultMarketGradingOrderRequest** | **CreateVaultMarketGradingOrderRequest**|  | [optional]

### Return type

**CreateVaultMarketGradingOrderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVaultMarketGradingOrderCancel"></a>
# **createVaultMarketGradingOrderCancel**
> StatusResponse createVaultMarketGradingOrderCancel(id)

Cancel a draft submission; its vault units go back on their shelf. A paid submission cannot be cancelled here.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : StatusResponse = apiInstance.createVaultMarketGradingOrderCancel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#createVaultMarketGradingOrderCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#createVaultMarketGradingOrderCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**StatusResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createVaultMarketGradingOrderPay"></a>
# **createVaultMarketGradingOrderPay**
> CreateVaultMarketGradingOrderPayResponse createVaultMarketGradingOrderPay(id, createVaultMarketGradingOrderPayRequest)

Pay for a draft submission. savedCard: true charges your saved card (paid, or requires_action with a client secret for 3-D Secure). Full-access token and Idempotency-Key required.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val id : kotlin.String = id_example // kotlin.String | 
val createVaultMarketGradingOrderPayRequest : CreateVaultMarketGradingOrderPayRequest =  // CreateVaultMarketGradingOrderPayRequest | 
try {
    val result : CreateVaultMarketGradingOrderPayResponse = apiInstance.createVaultMarketGradingOrderPay(id, createVaultMarketGradingOrderPayRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#createVaultMarketGradingOrderPay")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#createVaultMarketGradingOrderPay")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createVaultMarketGradingOrderPayRequest** | **CreateVaultMarketGradingOrderPayRequest**|  | [optional]

### Return type

**CreateVaultMarketGradingOrderPayResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVaultMarketGradingOrderPayConfirm"></a>
# **createVaultMarketGradingOrderPayConfirm**
> StatusResponse createVaultMarketGradingOrderPayConfirm(id, createVaultMarketGradingOrderPayConfirmRequest)

After a 3-D Secure step or a card form: confirm the PaymentIntent with Stripe and mark the submission paid.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val id : kotlin.String = id_example // kotlin.String | 
val createVaultMarketGradingOrderPayConfirmRequest : CreateVaultMarketGradingOrderPayConfirmRequest =  // CreateVaultMarketGradingOrderPayConfirmRequest | 
try {
    val result : StatusResponse = apiInstance.createVaultMarketGradingOrderPayConfirm(id, createVaultMarketGradingOrderPayConfirmRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#createVaultMarketGradingOrderPayConfirm")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#createVaultMarketGradingOrderPayConfirm")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createVaultMarketGradingOrderPayConfirmRequest** | **CreateVaultMarketGradingOrderPayConfirmRequest**|  | [optional]

### Return type

**StatusResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getGradingPriceBook"></a>
# **getGradingPriceBook**
> GetGradingPriceBookResponse getGradingPriceBook()

The grading price book: every grader, its services (per-card price, minimum cards, max declared value, turnaround) and add-ons, plus Crossly handling. The same data the dashboard prices from.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
try {
    val result : GetGradingPriceBookResponse = apiInstance.getGradingPriceBook()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#getGradingPriceBook")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#getGradingPriceBook")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetGradingPriceBookResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getGradingSetting"></a>
# **getGradingSetting**
> GetGradingSettingResponse getGradingSetting()

Your grading defaults: defaultGrader (null &#x3D; ask each time), defaultMissMode (roll_over | release, if a run does not fill), defaultReturnMode (always vault: every graded card goes into your vault) and defaultPrescreen.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
try {
    val result : GetGradingSettingResponse = apiInstance.getGradingSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#getGradingSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#getGradingSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetGradingSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getGradingWorth"></a>
# **getGradingWorth**
> GetGradingWorthResponse getGradingWorth(inventoryItemId)

Worth grading? Raw value vs what each grade is worth at each grader, against the cost. Never predicts the grade.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val inventoryItemId : kotlin.String = inventoryItemId_example // kotlin.String | 
try {
    val result : GetGradingWorthResponse = apiInstance.getGradingWorth(inventoryItemId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#getGradingWorth")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#getGradingWorth")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inventoryItemId** | **kotlin.String**|  |

### Return type

**GetGradingWorthResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getVaultMarketGradingOrder"></a>
# **getVaultMarketGradingOrder**
> GetVaultMarketGradingOrderResponse getVaultMarketGradingOrder(id)

One grading submission: its timeline, every card with its grade, cert number and photos, the costs and the tracking.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetVaultMarketGradingOrderResponse = apiInstance.getVaultMarketGradingOrder(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#getVaultMarketGradingOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#getVaultMarketGradingOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetVaultMarketGradingOrderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listGradingRateCard"></a>
# **listGradingRateCard**
> ListGradingRateCardResponse listGradingRateCard()

Every grader and tier Crossly can send to, with the per-card price in cents (null &#x3D; paused at the grader).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
try {
    val result : ListGradingRateCardResponse = apiInstance.listGradingRateCard()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#listGradingRateCard")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#listGradingRateCard")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListGradingRateCardResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listGradingRuns"></a>
# **listGradingRuns**
> ListGradingRunsResponse listGradingRuns()

Grading Runs taking reservations now, soonest cutoff first. meta.open is false while runs are switched off.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
try {
    val result : ListGradingRunsResponse = apiInstance.listGradingRuns()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#listGradingRuns")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#listGradingRuns")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListGradingRunsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listGradingSubmissions"></a>
# **listGradingSubmissions**
> ListGradingSubmissionsResponse listGradingSubmissions(active)

Your cards out for grading (runs and Direct), newest first. active&#x3D;1 keeps only the ones still in flight.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val active : kotlin.String = active_example // kotlin.String | Only cards that have not finished.
try {
    val result : ListGradingSubmissionsResponse = apiInstance.listGradingSubmissions(active)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#listGradingSubmissions")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#listGradingSubmissions")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **active** | **kotlin.String**| Only cards that have not finished. | [optional] [enum: 0, 1, true, false]

### Return type

**ListGradingSubmissionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listVaultMarketGradingCandidates"></a>
# **listVaultMarketGradingCandidates**
> ListVaultMarketGradingCandidatesResponse listVaultMarketGradingCandidates(q)

What you can send to grading: raw units already in your vault and inventory items, each with a declared value to start from and the reason when one cannot go.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val q : kotlin.String = q_example // kotlin.String | 
try {
    val result : ListVaultMarketGradingCandidatesResponse = apiInstance.listVaultMarketGradingCandidates(q)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#listVaultMarketGradingCandidates")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#listVaultMarketGradingCandidates")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]

### Return type

**ListVaultMarketGradingCandidatesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listVaultMarketGradingOrders"></a>
# **listVaultMarketGradingOrders**
> ListVaultMarketGradingOrdersResponse listVaultMarketGradingOrders(status, active, grader, tier, q, from, to, limit, offset)

Your grading submissions, newest first. Filter by status, active, grader, tier and dates; q searches the number, card names and cert numbers.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val status : kotlin.String = status_example // kotlin.String | 
val active : kotlin.String = active_example // kotlin.String | 
val grader : kotlin.String = grader_example // kotlin.String | 
val tier : kotlin.String = tier_example // kotlin.String | 
val q : kotlin.String = q_example // kotlin.String | 
val from : kotlin.String = from_example // kotlin.String | 
val to : kotlin.String = to_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val offset : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListVaultMarketGradingOrdersResponse = apiInstance.listVaultMarketGradingOrders(status, active, grader, tier, q, from, to, limit, offset)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#listVaultMarketGradingOrders")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#listVaultMarketGradingOrders")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**|  | [optional] [enum: draft, grading, cancelled, paid, received, graded, returned, shipped_to_grader]
 **active** | **kotlin.String**|  | [optional] [enum: 0, 1, true, false]
 **grader** | **kotlin.String**|  | [optional]
 **tier** | **kotlin.String**|  | [optional]
 **q** | **kotlin.String**|  | [optional]
 **from** | **kotlin.String**|  | [optional]
 **to** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **offset** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListVaultMarketGradingOrdersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateGradingSetting"></a>
# **updateGradingSetting**
> GetGradingSettingResponse updateGradingSetting(updateGradingSettingRequest)

Change your grading defaults (any of defaultGrader, defaultMissMode, defaultPrescreen; defaultReturnMode is always vault, and an old \&quot;return\&quot; is saved as vault). Logged to Activity. Returns the saved defaults.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = GradingApi()
val updateGradingSettingRequest : UpdateGradingSettingRequest =  // UpdateGradingSettingRequest | 
try {
    val result : GetGradingSettingResponse = apiInstance.updateGradingSetting(updateGradingSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GradingApi#updateGradingSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GradingApi#updateGradingSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateGradingSettingRequest** | **UpdateGradingSettingRequest**|  | [optional]

### Return type

**GetGradingSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


# BillingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createBillingUpgrade**](BillingApi.md#createBillingUpgrade) | **POST** /v1/billing/upgrade | Start an upgrade of a store&#39;s plan.
[**getBillingUsage**](BillingApi.md#getBillingUsage) | **GET** /v1/billing/usage | A store&#39;s plan and its usage against the plan&#39;s limits (used of limit, per metered limit).
[**getBillingUsagePolicy**](BillingApi.md#getBillingUsagePolicy) | **GET** /v1/billing/usage-policy | A store&#39;s usage policy: what happens at 100% of a monthly plan limit.
[**listBillingAppAllowances**](BillingApi.md#listBillingAppAllowances) | **GET** /v1/billing/app-allowances | Your listing allowances through OAuth apps (used of limit, per app, with its platform scope).
[**listBillingInvoices**](BillingApi.md#listBillingInvoices) | **GET** /v1/billing/invoices | List a store&#39;s plan invoices, newest first, with search and filters.
[**listBillingPlans**](BillingApi.md#listBillingPlans) | **GET** /v1/billing/plans | List the plans with their prices, limits and features.
[**updateBillingUsagePolicy**](BillingApi.md#updateBillingUsagePolicy) | **PUT** /v1/billing/usage-policy | Set a store&#39;s usage policy: what happens at 100% of a monthly plan limit.


<a name="createBillingUpgrade"></a>
# **createBillingUpgrade**
> CreateBillingUpgradeResponse createBillingUpgrade(createBillingUpgradeRequest)

Start an upgrade of a store&#39;s plan.

Returns a Stripe Checkout URL. Nothing is charged by this call — a person completes the payment. Downgrades and cancellation are not available to a token at all; they stay with the account owner. Every store has its own plan: the store is &#x60;X-Storefront-Id&#x60; (omitted: the default store). A store already on a plan answers 409 (change it in Billing); a store sharing a grandfathered plan can pass &#x60;separate: true&#x60; to take its own.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BillingApi()
val createBillingUpgradeRequest : CreateBillingUpgradeRequest =  // CreateBillingUpgradeRequest | 
try {
    val result : CreateBillingUpgradeResponse = apiInstance.createBillingUpgrade(createBillingUpgradeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BillingApi#createBillingUpgrade")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BillingApi#createBillingUpgrade")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createBillingUpgradeRequest** | **CreateBillingUpgradeRequest**|  |

### Return type

**CreateBillingUpgradeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getBillingUsage"></a>
# **getBillingUsage**
> GetBillingUsageResponse getBillingUsage()

A store&#39;s plan and its usage against the plan&#39;s limits (used of limit, per metered limit).

The store is &#x60;X-Storefront-Id&#x60; (omitted: the default store). &#x60;pooled&#x60; is true when one plan covers several stores and its limits are shared by them; &#x60;used&#x60; is then the sum across those stores. A null &#x60;limit&#x60; means no cap. &#x60;upgradeTier&#x60; is the cheapest plan that raises a limit; &#x60;resetsAt&#x60; is when a monthly count starts again (null for a standing count). A teammate&#39;s token needs a billing grant on that store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BillingApi()
try {
    val result : GetBillingUsageResponse = apiInstance.getBillingUsage()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BillingApi#getBillingUsage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BillingApi#getBillingUsage")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetBillingUsageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getBillingUsagePolicy"></a>
# **getBillingUsagePolicy**
> GetBillingUsagePolicyResponse getBillingUsagePolicy()

A store&#39;s usage policy: what happens at 100% of a monthly plan limit.

&#x60;atLimit&#x60; is &#x60;notify&#x60; (tell me only, the default) or &#x60;pause_low_priority&#x60; (workflows tagged &#x60;low-priority&#x60; wait until the monthly count resets or the limit goes up). &#x60;pausedUntil&#x60; is set while they are held, with the limit that caused it in &#x60;pausedBy&#x60;. The store is &#x60;X-Storefront-Id&#x60; (omitted: the default store).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BillingApi()
try {
    val result : GetBillingUsagePolicyResponse = apiInstance.getBillingUsagePolicy()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BillingApi#getBillingUsagePolicy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BillingApi#getBillingUsagePolicy")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetBillingUsagePolicyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listBillingAppAllowances"></a>
# **listBillingAppAllowances**
> ListBillingAppAllowancesResponse listBillingAppAllowances()

Your listing allowances through OAuth apps (used of limit, per app, with its platform scope).

Staff can let an OAuth app list above a seller&#39;s plan, counted apart from the plan&#39;s itemsPerMonth and only on the allowance&#39;s platforms. &#x60;label&#x60; is the sentence to show (12 of 10,000 managed by Infinity; ... this month via Infinity (resets Dec 1); or counts toward your plan for limitMode shared).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BillingApi()
try {
    val result : ListBillingAppAllowancesResponse = apiInstance.listBillingAppAllowances()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BillingApi#listBillingAppAllowances")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BillingApi#listBillingAppAllowances")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListBillingAppAllowancesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listBillingInvoices"></a>
# **listBillingInvoices**
> ListBillingInvoicesResponse listBillingInvoices(cursor, status, from, to, min, max, q, limit)

List a store&#39;s plan invoices, newest first, with search and filters.

The store is &#x60;X-Storefront-Id&#x60; (omitted: the default store). Filters: &#x60;status&#x60;, &#x60;from&#x60;/&#x60;to&#x60; (YYYY-MM-DD, inclusive, UTC), &#x60;min&#x60;/&#x60;max&#x60; (amount in cents), &#x60;q&#x60; (part of the invoice number). Paged by &#x60;cursor&#x60;: pass &#x60;pagination.nextCursor&#x60; (also in &#x60;meta.nextCursor&#x60;) of the previous page; null means the last page. Amounts are cents in &#x60;currency&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BillingApi()
val cursor : kotlin.String = cursor_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
val from : kotlin.String = from_example // kotlin.String | 
val to : kotlin.String = to_example // kotlin.String | 
val min : kotlin.Int = 56 // kotlin.Int | 
val max : kotlin.Int = 56 // kotlin.Int | 
val q : kotlin.String = q_example // kotlin.String | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListBillingInvoicesResponse = apiInstance.listBillingInvoices(cursor, status, from, to, min, max, q, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BillingApi#listBillingInvoices")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BillingApi#listBillingInvoices")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional] [enum: draft, open, paid, uncollectible, void]
 **from** | **kotlin.String**|  | [optional]
 **to** | **kotlin.String**|  | [optional]
 **min** | **kotlin.Int**|  | [optional]
 **max** | **kotlin.Int**|  | [optional]
 **q** | **kotlin.String**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional] [default to 25]

### Return type

**ListBillingInvoicesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listBillingPlans"></a>
# **listBillingPlans**
> ListBillingPlansResponse listBillingPlans()

List the plans with their prices, limits and features.

Prices are the Stripe Prices checkout charges (whole USD). A null limit means no cap.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BillingApi()
try {
    val result : ListBillingPlansResponse = apiInstance.listBillingPlans()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BillingApi#listBillingPlans")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BillingApi#listBillingPlans")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListBillingPlansResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateBillingUsagePolicy"></a>
# **updateBillingUsagePolicy**
> GetBillingUsagePolicyResponse updateBillingUsagePolicy(updateBillingUsagePolicyRequest)

Set a store&#39;s usage policy: what happens at 100% of a monthly plan limit.

&#x60;notify&#x60; tells the seller only (75%, 90% and 100% notices and the &#x60;billing.usage_threshold&#x60; event); &#x60;pause_low_priority&#x60; also holds workflows tagged &#x60;low-priority&#x60; until the count resets on the 1st or the limit goes up. Switching to &#x60;notify&#x60; releases a hold at once. The store is &#x60;X-Storefront-Id&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BillingApi()
val updateBillingUsagePolicyRequest : UpdateBillingUsagePolicyRequest =  // UpdateBillingUsagePolicyRequest | 
try {
    val result : GetBillingUsagePolicyResponse = apiInstance.updateBillingUsagePolicy(updateBillingUsagePolicyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BillingApi#updateBillingUsagePolicy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BillingApi#updateBillingUsagePolicy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateBillingUsagePolicyRequest** | **UpdateBillingUsagePolicyRequest**|  |

### Return type

**GetBillingUsagePolicyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


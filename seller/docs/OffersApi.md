# OffersApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createOfferRespond**](OffersApi.md#createOfferRespond) | **POST** /v1/offers/{id}/respond | Accept, decline, or counter a buyer offer on a Crossly marketplace listing. The response carries floorCents and floorSource (listing | item | break_even | null): your floor for that listing, null for a bundle.
[**createOfferRule**](OffersApi.md#createOfferRule) | **POST** /v1/offer-rules | Make offer rules for a marketplace.
[**createOfferRuleCopy**](OffersApi.md#createOfferRuleCopy) | **POST** /v1/offer-rules/{id}/copy | Copy offer rules to other marketplaces.
[**createOfferRuleRunNow**](OffersApi.md#createOfferRuleRunNow) | **POST** /v1/offer-rules/run-now | Run the offer rules now on the open incoming offers: a preview, or with &#x60;confirm: true&#x60; the answers.
[**deleteOfferRule**](OffersApi.md#deleteOfferRule) | **DELETE** /v1/offer-rules/{id} | Remove offer rules. Their past runs stay in the workflow history.
[**getListingOfferFloor**](OffersApi.md#getListingOfferFloor) | **GET** /v1/listings/{id}/offer-floor | The lowest price an offer may be accepted or countered at for this listing on a platform: grossCents, origin (listing | item | break_even | null), text, and the same as floorCents + floorSource.
[**getOffer**](OffersApi.md#getOffer) | **GET** /v1/offers | List buyer offers on your Crossly marketplace listings, including bundles.
[**getOfferRule**](OffersApi.md#getOfferRule) | **GET** /v1/offer-rules/{id} | One offer rule set.
[**listOfferRuleActivity**](OffersApi.md#listOfferRuleActivity) | **GET** /v1/offer-rules/activity | What the offer rules did, newest first: one row per like or watch, with the offer sent or why it was skipped.
[**listOfferRules**](OffersApi.md#listOfferRules) | **GET** /v1/offer-rules | List offer rules: one rule set per marketplace with its price bands, exclusions, delay and follow-ups.
[**updateOfferRule**](OffersApi.md#updateOfferRule) | **PATCH** /v1/offer-rules/{id} | Change offer rules (name, the whole config) or turn them on / off with &#x60;active&#x60;.


<a name="createOfferRespond"></a>
# **createOfferRespond**
> CreateOfferRespondResponse createOfferRespond(id, createOfferRespondRequest)

Accept, decline, or counter a buyer offer on a Crossly marketplace listing. The response carries floorCents and floorSource (listing | item | break_even | null): your floor for that listing, null for a bundle.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
val id : kotlin.String = id_example // kotlin.String | Offer UUID.
val createOfferRespondRequest : CreateOfferRespondRequest =  // CreateOfferRespondRequest | 
try {
    val result : CreateOfferRespondResponse = apiInstance.createOfferRespond(id, createOfferRespondRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#createOfferRespond")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#createOfferRespond")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**| Offer UUID. |
 **createOfferRespondRequest** | **CreateOfferRespondRequest**|  |

### Return type

**CreateOfferRespondResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOfferRule"></a>
# **createOfferRule**
> CreateOfferRuleResponse createOfferRule(createOfferRuleRequest)

Make offer rules for a marketplace.

Bands are price ranges in cents (&#x60;toCents&#x60; exclusive, null &#x3D; unlimited on the last band) with a discount each; &#x60;basis&#x60; \&quot;original\&quot; prices the band and the offer off the listing&#39;s first recorded price. Every offer respects the seller&#39;s offer floor. 400 with the reason when bands overlap, a follow-up comes sooner than the marketplace allows or the total discount is too deep; 409 &#x60;offer_rule_set_exists&#x60; when the marketplace already has rules in this store; 402 at the plan&#39;s automation limit.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
val createOfferRuleRequest : CreateOfferRuleRequest =  // CreateOfferRuleRequest | 
try {
    val result : CreateOfferRuleResponse = apiInstance.createOfferRule(createOfferRuleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#createOfferRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#createOfferRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOfferRuleRequest** | **CreateOfferRuleRequest**|  | [optional]

### Return type

**CreateOfferRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOfferRuleCopy"></a>
# **createOfferRuleCopy**
> CreateOfferRuleCopyResponse createOfferRuleCopy(id, createOfferRuleCopyRequest)

Copy offer rules to other marketplaces.

Each platform reports &#x60;created&#x60; (new rules, off), &#x60;updated&#x60; (with overwrite), &#x60;exists&#x60;, &#x60;unsupported&#x60; or &#x60;invalid&#x60; (with the reason: e.g. a follow-up sooner than that marketplace allows).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
val id : kotlin.String = id_example // kotlin.String | 
val createOfferRuleCopyRequest : CreateOfferRuleCopyRequest =  // CreateOfferRuleCopyRequest | 
try {
    val result : CreateOfferRuleCopyResponse = apiInstance.createOfferRuleCopy(id, createOfferRuleCopyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#createOfferRuleCopy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#createOfferRuleCopy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createOfferRuleCopyRequest** | **CreateOfferRuleCopyRequest**|  | [optional]

### Return type

**CreateOfferRuleCopyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOfferRuleRunNow"></a>
# **createOfferRuleRunNow**
> CreateOfferRuleRunNowResponse createOfferRuleRunNow(createOfferRuleRunNowRequest)

Run the offer rules now on the open incoming offers: a preview, or with &#x60;confirm: true&#x60; the answers.

Each open offer (a thread with a pending offer; &#x60;conversationIds&#x60; narrows it, at most 50 per call) is answered by the seller’s active \&quot;Answer offers automatically\&quot; workflow steps, with the seller’s offer floor and break-even guard. Without &#x60;confirm&#x60; nothing is sent: &#x60;results&#x60; says per offer what would happen (&#x60;action&#x60; accept, counter at &#x60;counterCents&#x60;, decline, or none with the &#x60;reason&#x60;). With &#x60;confirm: true&#x60; the answers go to the marketplaces and &#x60;sent&#x60; says which went out.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
val createOfferRuleRunNowRequest : CreateOfferRuleRunNowRequest =  // CreateOfferRuleRunNowRequest | 
try {
    val result : CreateOfferRuleRunNowResponse = apiInstance.createOfferRuleRunNow(createOfferRuleRunNowRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#createOfferRuleRunNow")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#createOfferRuleRunNow")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOfferRuleRunNowRequest** | **CreateOfferRuleRunNowRequest**|  | [optional]

### Return type

**CreateOfferRuleRunNowResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteOfferRule"></a>
# **deleteOfferRule**
> DeleteStoryResponse deleteOfferRule(id)

Remove offer rules. Their past runs stay in the workflow history.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteStoryResponse = apiInstance.deleteOfferRule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#deleteOfferRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#deleteOfferRule")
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

<a name="getListingOfferFloor"></a>
# **getListingOfferFloor**
> GetListingOfferFloorResponse getListingOfferFloor(id, platform)

The lowest price an offer may be accepted or countered at for this listing on a platform: grossCents, origin (listing | item | break_even | null), text, and the same as floorCents + floorSource.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val platform : kotlin.String = platform_example // kotlin.String | 
try {
    val result : GetListingOfferFloorResponse = apiInstance.getListingOfferFloor(id, platform)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#getListingOfferFloor")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#getListingOfferFloor")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **platform** | **kotlin.String**|  |

### Return type

**GetListingOfferFloorResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOffer"></a>
# **getOffer**
> GetOfferResponse getOffer(status, limit)

List buyer offers on your Crossly marketplace listings, including bundles.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
val status : kotlin.String = status_example // kotlin.String | Filter to one status. Omit for all.
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : GetOfferResponse = apiInstance.getOffer(status, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#getOffer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#getOffer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**| Filter to one status. Omit for all. | [optional] [enum: pending, accepted, declined, countered, expired, withdrawn]
 **limit** | **kotlin.Int**|  | [optional] [default to 50]

### Return type

**GetOfferResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOfferRule"></a>
# **getOfferRule**
> GetOfferRuleResponse getOfferRule(id)

One offer rule set.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetOfferRuleResponse = apiInstance.getOfferRule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#getOfferRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#getOfferRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetOfferRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listOfferRuleActivity"></a>
# **listOfferRuleActivity**
> ListOfferRuleActivityResponse listOfferRuleActivity(ruleSetId, limit)

What the offer rules did, newest first: one row per like or watch, with the offer sent or why it was skipped.

&#x60;outcome&#x60; is sent, skipped, waiting or failed; &#x60;step&#x60; names the check that decided it and &#x60;reason&#x60; says why in plain words (an excluded condition, outside every band, under the floor, offered recently…).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
val ruleSetId : kotlin.String = ruleSetId_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListOfferRuleActivityResponse = apiInstance.listOfferRuleActivity(ruleSetId, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#listOfferRuleActivity")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#listOfferRuleActivity")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ruleSetId** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListOfferRuleActivityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listOfferRules"></a>
# **listOfferRules**
> ListOfferRulesResponse listOfferRules()

List offer rules: one rule set per marketplace with its price bands, exclusions, delay and follow-ups.

&#x60;active&#x60; is the rule set&#39;s workflow switch. &#x60;meta.platforms&#x60; lists the marketplaces a rule set can be made for, who it offers to there (&#x60;likers&#x60; or &#x60;watchers&#x60;), the shortest follow-up gap and the deepest total discount.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
try {
    val result : ListOfferRulesResponse = apiInstance.listOfferRules()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#listOfferRules")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#listOfferRules")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListOfferRulesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateOfferRule"></a>
# **updateOfferRule**
> CreateOfferRuleResponse updateOfferRule(id, updateOfferRuleRequest)

Change offer rules (name, the whole config) or turn them on / off with &#x60;active&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OffersApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateOfferRuleRequest : UpdateOfferRuleRequest =  // UpdateOfferRuleRequest | 
try {
    val result : CreateOfferRuleResponse = apiInstance.updateOfferRule(id, updateOfferRuleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OffersApi#updateOfferRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OffersApi#updateOfferRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateOfferRuleRequest** | **UpdateOfferRuleRequest**|  | [optional]

### Return type

**CreateOfferRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


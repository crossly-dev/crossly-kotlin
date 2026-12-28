# BrandingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createBrandingDrop**](BrandingApi.md#createBrandingDrop) | **POST** /v1/branding/drops | Create a drop as a draft. &#x60;config&#x60; is the full drop config (what, where: shop|world|live|storefront|featured, format, access, limits, pricing, schedule, promotion, fulfilment, release {platforms, crosslyLeadMinutes, endRule delist|keep|reprice, repriceCents}: drop everywhere). Returns rule problems to fix before publishing. The drop carries releasePlatforms; one drop read also carries releases (per-marketplace state).
[**createBrandingDropControl**](BrandingApi.md#createBrandingDropControl) | **POST** /v1/branding/drops/{id}/controls/{control} | Live controls: pause, resume, extend (body endsAt), release-wave, end, draw (raffle).
[**createBrandingDropPublish**](BrandingApi.md#createBrandingDropPublish) | **POST** /v1/branding/drops/{id}/publish | Publish: scheduled, or pending_review for a brand partner without self-publish. Brand partners need a verified business on Stripe (403 business_verification_required).
[**createBrandingDropReleaseRetry**](BrandingApi.md#createBrandingDropReleaseRetry) | **POST** /v1/branding/drops/{id}/releases/{platform}/retry | Drop everywhere: resend one marketplace&#39;s failed publishes of a released drop (config.release.platforms). Only listings not already selling there are sent. The drop&#39;s &#x60;releases&#x60; rows show each marketplace&#39;s state. 409 before the marketplaces&#39; turn or after the drop is over.
[**createBrandingDropRestockRun**](BrandingApi.md#createBrandingDropRestockRun) | **POST** /v1/branding/drops/{id}/restock-run | Restock run for a sold-out or ended drop: a link-only group buy on one of its restocked listings ({ platformListingId?, tiers, goalQty?, minQtyToProceed?, perBuyerMax?, days?, paymentMode?, priorityHours?, title?, description?, shareCopy? }). Waitlisted, raffle-losing and notify entrants of the drop are told and join first for priorityHours. One run per drop (409 after).
[**createBrandingEventCancel**](BrandingApi.md#createBrandingEventCancel) | **POST** /v1/branding/events/{id}/cancel | Cancel a published event with the reason attendees see.
[**createBrandingEventCheckIn**](BrandingApi.md#createBrandingEventCheckIn) | **POST** /v1/branding/events/{id}/check-in | Check a ticket in at the door by its QR token.
[**createBrandingEventMessage**](BrandingApi.md#createBrandingEventMessage) | **POST** /v1/branding/events/{id}/messages | Message the event&#39;s attendees: all, going, or ticketed.
[**deleteBrandingDrop**](BrandingApi.md#deleteBrandingDrop) | **DELETE** /v1/branding/drops/{id} | Delete a draft, or cancel a scheduled drop. A live drop is ended with the end control.
[**getBrandingBrand**](BrandingApi.md#getBrandingBrand) | **GET** /v1/branding/brand | Your brand profile (approved brand partners).
[**getBrandingBrandTerm**](BrandingApi.md#getBrandingBrandTerm) | **GET** /v1/branding/brand/terms | Your partner terms (fee, drops per month, units per drop, self-publish, pre-bids, promotion tier), this month&#39;s drop usage and the terms history.
[**getBrandingBusinessVerification**](BrandingApi.md#getBrandingBusinessVerification) | **GET** /v1/branding/business-verification | Whether your Stripe account is a verified business (company, EIN/tax id verified, payouts on), with reasons and the page to fix it.
[**getBrandingDrop**](BrandingApi.md#getBrandingDrop) | **GET** /v1/branding/drops/{id} | One of your drops.
[**getBrandingEvent**](BrandingApi.md#getBrandingEvent) | **GET** /v1/branding/events | Your events: upcoming grouped by date (today, this_week, later), or past.
[**getBrandingSetting**](BrandingApi.md#getBrandingSetting) | **GET** /v1/branding/settings | The store’s Branding defaults new drops start from: timezone, notifyFollowers, botQueue, botCaptcha, cartHoldMinutes, leftovers.
[**listBrandingBrandSellerSearch**](BrandingApi.md#listBrandingBrandSellerSearch) | **GET** /v1/branding/brand/sellers/search | Find a store to authorise by its name or slug (?q&#x3D;, at least 2 characters).
[**listBrandingBrandSellers**](BrandingApi.md#listBrandingBrandSellers) | **GET** /v1/branding/brand/sellers | Your authorised sellers (approved brand partners), each with its store name and status.
[**listBrandingDropBuyers**](BrandingApi.md#listBrandingDropBuyers) | **GET** /v1/branding/drops/{id}/buyers | A drop&#39;s buyers: public username, units claimed, order id and when, oldest first.
[**listBrandingDropVaultFulfilment**](BrandingApi.md#listBrandingDropVaultFulfilment) | **GET** /v1/branding/drops/{id}/vault-fulfilment | A vault-held drop&#39;s sales the Crossly vault ships, oldest first: each order, whether the vault is shipping it (vault_ships), waits for its ship fee (awaiting_payment) or shipped it, with the tracking.
[**listBrandingDrops**](BrandingApi.md#listBrandingDrops) | **GET** /v1/branding/drops | Your drops, newest first, with config, waves, counts (entries, holding, sold, buyers) and phase. ?scope&#x3D;upcoming|live|past|drafts|all.
[**updateBrandingBrand**](BrandingApi.md#updateBrandingBrand) | **PATCH** /v1/branding/brand | Edit your brand profile: logoUrl, bannerUrl, story, links.
[**updateBrandingBrandSeller**](BrandingApi.md#updateBrandingBrandSeller) | **PUT** /v1/branding/brand/sellers | Authorise a seller to sell your brand, or revoke them: { sellerUserId, status: active|revoked, note? }.
[**updateBrandingDrop**](BrandingApi.md#updateBrandingDrop) | **PATCH** /v1/branding/drops/{id} | Edit a drop that is not live yet. A published drop refuses rule problems (400 drop_config_problems).
[**updateBrandingEventSetting**](BrandingApi.md#updateBrandingEventSetting) | **PUT** /v1/branding/events/{id}/settings | Save an event&#39;s full settings (where, access, reminders, check-in, recording, linked drops) and ticket tiers.
[**updateBrandingSetting**](BrandingApi.md#updateBrandingSetting) | **PATCH** /v1/branding/settings | Change the store’s Branding defaults (any subset of the fields).


<a name="createBrandingDrop"></a>
# **createBrandingDrop**
> CreateBrandingDropResponse createBrandingDrop(createBrandingDropRequest)

Create a drop as a draft. &#x60;config&#x60; is the full drop config (what, where: shop|world|live|storefront|featured, format, access, limits, pricing, schedule, promotion, fulfilment, release {platforms, crosslyLeadMinutes, endRule delist|keep|reprice, repriceCents}: drop everywhere). Returns rule problems to fix before publishing. The drop carries releasePlatforms; one drop read also carries releases (per-marketplace state).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val createBrandingDropRequest : CreateBrandingDropRequest =  // CreateBrandingDropRequest | 
try {
    val result : CreateBrandingDropResponse = apiInstance.createBrandingDrop(createBrandingDropRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#createBrandingDrop")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#createBrandingDrop")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createBrandingDropRequest** | **CreateBrandingDropRequest**|  |

### Return type

**CreateBrandingDropResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createBrandingDropControl"></a>
# **createBrandingDropControl**
> GetBrandingDropResponse createBrandingDropControl(id, control, createBrandingDropControlRequest)

Live controls: pause, resume, extend (body endsAt), release-wave, end, draw (raffle).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : kotlin.String = id_example // kotlin.String | 
val control : kotlin.String = control_example // kotlin.String | 
val createBrandingDropControlRequest : CreateBrandingDropControlRequest =  // CreateBrandingDropControlRequest | 
try {
    val result : GetBrandingDropResponse = apiInstance.createBrandingDropControl(id, control, createBrandingDropControlRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#createBrandingDropControl")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#createBrandingDropControl")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **control** | **kotlin.String**|  |
 **createBrandingDropControlRequest** | **CreateBrandingDropControlRequest**|  | [optional]

### Return type

**GetBrandingDropResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createBrandingDropPublish"></a>
# **createBrandingDropPublish**
> CreateBrandingDropPublishResponse createBrandingDropPublish(id)

Publish: scheduled, or pending_review for a brand partner without self-publish. Brand partners need a verified business on Stripe (403 business_verification_required).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateBrandingDropPublishResponse = apiInstance.createBrandingDropPublish(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#createBrandingDropPublish")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#createBrandingDropPublish")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateBrandingDropPublishResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createBrandingDropReleaseRetry"></a>
# **createBrandingDropReleaseRetry**
> CreateBrandingDropReleaseRetryResponse createBrandingDropReleaseRetry(id, platform)

Drop everywhere: resend one marketplace&#39;s failed publishes of a released drop (config.release.platforms). Only listings not already selling there are sent. The drop&#39;s &#x60;releases&#x60; rows show each marketplace&#39;s state. 409 before the marketplaces&#39; turn or after the drop is over.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val platform : kotlin.String = platform_example // kotlin.String | 
try {
    val result : CreateBrandingDropReleaseRetryResponse = apiInstance.createBrandingDropReleaseRetry(id, platform)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#createBrandingDropReleaseRetry")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#createBrandingDropReleaseRetry")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **platform** | **kotlin.String**|  |

### Return type

**CreateBrandingDropReleaseRetryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createBrandingDropRestockRun"></a>
# **createBrandingDropRestockRun**
> CreateBrandingDropRestockRunResponse createBrandingDropRestockRun(id, createBrandingDropRestockRunRequest)

Restock run for a sold-out or ended drop: a link-only group buy on one of its restocked listings ({ platformListingId?, tiers, goalQty?, minQtyToProceed?, perBuyerMax?, days?, paymentMode?, priorityHours?, title?, description?, shareCopy? }). Waitlisted, raffle-losing and notify entrants of the drop are told and join first for priorityHours. One run per drop (409 after).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createBrandingDropRestockRunRequest : CreateBrandingDropRestockRunRequest =  // CreateBrandingDropRestockRunRequest | 
try {
    val result : CreateBrandingDropRestockRunResponse = apiInstance.createBrandingDropRestockRun(id, createBrandingDropRestockRunRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#createBrandingDropRestockRun")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#createBrandingDropRestockRun")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createBrandingDropRestockRunRequest** | **CreateBrandingDropRestockRunRequest**|  | [optional]

### Return type

**CreateBrandingDropRestockRunResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createBrandingEventCancel"></a>
# **createBrandingEventCancel**
> CreateBrandingEventCancelResponse createBrandingEventCancel(id, reasonRequest2)

Cancel a published event with the reason attendees see.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val reasonRequest2 : ReasonRequest2 =  // ReasonRequest2 | 
try {
    val result : CreateBrandingEventCancelResponse = apiInstance.createBrandingEventCancel(id, reasonRequest2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#createBrandingEventCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#createBrandingEventCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **reasonRequest2** | **ReasonRequest2**|  |

### Return type

**CreateBrandingEventCancelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createBrandingEventCheckIn"></a>
# **createBrandingEventCheckIn**
> CreateBrandingEventCheckInResponse createBrandingEventCheckIn(id, createBrandingEventCheckInRequest)

Check a ticket in at the door by its QR token.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createBrandingEventCheckInRequest : CreateBrandingEventCheckInRequest =  // CreateBrandingEventCheckInRequest | 
try {
    val result : CreateBrandingEventCheckInResponse = apiInstance.createBrandingEventCheckIn(id, createBrandingEventCheckInRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#createBrandingEventCheckIn")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#createBrandingEventCheckIn")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createBrandingEventCheckInRequest** | **CreateBrandingEventCheckInRequest**|  |

### Return type

**CreateBrandingEventCheckInResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createBrandingEventMessage"></a>
# **createBrandingEventMessage**
> CreateBrandingEventMessageResponse createBrandingEventMessage(id, createBrandingEventMessageRequest)

Message the event&#39;s attendees: all, going, or ticketed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createBrandingEventMessageRequest : CreateBrandingEventMessageRequest =  // CreateBrandingEventMessageRequest | 
try {
    val result : CreateBrandingEventMessageResponse = apiInstance.createBrandingEventMessage(id, createBrandingEventMessageRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#createBrandingEventMessage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#createBrandingEventMessage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createBrandingEventMessageRequest** | **CreateBrandingEventMessageRequest**|  |

### Return type

**CreateBrandingEventMessageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteBrandingDrop"></a>
# **deleteBrandingDrop**
> DeleteBrandingDropResponse deleteBrandingDrop(id)

Delete a draft, or cancel a scheduled drop. A live drop is ended with the end control.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : DeleteBrandingDropResponse = apiInstance.deleteBrandingDrop(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#deleteBrandingDrop")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#deleteBrandingDrop")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**DeleteBrandingDropResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getBrandingBrand"></a>
# **getBrandingBrand**
> GetBrandingBrandResponse getBrandingBrand()

Your brand profile (approved brand partners).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
try {
    val result : GetBrandingBrandResponse = apiInstance.getBrandingBrand()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#getBrandingBrand")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#getBrandingBrand")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetBrandingBrandResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getBrandingBrandTerm"></a>
# **getBrandingBrandTerm**
> GetBrandingBrandTermResponse getBrandingBrandTerm()

Your partner terms (fee, drops per month, units per drop, self-publish, pre-bids, promotion tier), this month&#39;s drop usage and the terms history.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
try {
    val result : GetBrandingBrandTermResponse = apiInstance.getBrandingBrandTerm()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#getBrandingBrandTerm")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#getBrandingBrandTerm")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetBrandingBrandTermResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getBrandingBusinessVerification"></a>
# **getBrandingBusinessVerification**
> GetBrandingBusinessVerificationResponse getBrandingBusinessVerification()

Whether your Stripe account is a verified business (company, EIN/tax id verified, payouts on), with reasons and the page to fix it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
try {
    val result : GetBrandingBusinessVerificationResponse = apiInstance.getBrandingBusinessVerification()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#getBrandingBusinessVerification")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#getBrandingBusinessVerification")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetBrandingBusinessVerificationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getBrandingDrop"></a>
# **getBrandingDrop**
> GetBrandingDropResponse getBrandingDrop(id)

One of your drops.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetBrandingDropResponse = apiInstance.getBrandingDrop(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#getBrandingDrop")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#getBrandingDrop")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetBrandingDropResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getBrandingEvent"></a>
# **getBrandingEvent**
> GetBrandingEventResponse getBrandingEvent(scope)

Your events: upcoming grouped by date (today, this_week, later), or past.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val scope : kotlin.String = scope_example // kotlin.String | 
try {
    val result : GetBrandingEventResponse = apiInstance.getBrandingEvent(scope)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#getBrandingEvent")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#getBrandingEvent")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **kotlin.String**|  | [optional] [enum: upcoming, past]

### Return type

**GetBrandingEventResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getBrandingSetting"></a>
# **getBrandingSetting**
> GetBrandingSettingResponse getBrandingSetting()

The store’s Branding defaults new drops start from: timezone, notifyFollowers, botQueue, botCaptcha, cartHoldMinutes, leftovers.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
try {
    val result : GetBrandingSettingResponse = apiInstance.getBrandingSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#getBrandingSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#getBrandingSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetBrandingSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listBrandingBrandSellerSearch"></a>
# **listBrandingBrandSellerSearch**
> ListBrandingBrandSellerSearchResponse listBrandingBrandSellerSearch(q)

Find a store to authorise by its name or slug (?q&#x3D;, at least 2 characters).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val q : kotlin.String = q_example // kotlin.String | 
try {
    val result : ListBrandingBrandSellerSearchResponse = apiInstance.listBrandingBrandSellerSearch(q)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#listBrandingBrandSellerSearch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#listBrandingBrandSellerSearch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]

### Return type

**ListBrandingBrandSellerSearchResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listBrandingBrandSellers"></a>
# **listBrandingBrandSellers**
> ListBrandingBrandSellersResponse listBrandingBrandSellers()

Your authorised sellers (approved brand partners), each with its store name and status.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
try {
    val result : ListBrandingBrandSellersResponse = apiInstance.listBrandingBrandSellers()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#listBrandingBrandSellers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#listBrandingBrandSellers")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListBrandingBrandSellersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listBrandingDropBuyers"></a>
# **listBrandingDropBuyers**
> ListBrandingDropBuyersResponse listBrandingDropBuyers(id)

A drop&#39;s buyers: public username, units claimed, order id and when, oldest first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListBrandingDropBuyersResponse = apiInstance.listBrandingDropBuyers(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#listBrandingDropBuyers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#listBrandingDropBuyers")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListBrandingDropBuyersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listBrandingDropVaultFulfilment"></a>
# **listBrandingDropVaultFulfilment**
> ListLiveStreamVaultFulfilmentResponse listBrandingDropVaultFulfilment(id)

A vault-held drop&#39;s sales the Crossly vault ships, oldest first: each order, whether the vault is shipping it (vault_ships), waits for its ship fee (awaiting_payment) or shipped it, with the tracking.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListLiveStreamVaultFulfilmentResponse = apiInstance.listBrandingDropVaultFulfilment(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#listBrandingDropVaultFulfilment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#listBrandingDropVaultFulfilment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListLiveStreamVaultFulfilmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listBrandingDrops"></a>
# **listBrandingDrops**
> ListBrandingDropsResponse listBrandingDrops(scope, limit, cursor)

Your drops, newest first, with config, waves, counts (entries, holding, sold, buyers) and phase. ?scope&#x3D;upcoming|live|past|drafts|all.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val scope : kotlin.String = scope_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val cursor : kotlin.String = cursor_example // kotlin.String | 
try {
    val result : ListBrandingDropsResponse = apiInstance.listBrandingDrops(scope, limit, cursor)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#listBrandingDrops")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#listBrandingDrops")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **kotlin.String**|  | [optional] [enum: all, live, upcoming, past, drafts]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **cursor** | **kotlin.String**|  | [optional]

### Return type

**ListBrandingDropsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateBrandingBrand"></a>
# **updateBrandingBrand**
> GetBrandingBrandResponse updateBrandingBrand()

Edit your brand profile: logoUrl, bannerUrl, story, links.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
try {
    val result : GetBrandingBrandResponse = apiInstance.updateBrandingBrand()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#updateBrandingBrand")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#updateBrandingBrand")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetBrandingBrandResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateBrandingBrandSeller"></a>
# **updateBrandingBrandSeller**
> UpdateBrandingBrandSellerResponse updateBrandingBrandSeller(updateBrandingBrandSellerRequest)

Authorise a seller to sell your brand, or revoke them: { sellerUserId, status: active|revoked, note? }.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val updateBrandingBrandSellerRequest : UpdateBrandingBrandSellerRequest =  // UpdateBrandingBrandSellerRequest | 
try {
    val result : UpdateBrandingBrandSellerResponse = apiInstance.updateBrandingBrandSeller(updateBrandingBrandSellerRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#updateBrandingBrandSeller")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#updateBrandingBrandSeller")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateBrandingBrandSellerRequest** | **UpdateBrandingBrandSellerRequest**|  |

### Return type

**UpdateBrandingBrandSellerResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateBrandingDrop"></a>
# **updateBrandingDrop**
> CreateBrandingDropResponse updateBrandingDrop(id, updateBrandingDropRequest)

Edit a drop that is not live yet. A published drop refuses rule problems (400 drop_config_problems).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateBrandingDropRequest : UpdateBrandingDropRequest =  // UpdateBrandingDropRequest | 
try {
    val result : CreateBrandingDropResponse = apiInstance.updateBrandingDrop(id, updateBrandingDropRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#updateBrandingDrop")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#updateBrandingDrop")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateBrandingDropRequest** | **UpdateBrandingDropRequest**|  |

### Return type

**CreateBrandingDropResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateBrandingEventSetting"></a>
# **updateBrandingEventSetting**
> UpdateBrandingEventSettingResponse updateBrandingEventSetting(id, updateBrandingEventSettingRequest)

Save an event&#39;s full settings (where, access, reminders, check-in, recording, linked drops) and ticket tiers.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateBrandingEventSettingRequest : UpdateBrandingEventSettingRequest =  // UpdateBrandingEventSettingRequest | 
try {
    val result : UpdateBrandingEventSettingResponse = apiInstance.updateBrandingEventSetting(id, updateBrandingEventSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#updateBrandingEventSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#updateBrandingEventSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateBrandingEventSettingRequest** | **UpdateBrandingEventSettingRequest**|  |

### Return type

**UpdateBrandingEventSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateBrandingSetting"></a>
# **updateBrandingSetting**
> GetBrandingSettingResponse updateBrandingSetting(updateBrandingSettingRequest)

Change the store’s Branding defaults (any subset of the fields).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = BrandingApi()
val updateBrandingSettingRequest : UpdateBrandingSettingRequest =  // UpdateBrandingSettingRequest | 
try {
    val result : GetBrandingSettingResponse = apiInstance.updateBrandingSetting(updateBrandingSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling BrandingApi#updateBrandingSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling BrandingApi#updateBrandingSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateBrandingSettingRequest** | **UpdateBrandingSettingRequest**|  | [optional]

### Return type

**GetBrandingSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


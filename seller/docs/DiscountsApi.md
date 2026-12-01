# DiscountsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAutomaticDiscount**](DiscountsApi.md#createAutomaticDiscount) | **POST** /v1/automatic-discounts | Create an automatic discount.
[**createAutomaticDiscountPreview**](DiscountsApi.md#createAutomaticDiscountPreview) | **POST** /v1/automatic-discounts/preview | Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.
[**createDiscountCode**](DiscountsApi.md#createDiscountCode) | **POST** /v1/discount-codes | Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.
[**createDiscountCodeGenerate**](DiscountsApi.md#createDiscountCodeGenerate) | **POST** /v1/discount-codes/{id}/generate | Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).
[**createDiscountCodePauseAll**](DiscountsApi.md#createDiscountCodePauseAll) | **POST** /v1/discount-codes/pause-all | Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.
[**createDiscountCodeStatus**](DiscountsApi.md#createDiscountCodeStatus) | **POST** /v1/discount-codes/{id}/status | Pause, resume (active) or archive a discount code.
[**createDiscountGiftCard**](DiscountsApi.md#createDiscountGiftCard) | **POST** /v1/discounts/gift-cards | Issue a store gift card (no payment): &#x60;{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }&#x60;. The code is emailed to the recipient and redeems to credit at the store.
[**createDiscountGiftCardResend**](DiscountsApi.md#createDiscountGiftCardResend) | **POST** /v1/discounts/gift-cards/{id}/resend | Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.
[**createDiscountGiftCardVoid**](DiscountsApi.md#createDiscountGiftCardVoid) | **POST** /v1/discounts/gift-cards/{id}/void | Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.
[**createDiscountHolder**](DiscountsApi.md#createDiscountHolder) | **POST** /v1/discounts/holders | Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).
[**createDiscountOfferRuleSendNow**](DiscountsApi.md#createDiscountOfferRuleSendNow) | **POST** /v1/discounts/offer-rules/send-now | Crossly shop: send a percent-off offer to the watchers of every watched live listing (or &#x60;listingIds&#x60;).
[**createDiscountSale**](DiscountsApi.md#createDiscountSale) | **POST** /v1/discounts/sales | Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.
[**createDiscountSaleEnd**](DiscountsApi.md#createDiscountSaleEnd) | **POST** /v1/discounts/sales/{id}/end | End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.
[**createPromoRule**](DiscountsApi.md#createPromoRule) | **POST** /v1/promo-rules | Create a store promo rule.
[**createPromoRulePreview**](DiscountsApi.md#createPromoRulePreview) | **POST** /v1/promo-rules/preview | Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.
[**createPromoRuleStatus**](DiscountsApi.md#createPromoRuleStatus) | **POST** /v1/promo-rules/{id}/status | Pause, resume or archive a store promo rule.
[**deleteAutomaticDiscount**](DiscountsApi.md#deleteAutomaticDiscount) | **DELETE** /v1/automatic-discounts/{id} | Delete an automatic discount.
[**deleteDiscountHolder**](DiscountsApi.md#deleteDiscountHolder) | **DELETE** /v1/discounts/holders/{id} | Delete a Collection holders deal. Returns &#x60;{ ok }&#x60;.
[**deletePromoRule**](DiscountsApi.md#deletePromoRule) | **DELETE** /v1/promo-rules/{id} | Delete a store promo rule; carts stop getting it at once.
[**getDiscountCode**](DiscountsApi.md#getDiscountCode) | **GET** /v1/discount-codes/{id} | One discount code with its rules and usage.
[**getDiscountCodeShare**](DiscountsApi.md#getDiscountCodeShare) | **GET** /v1/discount-codes/{id}/share | The share link that pre-applies the code at checkout (the store page with ?code&#x3D;) and a QR code of it as a PNG data URL.
[**getDiscountGiftCardSetting**](DiscountsApi.md#getDiscountGiftCardSetting) | **GET** /v1/discounts/gift-cards/settings | The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null &#x3D; never).
[**getDiscountHolder**](DiscountsApi.md#getDiscountHolder) | **GET** /v1/discounts/holders/{id} | One Collection holders deal with its usage (uses, cents given).
[**getDiscountOfferRule**](DiscountsApi.md#getDiscountOfferRule) | **GET** /v1/discounts/offer-rules | Your \&quot;send offers to interested buyers\&quot; rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.
[**getPromoRule**](DiscountsApi.md#getPromoRule) | **GET** /v1/promo-rules/{id} | One store promo rule.
[**listAutomaticDiscounts**](DiscountsApi.md#listAutomaticDiscounts) | **GET** /v1/automatic-discounts | Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.
[**listDiscountCodeRedemptions**](DiscountsApi.md#listDiscountCodeRedemptions) | **GET** /v1/discount-codes/{id}/redemptions | A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.
[**listDiscountCodes**](DiscountsApi.md#listDiscountCodes) | **GET** /v1/discount-codes | Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.
[**listDiscountGiftCards**](DiscountsApi.md#listDiscountGiftCards) | **GET** /v1/discounts/gift-cards | The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with &#x60;meta.summary&#x60;: sold, issued, redeemed and the balance outstanding. Codes are never returned.
[**listDiscountHolders**](DiscountsApi.md#listDiscountHolders) | **GET** /v1/discounts/holders | The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.
[**listDiscountOfferRuleActivity**](DiscountsApi.md#listDiscountOfferRuleActivity) | **GET** /v1/discounts/offer-rules/activity | Run history of the offer-rule workflows (&#x60;page&#x60;, &#x60;pageSize&#x60;).
[**listDiscountSales**](DiscountsApi.md#listDiscountSales) | **GET** /v1/discounts/sales | Your timed sales, newest first: live, scheduled or ended (&#x60;status&#x60; filters), with the workflow that runs each.
[**listPromoRules**](DiscountsApi.md#listPromoRules) | **GET** /v1/promo-rules | Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.
[**updateAutomaticDiscount**](DiscountsApi.md#updateAutomaticDiscount) | **PUT** /v1/automatic-discounts/{id} | Replace an automatic discount.
[**updateDiscountCode**](DiscountsApi.md#updateDiscountCode) | **PATCH** /v1/discount-codes/{id} | Update a discount code. The code itself can be renamed only until it is first used.
[**updateDiscountGiftCardSetting**](DiscountsApi.md#updateDiscountGiftCardSetting) | **PUT** /v1/discounts/gift-cards/settings | Patch the store’s gift card settings: &#x60;{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }&#x60;.
[**updateDiscountHolder**](DiscountsApi.md#updateDiscountHolder) | **PUT** /v1/discounts/holders/{id} | Replace a Collection holders deal.
[**updateDiscountOfferRule**](DiscountsApi.md#updateDiscountOfferRule) | **PUT** /v1/discounts/offer-rules | Save the offer rules.
[**updatePromoRule**](DiscountsApi.md#updatePromoRule) | **PUT** /v1/promo-rules/{id} | Replace a store promo rule.


<a name="createAutomaticDiscount"></a>
# **createAutomaticDiscount**
> CreateAutomaticDiscountResponse createAutomaticDiscount(createAutomaticDiscountRequest)

Create an automatic discount.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val createAutomaticDiscountRequest : CreateAutomaticDiscountRequest =  // CreateAutomaticDiscountRequest | 
try {
    val result : CreateAutomaticDiscountResponse = apiInstance.createAutomaticDiscount(createAutomaticDiscountRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createAutomaticDiscount")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createAutomaticDiscount")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomaticDiscountRequest** | **CreateAutomaticDiscountRequest**|  |

### Return type

**CreateAutomaticDiscountResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAutomaticDiscountPreview"></a>
# **createAutomaticDiscountPreview**
> CreateAutomaticDiscountPreviewResponse createAutomaticDiscountPreview(createAutomaticDiscountPreviewRequest)

Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val createAutomaticDiscountPreviewRequest : CreateAutomaticDiscountPreviewRequest =  // CreateAutomaticDiscountPreviewRequest | 
try {
    val result : CreateAutomaticDiscountPreviewResponse = apiInstance.createAutomaticDiscountPreview(createAutomaticDiscountPreviewRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createAutomaticDiscountPreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createAutomaticDiscountPreview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomaticDiscountPreviewRequest** | **CreateAutomaticDiscountPreviewRequest**|  |

### Return type

**CreateAutomaticDiscountPreviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createDiscountCode"></a>
# **createDiscountCode**
> DiscountCodeResponse createDiscountCode(createDiscountCodeRequest)

Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val createDiscountCodeRequest : CreateDiscountCodeRequest =  // CreateDiscountCodeRequest | 
try {
    val result : DiscountCodeResponse = apiInstance.createDiscountCode(createDiscountCodeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountCode")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountCode")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createDiscountCodeRequest** | **CreateDiscountCodeRequest**|  |

### Return type

**DiscountCodeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createDiscountCodeGenerate"></a>
# **createDiscountCodeGenerate**
> CreateDiscountCodeGenerateResponse createDiscountCodeGenerate(id, createDiscountCodeGenerateRequest)

Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createDiscountCodeGenerateRequest : CreateDiscountCodeGenerateRequest =  // CreateDiscountCodeGenerateRequest | 
try {
    val result : CreateDiscountCodeGenerateResponse = apiInstance.createDiscountCodeGenerate(id, createDiscountCodeGenerateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountCodeGenerate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountCodeGenerate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createDiscountCodeGenerateRequest** | **CreateDiscountCodeGenerateRequest**|  |

### Return type

**CreateDiscountCodeGenerateResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createDiscountCodePauseAll"></a>
# **createDiscountCodePauseAll**
> CreateDiscountCodePauseAllResponse createDiscountCodePauseAll(createDiscountCodePauseAllRequest)

Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val createDiscountCodePauseAllRequest : CreateDiscountCodePauseAllRequest =  // CreateDiscountCodePauseAllRequest | 
try {
    val result : CreateDiscountCodePauseAllResponse = apiInstance.createDiscountCodePauseAll(createDiscountCodePauseAllRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountCodePauseAll")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountCodePauseAll")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createDiscountCodePauseAllRequest** | **CreateDiscountCodePauseAllRequest**|  |

### Return type

**CreateDiscountCodePauseAllResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createDiscountCodeStatus"></a>
# **createDiscountCodeStatus**
> DiscountCodeResponse createDiscountCodeStatus(id, createPromoRuleStatusRequest)

Pause, resume (active) or archive a discount code.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createPromoRuleStatusRequest : CreatePromoRuleStatusRequest =  // CreatePromoRuleStatusRequest | 
try {
    val result : DiscountCodeResponse = apiInstance.createDiscountCodeStatus(id, createPromoRuleStatusRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountCodeStatus")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountCodeStatus")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createPromoRuleStatusRequest** | **CreatePromoRuleStatusRequest**|  |

### Return type

**DiscountCodeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createDiscountGiftCard"></a>
# **createDiscountGiftCard**
> DiscountGiftCardResponse createDiscountGiftCard()

Issue a store gift card (no payment): &#x60;{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }&#x60;. The code is emailed to the recipient and redeems to credit at the store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
try {
    val result : DiscountGiftCardResponse = apiInstance.createDiscountGiftCard()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountGiftCard")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountGiftCard")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**DiscountGiftCardResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createDiscountGiftCardResend"></a>
# **createDiscountGiftCardResend**
> DiscountGiftCardResponse createDiscountGiftCardResend(id)

Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : DiscountGiftCardResponse = apiInstance.createDiscountGiftCardResend(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountGiftCardResend")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountGiftCardResend")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**DiscountGiftCardResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createDiscountGiftCardVoid"></a>
# **createDiscountGiftCardVoid**
> DiscountGiftCardResponse createDiscountGiftCardVoid(id)

Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : DiscountGiftCardResponse = apiInstance.createDiscountGiftCardVoid(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountGiftCardVoid")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountGiftCardVoid")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**DiscountGiftCardResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createDiscountHolder"></a>
# **createDiscountHolder**
> CreateDiscountHolderResponse createDiscountHolder()

Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
try {
    val result : CreateDiscountHolderResponse = apiInstance.createDiscountHolder()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountHolder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountHolder")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateDiscountHolderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createDiscountOfferRuleSendNow"></a>
# **createDiscountOfferRuleSendNow**
> CreateDiscountOfferRuleSendNowResponse createDiscountOfferRuleSendNow()

Crossly shop: send a percent-off offer to the watchers of every watched live listing (or &#x60;listingIds&#x60;).

Body &#x60;{ percentOff (1-50), expiresInHours? (1-168, default 48), message?, listingIds? }&#x60;. A listing whose offer would be under the seller&#39;s offer floor is skipped (&#x60;skipped&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
try {
    val result : CreateDiscountOfferRuleSendNowResponse = apiInstance.createDiscountOfferRuleSendNow()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountOfferRuleSendNow")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountOfferRuleSendNow")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateDiscountOfferRuleSendNowResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createDiscountSale"></a>
# **createDiscountSale**
> CreateDiscountSaleResponse createDiscountSale()

Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.

Body &#x60;{ name, discountType: \&quot;percent\&quot; | \&quot;fixed_price\&quot;, percentOff? (1-75), fixedPriceCents?, startsAt?, endsAt, platforms?, filter?: { tagsAny?, labelsAny?, category?, minAgeDays?, maxAgeDays? }, floorCents? }&#x60;. Runs the store&#39;s sale workflow once (&#x60;runId&#x60;); the sale appears in GET /v1/discounts/sales a moment later and its prices go back when it ends. Only marketplaces whose prices can be put back take part.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
try {
    val result : CreateDiscountSaleResponse = apiInstance.createDiscountSale()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountSale")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountSale")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateDiscountSaleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createDiscountSaleEnd"></a>
# **createDiscountSaleEnd**
> CreateDiscountSaleEndResponse createDiscountSaleEnd(id)

End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateDiscountSaleEndResponse = apiInstance.createDiscountSaleEnd(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createDiscountSaleEnd")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createDiscountSaleEnd")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateDiscountSaleEndResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createPromoRule"></a>
# **createPromoRule**
> PromoRuleResponse createPromoRule(createPromoRuleRequest)

Create a store promo rule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val createPromoRuleRequest : CreatePromoRuleRequest =  // CreatePromoRuleRequest | 
try {
    val result : PromoRuleResponse = apiInstance.createPromoRule(createPromoRuleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createPromoRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createPromoRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPromoRuleRequest** | **CreatePromoRuleRequest**|  |

### Return type

**PromoRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPromoRulePreview"></a>
# **createPromoRulePreview**
> CreatePromoRulePreviewResponse createPromoRulePreview(createPromoRulePreviewRequest)

Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val createPromoRulePreviewRequest : CreatePromoRulePreviewRequest =  // CreatePromoRulePreviewRequest | 
try {
    val result : CreatePromoRulePreviewResponse = apiInstance.createPromoRulePreview(createPromoRulePreviewRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createPromoRulePreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createPromoRulePreview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPromoRulePreviewRequest** | **CreatePromoRulePreviewRequest**|  |

### Return type

**CreatePromoRulePreviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPromoRuleStatus"></a>
# **createPromoRuleStatus**
> PromoRuleResponse createPromoRuleStatus(id, createPromoRuleStatusRequest)

Pause, resume or archive a store promo rule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createPromoRuleStatusRequest : CreatePromoRuleStatusRequest =  // CreatePromoRuleStatusRequest | 
try {
    val result : PromoRuleResponse = apiInstance.createPromoRuleStatus(id, createPromoRuleStatusRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#createPromoRuleStatus")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#createPromoRuleStatus")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createPromoRuleStatusRequest** | **CreatePromoRuleStatusRequest**|  |

### Return type

**PromoRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteAutomaticDiscount"></a>
# **deleteAutomaticDiscount**
> DeleteLiveClipResponse deleteAutomaticDiscount(id)

Delete an automatic discount.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteAutomaticDiscount(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#deleteAutomaticDiscount")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#deleteAutomaticDiscount")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteLiveClipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteDiscountHolder"></a>
# **deleteDiscountHolder**
> OkResponse deleteDiscountHolder(id)

Delete a Collection holders deal. Returns &#x60;{ ok }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteDiscountHolder(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#deleteDiscountHolder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#deleteDiscountHolder")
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

<a name="deletePromoRule"></a>
# **deletePromoRule**
> DeleteLiveClipResponse deletePromoRule(id)

Delete a store promo rule; carts stop getting it at once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deletePromoRule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#deletePromoRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#deletePromoRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteLiveClipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getDiscountCode"></a>
# **getDiscountCode**
> GetDiscountCodeResponse getDiscountCode(id)

One discount code with its rules and usage.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetDiscountCodeResponse = apiInstance.getDiscountCode(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#getDiscountCode")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#getDiscountCode")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetDiscountCodeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getDiscountCodeShare"></a>
# **getDiscountCodeShare**
> GetDiscountCodeShareResponse getDiscountCodeShare(id)

The share link that pre-applies the code at checkout (the store page with ?code&#x3D;) and a QR code of it as a PNG data URL.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetDiscountCodeShareResponse = apiInstance.getDiscountCodeShare(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#getDiscountCodeShare")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#getDiscountCodeShare")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetDiscountCodeShareResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getDiscountGiftCardSetting"></a>
# **getDiscountGiftCardSetting**
> GetDiscountGiftCardSettingResponse getDiscountGiftCardSetting()

The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null &#x3D; never).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
try {
    val result : GetDiscountGiftCardSettingResponse = apiInstance.getDiscountGiftCardSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#getDiscountGiftCardSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#getDiscountGiftCardSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetDiscountGiftCardSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getDiscountHolder"></a>
# **getDiscountHolder**
> GetDiscountHolderResponse getDiscountHolder(id)

One Collection holders deal with its usage (uses, cents given).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetDiscountHolderResponse = apiInstance.getDiscountHolder(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#getDiscountHolder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#getDiscountHolder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetDiscountHolderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getDiscountOfferRule"></a>
# **getDiscountOfferRule**
> GetDiscountOfferRuleResponse getDiscountOfferRule()

Your \&quot;send offers to interested buyers\&quot; rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
try {
    val result : GetDiscountOfferRuleResponse = apiInstance.getDiscountOfferRule()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#getDiscountOfferRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#getDiscountOfferRule")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetDiscountOfferRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPromoRule"></a>
# **getPromoRule**
> PromoRuleResponse getPromoRule(id)

One store promo rule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : PromoRuleResponse = apiInstance.getPromoRule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#getPromoRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#getPromoRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**PromoRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listAutomaticDiscounts"></a>
# **listAutomaticDiscounts**
> ListAutomaticDiscountsResponse listAutomaticDiscounts(q, status, page, pageSize)

Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val q : kotlin.String = q_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListAutomaticDiscountsResponse = apiInstance.listAutomaticDiscounts(q, status, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#listAutomaticDiscounts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#listAutomaticDiscounts")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListAutomaticDiscountsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listDiscountCodeRedemptions"></a>
# **listDiscountCodeRedemptions**
> ListDiscountCodeRedemptionsResponse listDiscountCodeRedemptions(id, limit, offset)

A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val offset : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListDiscountCodeRedemptionsResponse = apiInstance.listDiscountCodeRedemptions(id, limit, offset)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#listDiscountCodeRedemptions")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#listDiscountCodeRedemptions")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **limit** | **java.math.BigDecimal**|  | [optional]
 **offset** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListDiscountCodeRedemptionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listDiscountCodes"></a>
# **listDiscountCodes**
> ListDiscountCodesResponse listDiscountCodes(q, status, page, pageSize)

Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val q : kotlin.String = q_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListDiscountCodesResponse = apiInstance.listDiscountCodes(q, status, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#listDiscountCodes")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#listDiscountCodes")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListDiscountCodesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listDiscountGiftCards"></a>
# **listDiscountGiftCards**
> ListDiscountGiftCardsResponse listDiscountGiftCards()

The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with &#x60;meta.summary&#x60;: sold, issued, redeemed and the balance outstanding. Codes are never returned.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
try {
    val result : ListDiscountGiftCardsResponse = apiInstance.listDiscountGiftCards()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#listDiscountGiftCards")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#listDiscountGiftCards")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListDiscountGiftCardsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listDiscountHolders"></a>
# **listDiscountHolders**
> ListDiscountHoldersResponse listDiscountHolders(q, status, page, pageSize)

The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val q : kotlin.String = q_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListDiscountHoldersResponse = apiInstance.listDiscountHolders(q, status, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#listDiscountHolders")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#listDiscountHolders")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListDiscountHoldersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listDiscountOfferRuleActivity"></a>
# **listDiscountOfferRuleActivity**
> ListWorkflowRunsResponse listDiscountOfferRuleActivity()

Run history of the offer-rule workflows (&#x60;page&#x60;, &#x60;pageSize&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
try {
    val result : ListWorkflowRunsResponse = apiInstance.listDiscountOfferRuleActivity()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#listDiscountOfferRuleActivity")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#listDiscountOfferRuleActivity")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWorkflowRunsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listDiscountSales"></a>
# **listDiscountSales**
> ListDiscountSalesResponse listDiscountSales(status)

Your timed sales, newest first: live, scheduled or ended (&#x60;status&#x60; filters), with the workflow that runs each.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val status : kotlin.String = status_example // kotlin.String | 
try {
    val result : ListDiscountSalesResponse = apiInstance.listDiscountSales(status)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#listDiscountSales")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#listDiscountSales")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**|  | [optional] [enum: live, scheduled, ended]

### Return type

**ListDiscountSalesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPromoRules"></a>
# **listPromoRules**
> ListPromoRulesResponse listPromoRules(archived)

Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val archived : kotlin.Boolean = true // kotlin.Boolean | 
try {
    val result : ListPromoRulesResponse = apiInstance.listPromoRules(archived)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#listPromoRules")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#listPromoRules")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **archived** | **kotlin.Boolean**|  | [optional]

### Return type

**ListPromoRulesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateAutomaticDiscount"></a>
# **updateAutomaticDiscount**
> CreateAutomaticDiscountResponse updateAutomaticDiscount(id, createAutomaticDiscountRequest)

Replace an automatic discount.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createAutomaticDiscountRequest : CreateAutomaticDiscountRequest =  // CreateAutomaticDiscountRequest | 
try {
    val result : CreateAutomaticDiscountResponse = apiInstance.updateAutomaticDiscount(id, createAutomaticDiscountRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#updateAutomaticDiscount")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#updateAutomaticDiscount")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createAutomaticDiscountRequest** | **CreateAutomaticDiscountRequest**|  |

### Return type

**CreateAutomaticDiscountResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateDiscountCode"></a>
# **updateDiscountCode**
> DiscountCodeResponse updateDiscountCode(id, updateDiscountCodeRequest)

Update a discount code. The code itself can be renamed only until it is first used.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateDiscountCodeRequest : UpdateDiscountCodeRequest =  // UpdateDiscountCodeRequest | 
try {
    val result : DiscountCodeResponse = apiInstance.updateDiscountCode(id, updateDiscountCodeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#updateDiscountCode")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#updateDiscountCode")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateDiscountCodeRequest** | **UpdateDiscountCodeRequest**|  |

### Return type

**DiscountCodeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateDiscountGiftCardSetting"></a>
# **updateDiscountGiftCardSetting**
> GetDiscountGiftCardSettingResponse updateDiscountGiftCardSetting()

Patch the store’s gift card settings: &#x60;{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
try {
    val result : GetDiscountGiftCardSettingResponse = apiInstance.updateDiscountGiftCardSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#updateDiscountGiftCardSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#updateDiscountGiftCardSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetDiscountGiftCardSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateDiscountHolder"></a>
# **updateDiscountHolder**
> CreateDiscountHolderResponse updateDiscountHolder(id)

Replace a Collection holders deal.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateDiscountHolderResponse = apiInstance.updateDiscountHolder(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#updateDiscountHolder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#updateDiscountHolder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateDiscountHolderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateDiscountOfferRule"></a>
# **updateDiscountOfferRule**
> GetDiscountOfferRuleResponse updateDiscountOfferRule()

Save the offer rules.

Body &#x60;{ bands: [{ minCents, maxCents|null, percentOff }], exclusions?: { nwt?, categories?, listedUnderHours?, labels?, skus? }, platforms: [{ platform, enabled, minPercent? }], followUps?: [{ afterDays, extraPercent }] (up to 2, within 7 days), minInterested? }&#x60;. Each marketplace&#39;s own minimum applies (Poshmark and Mercari 10%, eBay 5% to 50%, Crossly 1% to 50%); no offer goes under the seller&#39;s offer floor (net payout floor and break-even). Saved as one workflow per marketplace, active when enabled; their runs are in Automation run history.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
try {
    val result : GetDiscountOfferRuleResponse = apiInstance.updateDiscountOfferRule()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#updateDiscountOfferRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#updateDiscountOfferRule")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetDiscountOfferRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updatePromoRule"></a>
# **updatePromoRule**
> PromoRuleResponse updatePromoRule(id, createPromoRuleRequest)

Replace a store promo rule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = DiscountsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createPromoRuleRequest : CreatePromoRuleRequest =  // CreatePromoRuleRequest | 
try {
    val result : PromoRuleResponse = apiInstance.updatePromoRule(id, createPromoRuleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling DiscountsApi#updatePromoRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling DiscountsApi#updatePromoRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createPromoRuleRequest** | **CreatePromoRuleRequest**|  |

### Return type

**PromoRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


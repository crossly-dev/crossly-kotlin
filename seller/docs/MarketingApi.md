# MarketingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createMarketingCampaign**](MarketingApi.md#createMarketingCampaign) | **POST** /v1/marketing/campaigns | Create a draft campaign: &#x60;{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }&#x60;. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.
[**createMarketingCampaignCancel**](MarketingApi.md#createMarketingCampaignCancel) | **POST** /v1/marketing/campaigns/{id}/cancel | Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).
[**createMarketingCampaignPreview**](MarketingApi.md#createMarketingCampaignPreview) | **POST** /v1/marketing/campaigns/preview | Preview unsaved campaign content (&#x60;{ edits }&#x60;: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.
[**createMarketingCampaignPreviewById**](MarketingApi.md#createMarketingCampaignPreviewById) | **POST** /v1/marketing/campaigns/{id}/preview | Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). &#x60;{ edits? }&#x60; previews unsaved changes.
[**createMarketingCampaignSend**](MarketingApi.md#createMarketingCampaignSend) | **POST** /v1/marketing/campaigns/{id}/send | Send a draft now or schedule it: &#x60;{ scheduledAt? }&#x60; (ISO time, at most 60 days ahead; omitted &#x3D; now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.
[**createMarketingCampaignTest**](MarketingApi.md#createMarketingCampaignTest) | **POST** /v1/marketing/campaigns/{id}/test | Send the campaign to one address (&#x60;{ email }&#x60;), subject marked [Test], from the store’s own sender.
[**createMarketingSegment**](MarketingApi.md#createMarketingSegment) | **POST** /v1/marketing/segments | Create a segment: &#x60;{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }&#x60;. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.
[**createMarketingSegmentMember**](MarketingApi.md#createMarketingSegmentMember) | **POST** /v1/marketing/segments/{id}/members | Add customers to a segment by hand: &#x60;{ handles?: string[], emails?: string[] }&#x60; (≤ 500 each). They are members whatever the conditions say.
[**createMarketingSegmentPreview**](MarketingApi.md#createMarketingSegmentPreview) | **POST** /v1/marketing/segments/preview | Count who a rule set would hold, without saving it: &#x60;{ count, subscribedCount, sample, truncated }&#x60;.
[**createMarketingSubscriber**](MarketingApi.md#createMarketingSubscriber) | **POST** /v1/marketing/subscribers | Add one address to the store’s list: &#x60;{ email, name?, tags?, attested: true }&#x60;. &#x60;attested&#x60; confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.
[**createMarketingSubscriberImport**](MarketingApi.md#createMarketingSubscriberImport) | **POST** /v1/marketing/subscribers/import | Import up to 5,000 addresses: &#x60;{ rows: [{ email, name?, tags? }], tags?, attested: true }&#x60;. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).
[**createMarketingSubscriberUnsubscribe**](MarketingApi.md#createMarketingSubscriberUnsubscribe) | **POST** /v1/marketing/subscribers/{id}/unsubscribe | Take a subscriber off the store’s list. Only the person can join again, from the store’s site.
[**deleteMarketingCampaign**](MarketingApi.md#deleteMarketingCampaign) | **DELETE** /v1/marketing/campaigns/{id} | Delete a draft or canceled campaign. A sent campaign keeps its results.
[**deleteMarketingSegment**](MarketingApi.md#deleteMarketingSegment) | **DELETE** /v1/marketing/segments/{id} | Delete a segment. A discount code kept to it stops applying until another segment is picked.
[**getMarketingCampaign**](MarketingApi.md#getMarketingCampaign) | **GET** /v1/marketing/campaigns/{id} | One campaign: its content, audience, status and counts.
[**getMarketingSegment**](MarketingApi.md#getMarketingSegment) | **GET** /v1/marketing/segments/{id} | One segment.
[**listMarketingCampaignSends**](MarketingApi.md#listMarketingCampaignSends) | **GET** /v1/marketing/campaigns/{id}/sends | The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. &#x60;?status&amp;page&amp;pageSize&#x60; (≤ 200).
[**listMarketingCampaigns**](MarketingApi.md#listMarketingCampaigns) | **GET** /v1/marketing/campaigns | The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: &#x60;q&#x60; (name), &#x60;status&#x60;, &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**listMarketingFlows**](MarketingApi.md#listMarketingFlows) | **GET** /v1/marketing/flows | The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.
[**listMarketingSegments**](MarketingApi.md#listMarketingSegments) | **GET** /v1/marketing/segments | The store’s segments, newest first, each with its rules and last member count.
[**listMarketingSubscribers**](MarketingApi.md#listMarketingSubscribers) | **GET** /v1/marketing/subscribers | The store’s email list, newest first. Filters: &#x60;q&#x60; (email or name), &#x60;source&#x60;, &#x60;status&#x60; (subscribed | unsubscribed | all; default subscribed), &#x60;tag&#x60;, &#x60;sort&#x60; (newest | oldest | email), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**updateMarketingCampaign**](MarketingApi.md#updateMarketingCampaign) | **PUT** /v1/marketing/campaigns/{id} | Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.
[**updateMarketingFlow**](MarketingApi.md#updateMarketingFlow) | **PUT** /v1/marketing/flows/{kind} | Change a flow: &#x60;{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }&#x60;. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.
[**updateMarketingSegment**](MarketingApi.md#updateMarketingSegment) | **PUT** /v1/marketing/segments/{id} | Rename a segment or replace its rules: &#x60;{ name?, rules? }&#x60;. The member count is refreshed.
[**updateMarketingSubscriberTag**](MarketingApi.md#updateMarketingSubscriberTag) | **PUT** /v1/marketing/subscribers/{id}/tags | Replace a subscriber’s tags: &#x60;{ tags: string[] }&#x60; (≤ 20).


<a name="createMarketingCampaign"></a>
# **createMarketingCampaign**
> MarketingCampaignResponse createMarketingCampaign()

Create a draft campaign: &#x60;{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }&#x60;. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
try {
    val result : MarketingCampaignResponse = apiInstance.createMarketingCampaign()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingCampaign")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingCampaign")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**MarketingCampaignResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createMarketingCampaignCancel"></a>
# **createMarketingCampaignCancel**
> MarketingCampaignResponse createMarketingCampaignCancel(id)

Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : MarketingCampaignResponse = apiInstance.createMarketingCampaignCancel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingCampaignCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingCampaignCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**MarketingCampaignResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createMarketingCampaignPreview"></a>
# **createMarketingCampaignPreview**
> CreateMarketingCampaignPreviewResponse createMarketingCampaignPreview(createMarketingCampaignPreviewRequest)

Preview unsaved campaign content (&#x60;{ edits }&#x60;: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val createMarketingCampaignPreviewRequest : CreateMarketingCampaignPreviewRequest =  // CreateMarketingCampaignPreviewRequest | 
try {
    val result : CreateMarketingCampaignPreviewResponse = apiInstance.createMarketingCampaignPreview(createMarketingCampaignPreviewRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingCampaignPreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingCampaignPreview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMarketingCampaignPreviewRequest** | **CreateMarketingCampaignPreviewRequest**|  | [optional]

### Return type

**CreateMarketingCampaignPreviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createMarketingCampaignPreviewById"></a>
# **createMarketingCampaignPreviewById**
> CreateMarketingCampaignPreviewResponse createMarketingCampaignPreviewById(id, createMarketingCampaignPreviewRequest)

Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). &#x60;{ edits? }&#x60; previews unsaved changes.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createMarketingCampaignPreviewRequest : CreateMarketingCampaignPreviewRequest =  // CreateMarketingCampaignPreviewRequest | 
try {
    val result : CreateMarketingCampaignPreviewResponse = apiInstance.createMarketingCampaignPreviewById(id, createMarketingCampaignPreviewRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingCampaignPreviewById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingCampaignPreviewById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createMarketingCampaignPreviewRequest** | **CreateMarketingCampaignPreviewRequest**|  | [optional]

### Return type

**CreateMarketingCampaignPreviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createMarketingCampaignSend"></a>
# **createMarketingCampaignSend**
> MarketingCampaignResponse createMarketingCampaignSend(id)

Send a draft now or schedule it: &#x60;{ scheduledAt? }&#x60; (ISO time, at most 60 days ahead; omitted &#x3D; now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : MarketingCampaignResponse = apiInstance.createMarketingCampaignSend(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingCampaignSend")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingCampaignSend")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**MarketingCampaignResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createMarketingCampaignTest"></a>
# **createMarketingCampaignTest**
> CreateMarketingCampaignTestResponse createMarketingCampaignTest(id)

Send the campaign to one address (&#x60;{ email }&#x60;), subject marked [Test], from the store’s own sender.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateMarketingCampaignTestResponse = apiInstance.createMarketingCampaignTest(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingCampaignTest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingCampaignTest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateMarketingCampaignTestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createMarketingSegment"></a>
# **createMarketingSegment**
> MarketingSegmentResponse createMarketingSegment()

Create a segment: &#x60;{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }&#x60;. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
try {
    val result : MarketingSegmentResponse = apiInstance.createMarketingSegment()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingSegment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingSegment")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**MarketingSegmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createMarketingSegmentMember"></a>
# **createMarketingSegmentMember**
> MarketingSegmentResponse createMarketingSegmentMember(id)

Add customers to a segment by hand: &#x60;{ handles?: string[], emails?: string[] }&#x60; (≤ 500 each). They are members whatever the conditions say.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : MarketingSegmentResponse = apiInstance.createMarketingSegmentMember(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingSegmentMember")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingSegmentMember")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**MarketingSegmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createMarketingSegmentPreview"></a>
# **createMarketingSegmentPreview**
> CreateMarketingSegmentPreviewResponse createMarketingSegmentPreview()

Count who a rule set would hold, without saving it: &#x60;{ count, subscribedCount, sample, truncated }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
try {
    val result : CreateMarketingSegmentPreviewResponse = apiInstance.createMarketingSegmentPreview()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingSegmentPreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingSegmentPreview")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateMarketingSegmentPreviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createMarketingSubscriber"></a>
# **createMarketingSubscriber**
> MarketingSubscriberResponse createMarketingSubscriber()

Add one address to the store’s list: &#x60;{ email, name?, tags?, attested: true }&#x60;. &#x60;attested&#x60; confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
try {
    val result : MarketingSubscriberResponse = apiInstance.createMarketingSubscriber()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingSubscriber")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingSubscriber")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**MarketingSubscriberResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createMarketingSubscriberImport"></a>
# **createMarketingSubscriberImport**
> CreateMarketingSubscriberImportResponse createMarketingSubscriberImport()

Import up to 5,000 addresses: &#x60;{ rows: [{ email, name?, tags? }], tags?, attested: true }&#x60;. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
try {
    val result : CreateMarketingSubscriberImportResponse = apiInstance.createMarketingSubscriberImport()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingSubscriberImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingSubscriberImport")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateMarketingSubscriberImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createMarketingSubscriberUnsubscribe"></a>
# **createMarketingSubscriberUnsubscribe**
> MarketingSubscriberResponse createMarketingSubscriberUnsubscribe(id)

Take a subscriber off the store’s list. Only the person can join again, from the store’s site.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : MarketingSubscriberResponse = apiInstance.createMarketingSubscriberUnsubscribe(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#createMarketingSubscriberUnsubscribe")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#createMarketingSubscriberUnsubscribe")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**MarketingSubscriberResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteMarketingCampaign"></a>
# **deleteMarketingCampaign**
> deleteMarketingCampaign(id)

Delete a draft or canceled campaign. A sent campaign keeps its results.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    apiInstance.deleteMarketingCampaign(id)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#deleteMarketingCampaign")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#deleteMarketingCampaign")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

null (empty response body)

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteMarketingSegment"></a>
# **deleteMarketingSegment**
> deleteMarketingSegment(id)

Delete a segment. A discount code kept to it stops applying until another segment is picked.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    apiInstance.deleteMarketingSegment(id)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#deleteMarketingSegment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#deleteMarketingSegment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

null (empty response body)

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getMarketingCampaign"></a>
# **getMarketingCampaign**
> MarketingCampaignResponse getMarketingCampaign(id)

One campaign: its content, audience, status and counts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : MarketingCampaignResponse = apiInstance.getMarketingCampaign(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#getMarketingCampaign")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#getMarketingCampaign")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**MarketingCampaignResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getMarketingSegment"></a>
# **getMarketingSegment**
> MarketingSegmentResponse getMarketingSegment(id)

One segment.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : MarketingSegmentResponse = apiInstance.getMarketingSegment(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#getMarketingSegment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#getMarketingSegment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**MarketingSegmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listMarketingCampaignSends"></a>
# **listMarketingCampaignSends**
> ListMarketingCampaignSendsResponse listMarketingCampaignSends(id)

The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. &#x60;?status&amp;page&amp;pageSize&#x60; (≤ 200).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListMarketingCampaignSendsResponse = apiInstance.listMarketingCampaignSends(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#listMarketingCampaignSends")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#listMarketingCampaignSends")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListMarketingCampaignSendsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listMarketingCampaigns"></a>
# **listMarketingCampaigns**
> ListMarketingCampaignsResponse listMarketingCampaigns()

The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: &#x60;q&#x60; (name), &#x60;status&#x60;, &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
try {
    val result : ListMarketingCampaignsResponse = apiInstance.listMarketingCampaigns()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#listMarketingCampaigns")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#listMarketingCampaigns")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListMarketingCampaignsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listMarketingFlows"></a>
# **listMarketingFlows**
> ListMarketingFlowsResponse listMarketingFlows()

The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
try {
    val result : ListMarketingFlowsResponse = apiInstance.listMarketingFlows()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#listMarketingFlows")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#listMarketingFlows")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListMarketingFlowsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listMarketingSegments"></a>
# **listMarketingSegments**
> ListMarketingSegmentsResponse listMarketingSegments()

The store’s segments, newest first, each with its rules and last member count.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
try {
    val result : ListMarketingSegmentsResponse = apiInstance.listMarketingSegments()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#listMarketingSegments")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#listMarketingSegments")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListMarketingSegmentsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listMarketingSubscribers"></a>
# **listMarketingSubscribers**
> ListMarketingSubscribersResponse listMarketingSubscribers()

The store’s email list, newest first. Filters: &#x60;q&#x60; (email or name), &#x60;source&#x60;, &#x60;status&#x60; (subscribed | unsubscribed | all; default subscribed), &#x60;tag&#x60;, &#x60;sort&#x60; (newest | oldest | email), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
try {
    val result : ListMarketingSubscribersResponse = apiInstance.listMarketingSubscribers()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#listMarketingSubscribers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#listMarketingSubscribers")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListMarketingSubscribersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateMarketingCampaign"></a>
# **updateMarketingCampaign**
> MarketingCampaignResponse updateMarketingCampaign(id)

Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : MarketingCampaignResponse = apiInstance.updateMarketingCampaign(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#updateMarketingCampaign")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#updateMarketingCampaign")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**MarketingCampaignResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateMarketingFlow"></a>
# **updateMarketingFlow**
> UpdateMarketingFlowResponse updateMarketingFlow(kind)

Change a flow: &#x60;{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }&#x60;. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val kind : kotlin.String = kind_example // kotlin.String | 
try {
    val result : UpdateMarketingFlowResponse = apiInstance.updateMarketingFlow(kind)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#updateMarketingFlow")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#updateMarketingFlow")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | **kotlin.String**|  | [enum: abandoned_cart, browse_abandon, win_back, back_in_stock, post_purchase]

### Return type

**UpdateMarketingFlowResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateMarketingSegment"></a>
# **updateMarketingSegment**
> MarketingSegmentResponse updateMarketingSegment(id)

Rename a segment or replace its rules: &#x60;{ name?, rules? }&#x60;. The member count is refreshed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : MarketingSegmentResponse = apiInstance.updateMarketingSegment(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#updateMarketingSegment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#updateMarketingSegment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**MarketingSegmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateMarketingSubscriberTag"></a>
# **updateMarketingSubscriberTag**
> MarketingSubscriberResponse updateMarketingSubscriberTag(id)

Replace a subscriber’s tags: &#x60;{ tags: string[] }&#x60; (≤ 20).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = MarketingApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : MarketingSubscriberResponse = apiInstance.updateMarketingSubscriberTag(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling MarketingApi#updateMarketingSubscriberTag")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling MarketingApi#updateMarketingSubscriberTag")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**MarketingSubscriberResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


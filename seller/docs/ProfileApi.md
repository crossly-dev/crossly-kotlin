# ProfileApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createProfileMilestoneCelebrate**](ProfileApi.md#createProfileMilestoneCelebrate) | **POST** /v1/profile/milestones/{key}/celebrate | Celebrate an earned milestone with a storefront code: percentOff (default 10) off, ending hours (default 48) from now, with a storefront banner (bannerText, default like \&quot;We just hit 1,000 sales\&quot;). One code per milestone: a second call returns the same code (200, existing: true). A milestone you have not earned is a 404.
[**createProfilePublish**](ProfileApi.md#createProfilePublish) | **POST** /v1/profile/publish | Publish the draft: crossly.net/seller/&lt;handle&gt;, its share cards and link previews switch to it, and a version is kept (label optional, up to 80 characters).
[**createProfileShareCard**](ProfileApi.md#createProfileShareCard) | **POST** /v1/profile/share-cards | Make a share card for your profile, one stat (ref.key + ref.timeframe) or one earned milestone (ref.key). Returns pageUrl (the link to post: Discord, X and iMessage unfurl it with the card), imageUrl (the 1200x630 PNG) and discordText (a ready line ending in the link). A stat you do not show, or a milestone you have not earned, is a 404. settings overrides the card design (template, background, accent…).
[**getProfile**](ProfileApi.md#getProfile) | **GET** /v1/profile | Your seller profile: the @handle, the PUBLISHED document (what crossly.net/seller/&lt;handle&gt; shows), the DRAFT the editor is working on, when it was last published and whether the draft has unpublished changes. A profile never edited reads as the default profile built from your account.
[**getSellerProfile**](ProfileApi.md#getSellerProfile) | **GET** /v1/sellers/{handle}/profile | Any seller&#39;s public profile: the person, the published document, resolved stats (a rounded or tier stat never carries its exact value), shown marketplaces, stores, milestones and the share card URLs. 404 when the handle does not exist or the profile is private.
[**listProfileMilestones**](ProfileApi.md#listProfileMilestones) | **GET** /v1/profile/milestones | Milestones you earned (first sale, $100k verified sales, 1-year streak, 10 countries…) with when, and whether each is verified. Earned only from verified data; each has its own share page and card.
[**listProfileSources**](ProfileApi.md#listProfileSources) | **GET** /v1/profile/sources | The accounts, stores and marketplace connections your profile may show: your own account, plus every team you belong to whose owner granted you profile:showcase. Toggle them in document.sources.
[**listProfileStats**](ProfileApi.md#listProfileStats) | **GET** /v1/profile/stats | Profile stats in the OWNER view: exact values and coverage, whatever display mode the public page uses. keys is a comma list (gmv, items_sold, orders, avg_sale_price, best_sale, sell_through_rate, median_days_to_sale, rating, vault_value, …); timeframe is a rolling token (7d 30d 90d 6mo 12mo ytd all) or a custom range cYYYYMMDD-YYYYMMDD in your time zone. Money is USD cents, rates bps, durations days. verified is true only for numbers backed by marketplace-reported or Crossly-checkout sales.
[**updateMe**](ProfileApi.md#updateMe) | **PATCH** /v1/me | Update the authenticated user&#39;s profile (display name, etc).
[**updateProfileDocument**](ProfileApi.md#updateProfileDocument) | **PUT** /v1/profile/document | Replace your profile DRAFT with a whole ProfileDocument (theme, hero, ordered sections, socials, sources, share card, privacy). Nothing public changes until you publish. Read the current draft from GET /v1/profile, change it, and send it back. A 400 lists every invalid field.


<a name="createProfileMilestoneCelebrate"></a>
# **createProfileMilestoneCelebrate**
> CreateProfileMilestoneCelebrateResponse createProfileMilestoneCelebrate(key, createProfileMilestoneCelebrateRequest)

Celebrate an earned milestone with a storefront code: percentOff (default 10) off, ending hours (default 48) from now, with a storefront banner (bannerText, default like \&quot;We just hit 1,000 sales\&quot;). One code per milestone: a second call returns the same code (200, existing: true). A milestone you have not earned is a 404.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProfileApi()
val key : kotlin.String = key_example // kotlin.String | 
val createProfileMilestoneCelebrateRequest : CreateProfileMilestoneCelebrateRequest =  // CreateProfileMilestoneCelebrateRequest | 
try {
    val result : CreateProfileMilestoneCelebrateResponse = apiInstance.createProfileMilestoneCelebrate(key, createProfileMilestoneCelebrateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProfileApi#createProfileMilestoneCelebrate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProfileApi#createProfileMilestoneCelebrate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **kotlin.String**|  |
 **createProfileMilestoneCelebrateRequest** | **CreateProfileMilestoneCelebrateRequest**|  |

### Return type

**CreateProfileMilestoneCelebrateResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createProfilePublish"></a>
# **createProfilePublish**
> CreateProfilePublishResponse createProfilePublish(createProfilePublishRequest)

Publish the draft: crossly.net/seller/&lt;handle&gt;, its share cards and link previews switch to it, and a version is kept (label optional, up to 80 characters).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProfileApi()
val createProfilePublishRequest : CreateProfilePublishRequest =  // CreateProfilePublishRequest | 
try {
    val result : CreateProfilePublishResponse = apiInstance.createProfilePublish(createProfilePublishRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProfileApi#createProfilePublish")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProfileApi#createProfilePublish")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createProfilePublishRequest** | **CreateProfilePublishRequest**|  |

### Return type

**CreateProfilePublishResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createProfileShareCard"></a>
# **createProfileShareCard**
> CreateProfileShareCardResponse createProfileShareCard(createProfileShareCardRequest)

Make a share card for your profile, one stat (ref.key + ref.timeframe) or one earned milestone (ref.key). Returns pageUrl (the link to post: Discord, X and iMessage unfurl it with the card), imageUrl (the 1200x630 PNG) and discordText (a ready line ending in the link). A stat you do not show, or a milestone you have not earned, is a 404. settings overrides the card design (template, background, accent…).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProfileApi()
val createProfileShareCardRequest : CreateProfileShareCardRequest =  // CreateProfileShareCardRequest | 
try {
    val result : CreateProfileShareCardResponse = apiInstance.createProfileShareCard(createProfileShareCardRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProfileApi#createProfileShareCard")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProfileApi#createProfileShareCard")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createProfileShareCardRequest** | **CreateProfileShareCardRequest**|  |

### Return type

**CreateProfileShareCardResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getProfile"></a>
# **getProfile**
> GetProfileResponse getProfile()

Your seller profile: the @handle, the PUBLISHED document (what crossly.net/seller/&lt;handle&gt; shows), the DRAFT the editor is working on, when it was last published and whether the draft has unpublished changes. A profile never edited reads as the default profile built from your account.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProfileApi()
try {
    val result : GetProfileResponse = apiInstance.getProfile()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProfileApi#getProfile")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProfileApi#getProfile")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetProfileResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSellerProfile"></a>
# **getSellerProfile**
> GetSellerProfileResponse getSellerProfile(handle)

Any seller&#39;s public profile: the person, the published document, resolved stats (a rounded or tier stat never carries its exact value), shown marketplaces, stores, milestones and the share card URLs. 404 when the handle does not exist or the profile is private.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProfileApi()
val handle : kotlin.String = handle_example // kotlin.String | 
try {
    val result : GetSellerProfileResponse = apiInstance.getSellerProfile(handle)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProfileApi#getSellerProfile")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProfileApi#getSellerProfile")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **kotlin.String**|  |

### Return type

**GetSellerProfileResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listProfileMilestones"></a>
# **listProfileMilestones**
> ListProfileMilestonesResponse listProfileMilestones()

Milestones you earned (first sale, $100k verified sales, 1-year streak, 10 countries…) with when, and whether each is verified. Earned only from verified data; each has its own share page and card.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProfileApi()
try {
    val result : ListProfileMilestonesResponse = apiInstance.listProfileMilestones()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProfileApi#listProfileMilestones")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProfileApi#listProfileMilestones")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListProfileMilestonesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listProfileSources"></a>
# **listProfileSources**
> ListProfileSourcesResponse listProfileSources()

The accounts, stores and marketplace connections your profile may show: your own account, plus every team you belong to whose owner granted you profile:showcase. Toggle them in document.sources.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProfileApi()
try {
    val result : ListProfileSourcesResponse = apiInstance.listProfileSources()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProfileApi#listProfileSources")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProfileApi#listProfileSources")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListProfileSourcesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listProfileStats"></a>
# **listProfileStats**
> ListProfileStatsResponse listProfileStats(keys, timeframe, display, basis)

Profile stats in the OWNER view: exact values and coverage, whatever display mode the public page uses. keys is a comma list (gmv, items_sold, orders, avg_sale_price, best_sale, sell_through_rate, median_days_to_sale, rating, vault_value, …); timeframe is a rolling token (7d 30d 90d 6mo 12mo ytd all) or a custom range cYYYYMMDD-YYYYMMDD in your time zone. Money is USD cents, rates bps, durations days. verified is true only for numbers backed by marketplace-reported or Crossly-checkout sales.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProfileApi()
val keys : kotlin.String = keys_example // kotlin.String | Comma-separated stat keys, at most 30.
val timeframe : kotlin.String = timeframe_example // kotlin.String | 
val display : kotlin.String = display_example // kotlin.String | 
val basis : kotlin.String = basis_example // kotlin.String | 
try {
    val result : ListProfileStatsResponse = apiInstance.listProfileStats(keys, timeframe, display, basis)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProfileApi#listProfileStats")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProfileApi#listProfileStats")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keys** | **kotlin.String**| Comma-separated stat keys, at most 30. |
 **timeframe** | **kotlin.String**|  | [optional] [default to &quot;all&quot;]
 **display** | **kotlin.String**|  | [optional] [enum: exact, rounded, tier]
 **basis** | **kotlin.String**|  | [optional] [enum: verified, all]

### Return type

**ListProfileStatsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateMe"></a>
# **updateMe**
> OkResponse updateMe(updateMeRequest)

Update the authenticated user&#39;s profile (display name, etc).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProfileApi()
val updateMeRequest : UpdateMeRequest =  // UpdateMeRequest | 
try {
    val result : OkResponse = apiInstance.updateMe(updateMeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProfileApi#updateMe")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProfileApi#updateMe")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateMeRequest** | **UpdateMeRequest**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateProfileDocument"></a>
# **updateProfileDocument**
> UpdateProfileDocumentResponse updateProfileDocument(updateProfileDocumentRequest)

Replace your profile DRAFT with a whole ProfileDocument (theme, hero, ordered sections, socials, sources, share card, privacy). Nothing public changes until you publish. Read the current draft from GET /v1/profile, change it, and send it back. A 400 lists every invalid field.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ProfileApi()
val updateProfileDocumentRequest : UpdateProfileDocumentRequest =  // UpdateProfileDocumentRequest | 
try {
    val result : UpdateProfileDocumentResponse = apiInstance.updateProfileDocument(updateProfileDocumentRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProfileApi#updateProfileDocument")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProfileApi#updateProfileDocument")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateProfileDocumentRequest** | **UpdateProfileDocumentRequest**|  |

### Return type

**UpdateProfileDocumentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


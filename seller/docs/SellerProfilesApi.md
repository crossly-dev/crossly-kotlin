# SellerProfilesApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getProfileInsight**](SellerProfilesApi.md#getProfileInsight) | **GET** /v1/profile/insights/{timeframe} | Your seller profile&#39;s views, share actions and link previews (Discord, X, iMessage…) per day.
[**getSellerShareTarget**](SellerProfilesApi.md#getSellerShareTarget) | **GET** /v1/sellers/{handle}/share-targets | What a public seller profile can be shared as: its shown stats and earned milestones, each with its share page and card image.


<a name="getProfileInsight"></a>
# **getProfileInsight**
> GetProfileInsightResponse getProfileInsight(timeframe)

Your seller profile&#39;s views, share actions and link previews (Discord, X, iMessage…) per day.

Counts only: no viewer, IP or referrer is stored. Bots and your own visits are not views; a link preview is counted by the app that fetched the card. &#x60;topRefs&#x60; names the profile (\&quot;\&quot;), a stat page (&#x60;stat:&lt;key&gt;:&lt;timeframe&gt;&#x60;) or a milestone page (&#x60;milestone:&lt;key&gt;&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SellerProfilesApi()
val timeframe : kotlin.String = timeframe_example // kotlin.String | 
try {
    val result : GetProfileInsightResponse = apiInstance.getProfileInsight(timeframe)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SellerProfilesApi#getProfileInsight")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SellerProfilesApi#getProfileInsight")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **timeframe** | **kotlin.String**|  | [enum: 7d, 30d, 90d, 12mo]

### Return type

**GetProfileInsightResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSellerShareTarget"></a>
# **getSellerShareTarget**
> GetSellerShareTargetResponse getSellerShareTarget(handle)

What a public seller profile can be shared as: its shown stats and earned milestones, each with its share page and card image.

Only what the seller shows publicly. &#x60;text&#x60; is the public display text (\&quot;$100k+\&quot;); a rounded or tier stat never carries its real number. &#x60;verified&#x60; is true only when the number comes from sales Crossly recorded through connected marketplaces. A private or unknown profile is a 404.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SellerProfilesApi()
val handle : kotlin.String = handle_example // kotlin.String | 
try {
    val result : GetSellerShareTargetResponse = apiInstance.getSellerShareTarget(handle)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SellerProfilesApi#getSellerShareTarget")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SellerProfilesApi#getSellerShareTarget")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **kotlin.String**|  |

### Return type

**GetSellerShareTargetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


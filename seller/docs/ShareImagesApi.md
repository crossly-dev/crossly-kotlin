# ShareImagesApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getShareImageDrop**](ShareImagesApi.md#getShareImageDrop) | **GET** /v1/share-images/drops/{id} | The share card (og:image) of one of yours: { kind, imageUrl, pageUrl, bucket, title, description }. The image changes only when its state bucket does (progress in tenths, tier reached, time left, sold out).
[**getShareImageEvent**](ShareImagesApi.md#getShareImageEvent) | **GET** /v1/share-images/events/{slug} | The share card (og:image) of one of yours: { kind, imageUrl, pageUrl, bucket, title, description }. The image changes only when its state bucket does (progress in tenths, tier reached, time left, sold out).
[**getShareImageGroupBuy**](ShareImagesApi.md#getShareImageGroupBuy) | **GET** /v1/share-images/group-buys/{id} | The share card (og:image) of one of yours: { kind, imageUrl, pageUrl, bucket, title, description }. The image changes only when its state bucket does (progress in tenths, tier reached, time left, sold out).
[**getShareImageLiveShow**](ShareImagesApi.md#getShareImageLiveShow) | **GET** /v1/share-images/live-shows/{id} | The share card (og:image) of one of yours: { kind, imageUrl, pageUrl, bucket, title, description }. The image changes only when its state bucket does (progress in tenths, tier reached, time left, sold out).


<a name="getShareImageDrop"></a>
# **getShareImageDrop**
> ShareImageResponse getShareImageDrop(id)

The share card (og:image) of one of yours: { kind, imageUrl, pageUrl, bucket, title, description }. The image changes only when its state bucket does (progress in tenths, tier reached, time left, sold out).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ShareImagesApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ShareImageResponse = apiInstance.getShareImageDrop(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ShareImagesApi#getShareImageDrop")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ShareImagesApi#getShareImageDrop")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ShareImageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getShareImageEvent"></a>
# **getShareImageEvent**
> ShareImageResponse getShareImageEvent(slug)

The share card (og:image) of one of yours: { kind, imageUrl, pageUrl, bucket, title, description }. The image changes only when its state bucket does (progress in tenths, tier reached, time left, sold out).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ShareImagesApi()
val slug : kotlin.String = slug_example // kotlin.String | 
try {
    val result : ShareImageResponse = apiInstance.getShareImageEvent(slug)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ShareImagesApi#getShareImageEvent")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ShareImagesApi#getShareImageEvent")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **kotlin.String**|  |

### Return type

**ShareImageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getShareImageGroupBuy"></a>
# **getShareImageGroupBuy**
> ShareImageResponse getShareImageGroupBuy(id)

The share card (og:image) of one of yours: { kind, imageUrl, pageUrl, bucket, title, description }. The image changes only when its state bucket does (progress in tenths, tier reached, time left, sold out).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ShareImagesApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ShareImageResponse = apiInstance.getShareImageGroupBuy(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ShareImagesApi#getShareImageGroupBuy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ShareImagesApi#getShareImageGroupBuy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ShareImageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getShareImageLiveShow"></a>
# **getShareImageLiveShow**
> ShareImageResponse getShareImageLiveShow(id)

The share card (og:image) of one of yours: { kind, imageUrl, pageUrl, bucket, title, description }. The image changes only when its state bucket does (progress in tenths, tier reached, time left, sold out).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ShareImagesApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ShareImageResponse = apiInstance.getShareImageLiveShow(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ShareImagesApi#getShareImageLiveShow")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ShareImagesApi#getShareImageLiveShow")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ShareImageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


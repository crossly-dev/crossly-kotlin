# AIApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAiCategorize**](AIApi.md#createAiCategorize) | **POST** /v1/ai/categorize | Taxonomy guess from a single image URL.
[**createAiCategorizeFromImage**](AIApi.md#createAiCategorizeFromImage) | **POST** /v1/ai/categorize-from-image | Taxonomy guess from a single base64 image.
[**createAiCopy**](AIApi.md#createAiCopy) | **POST** /v1/ai/copy | Draft store copy (ads, branding, policy wording, lookbook copy) from the facts you give, on your AI key.
[**createAiEnhanceDescription**](AIApi.md#createAiEnhanceDescription) | **POST** /v1/ai/enhance-description | SEO-rewrite a listing description.
[**createAiEnhanceListing**](AIApi.md#createAiEnhanceListing) | **POST** /v1/ai/enhance-listing | Rewrite title + description + tags in one call.
[**createAiEnhanceTitle**](AIApi.md#createAiEnhanceTitle) | **POST** /v1/ai/enhance-title | SEO-rewrite a listing title.
[**createAiExtractReceipt**](AIApi.md#createAiExtractReceipt) | **POST** /v1/ai/extract-receipt | Structured data extraction from a receipt photo.
[**createAiGenerateListing**](AIApi.md#createAiGenerateListing) | **POST** /v1/ai/generate-listing | Generate full listing fields from up to 4 image URLs.
[**createAiHelp**](AIApi.md#createAiHelp) | **POST** /v1/ai/help | In-app help Q&amp;A grounded in supplied docs.
[**createAiKey**](AIApi.md#createAiKey) | **POST** /v1/ai/keys | Connect an AI provider key to the store, with scopes and priority.
[**createAiKeyTest**](AIApi.md#createAiKeyTest) | **POST** /v1/ai/keys/test | Test an AI provider key before saving it.
[**createAiKeyTestById**](AIApi.md#createAiKeyTestById) | **POST** /v1/ai/keys/{id}/test | Re-test a saved AI key.
[**createAiMagicListing**](AIApi.md#createAiMagicListing) | **POST** /v1/ai/magic-listing | Generate full listing fields from base64 photos.
[**createAiTestKey**](AIApi.md#createAiTestKey) | **POST** /v1/ai/test-key | Live-ping a candidate BYO-key.
[**createListingAiImage**](AIApi.md#createListingAiImage) | **POST** /v1/listings/ai-image | Generate a listing photo with the caller&#39;s own image-provider key; the result is marked AI-generated.
[**createListingAiImagePrompt**](AIApi.md#createListingAiImagePrompt) | **POST** /v1/listings/ai-image/prompt | Build the AI product-photo prompt for a listing (no image is generated).
[**deleteAiKey**](AIApi.md#deleteAiKey) | **DELETE** /v1/ai/key | Remove the store&#39;s BYO-key for a provider.
[**deleteAiKeyById**](AIApi.md#deleteAiKeyById) | **DELETE** /v1/ai/keys/{id} | Disconnect an AI provider key.
[**getAiKey**](AIApi.md#getAiKey) | **GET** /v1/ai/keys | The store&#39;s AI provider keys with their scopes and priority (never the key).
[**getAiKeyResolution**](AIApi.md#getAiKeyResolution) | **GET** /v1/ai/keys/resolution | Which key runs each AI feature (store providers, your personal key, Crossly credits) and its calls in the last 30 days.
[**getAiProvider**](AIApi.md#getAiProvider) | **GET** /v1/ai/providers | Static catalog of supported AI providers.
[**getAiRouting**](AIApi.md#getAiRouting) | **GET** /v1/ai/routing | Which AI provider serves each feature of the store, in order, and whether it is on.
[**getAiStatus**](AIApi.md#getAiStatus) | **GET** /v1/ai/status | BYO-key state for the calling user.
[**updateAiImageConfig**](AIApi.md#updateAiImageConfig) | **PUT** /v1/ai/image-config | Choose the AI image provider/model, independently of the text provider.
[**updateAiKey**](AIApi.md#updateAiKey) | **PUT** /v1/ai/key | Save a BYO-key for an AI provider on the store and make it the store&#39;s default.
[**updateAiKeyById**](AIApi.md#updateAiKeyById) | **PATCH** /v1/ai/keys/{id} | Edit an AI key: replace it, rename it, or change its scopes, priority and models.
[**updateAiRouting**](AIApi.md#updateAiRouting) | **PUT** /v1/ai/routing/{scope} | Set one AI feature&#39;s provider chain, model or on/off.


<a name="createAiCategorize"></a>
# **createAiCategorize**
> CreateAiCategorizeResponse createAiCategorize(createAiCategorizeRequest)

Taxonomy guess from a single image URL.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiCategorizeRequest : CreateAiCategorizeRequest =  // CreateAiCategorizeRequest | 
try {
    val result : CreateAiCategorizeResponse = apiInstance.createAiCategorize(createAiCategorizeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiCategorize")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiCategorize")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiCategorizeRequest** | **CreateAiCategorizeRequest**|  |

### Return type

**CreateAiCategorizeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiCategorizeFromImage"></a>
# **createAiCategorizeFromImage**
> CreateAiCategorizeResponse createAiCategorizeFromImage(createAiExtractReceiptRequest)

Taxonomy guess from a single base64 image.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiExtractReceiptRequest : CreateAiExtractReceiptRequest =  // CreateAiExtractReceiptRequest | 
try {
    val result : CreateAiCategorizeResponse = apiInstance.createAiCategorizeFromImage(createAiExtractReceiptRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiCategorizeFromImage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiCategorizeFromImage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiExtractReceiptRequest** | **CreateAiExtractReceiptRequest**|  |

### Return type

**CreateAiCategorizeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiCopy"></a>
# **createAiCopy**
> CreateAiCopyResponse createAiCopy(createAiCopyRequest)

Draft store copy (ads, branding, policy wording, lookbook copy) from the facts you give, on your AI key.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiCopyRequest : CreateAiCopyRequest =  // CreateAiCopyRequest | 
try {
    val result : CreateAiCopyResponse = apiInstance.createAiCopy(createAiCopyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiCopy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiCopy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiCopyRequest** | **CreateAiCopyRequest**|  | [optional]

### Return type

**CreateAiCopyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiEnhanceDescription"></a>
# **createAiEnhanceDescription**
> CreateAiEnhanceDescriptionResponse createAiEnhanceDescription(createAiEnhanceDescriptionRequest)

SEO-rewrite a listing description.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiEnhanceDescriptionRequest : CreateAiEnhanceDescriptionRequest =  // CreateAiEnhanceDescriptionRequest | 
try {
    val result : CreateAiEnhanceDescriptionResponse = apiInstance.createAiEnhanceDescription(createAiEnhanceDescriptionRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiEnhanceDescription")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiEnhanceDescription")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiEnhanceDescriptionRequest** | **CreateAiEnhanceDescriptionRequest**|  |

### Return type

**CreateAiEnhanceDescriptionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiEnhanceListing"></a>
# **createAiEnhanceListing**
> CreateAiEnhanceListingResponse createAiEnhanceListing(createAiEnhanceListingRequest)

Rewrite title + description + tags in one call.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiEnhanceListingRequest : CreateAiEnhanceListingRequest =  // CreateAiEnhanceListingRequest | 
try {
    val result : CreateAiEnhanceListingResponse = apiInstance.createAiEnhanceListing(createAiEnhanceListingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiEnhanceListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiEnhanceListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiEnhanceListingRequest** | **CreateAiEnhanceListingRequest**|  |

### Return type

**CreateAiEnhanceListingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiEnhanceTitle"></a>
# **createAiEnhanceTitle**
> CreateAiEnhanceTitleResponse createAiEnhanceTitle(createAiEnhanceTitleRequest)

SEO-rewrite a listing title.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiEnhanceTitleRequest : CreateAiEnhanceTitleRequest =  // CreateAiEnhanceTitleRequest | 
try {
    val result : CreateAiEnhanceTitleResponse = apiInstance.createAiEnhanceTitle(createAiEnhanceTitleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiEnhanceTitle")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiEnhanceTitle")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiEnhanceTitleRequest** | **CreateAiEnhanceTitleRequest**|  |

### Return type

**CreateAiEnhanceTitleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiExtractReceipt"></a>
# **createAiExtractReceipt**
> CreateAiExtractReceiptResponse createAiExtractReceipt(createAiExtractReceiptRequest)

Structured data extraction from a receipt photo.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiExtractReceiptRequest : CreateAiExtractReceiptRequest =  // CreateAiExtractReceiptRequest | 
try {
    val result : CreateAiExtractReceiptResponse = apiInstance.createAiExtractReceipt(createAiExtractReceiptRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiExtractReceipt")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiExtractReceipt")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiExtractReceiptRequest** | **CreateAiExtractReceiptRequest**|  |

### Return type

**CreateAiExtractReceiptResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiGenerateListing"></a>
# **createAiGenerateListing**
> CreateAiMagicListingResponse createAiGenerateListing(createAiGenerateListingRequest)

Generate full listing fields from up to 4 image URLs.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiGenerateListingRequest : CreateAiGenerateListingRequest =  // CreateAiGenerateListingRequest | 
try {
    val result : CreateAiMagicListingResponse = apiInstance.createAiGenerateListing(createAiGenerateListingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiGenerateListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiGenerateListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiGenerateListingRequest** | **CreateAiGenerateListingRequest**|  |

### Return type

**CreateAiMagicListingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiHelp"></a>
# **createAiHelp**
> CreateAiHelpResponse createAiHelp(createAiHelpRequest)

In-app help Q&amp;A grounded in supplied docs.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiHelpRequest : CreateAiHelpRequest =  // CreateAiHelpRequest | 
try {
    val result : CreateAiHelpResponse = apiInstance.createAiHelp(createAiHelpRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiHelp")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiHelp")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiHelpRequest** | **CreateAiHelpRequest**|  |

### Return type

**CreateAiHelpResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiKey"></a>
# **createAiKey**
> CreateAiKeyResponse createAiKey(createAiKeyRequest)

Connect an AI provider key to the store, with scopes and priority.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiKeyRequest : CreateAiKeyRequest =  // CreateAiKeyRequest | 
try {
    val result : CreateAiKeyResponse = apiInstance.createAiKey(createAiKeyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiKey")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiKeyRequest** | **CreateAiKeyRequest**|  | [optional]

### Return type

**CreateAiKeyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiKeyTest"></a>
# **createAiKeyTest**
> CreateAiKeyTestResponse createAiKeyTest(createAiKeyTestRequest)

Test an AI provider key before saving it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiKeyTestRequest : CreateAiKeyTestRequest =  // CreateAiKeyTestRequest | 
try {
    val result : CreateAiKeyTestResponse = apiInstance.createAiKeyTest(createAiKeyTestRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiKeyTest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiKeyTest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiKeyTestRequest** | **CreateAiKeyTestRequest**|  | [optional]

### Return type

**CreateAiKeyTestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiKeyTestById"></a>
# **createAiKeyTestById**
> CreateAiKeyTestResponse createAiKeyTestById(id)

Re-test a saved AI key.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateAiKeyTestResponse = apiInstance.createAiKeyTestById(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiKeyTestById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiKeyTestById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateAiKeyTestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createAiMagicListing"></a>
# **createAiMagicListing**
> CreateAiMagicListingResponse createAiMagicListing(createAiMagicListingRequest)

Generate full listing fields from base64 photos.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createAiMagicListingRequest : CreateAiMagicListingRequest =  // CreateAiMagicListingRequest | 
try {
    val result : CreateAiMagicListingResponse = apiInstance.createAiMagicListing(createAiMagicListingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiMagicListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiMagicListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiMagicListingRequest** | **CreateAiMagicListingRequest**|  |

### Return type

**CreateAiMagicListingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAiTestKey"></a>
# **createAiTestKey**
> CreateAiTestKeyResponse createAiTestKey(updateAiKeyRequest)

Live-ping a candidate BYO-key.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val updateAiKeyRequest : UpdateAiKeyRequest =  // UpdateAiKeyRequest | 
try {
    val result : CreateAiTestKeyResponse = apiInstance.createAiTestKey(updateAiKeyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createAiTestKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createAiTestKey")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAiKeyRequest** | **UpdateAiKeyRequest**|  |

### Return type

**CreateAiTestKeyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingAiImage"></a>
# **createListingAiImage**
> CreateListingAiImageResponse createListingAiImage(createListingAiImageRequest)

Generate a listing photo with the caller&#39;s own image-provider key; the result is marked AI-generated.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createListingAiImageRequest : CreateListingAiImageRequest =  // CreateListingAiImageRequest | 
try {
    val result : CreateListingAiImageResponse = apiInstance.createListingAiImage(createListingAiImageRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createListingAiImage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createListingAiImage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingAiImageRequest** | **CreateListingAiImageRequest**|  | [optional]

### Return type

**CreateListingAiImageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingAiImagePrompt"></a>
# **createListingAiImagePrompt**
> CreateListingAiImagePromptResponse createListingAiImagePrompt(createListingAiImagePromptRequest)

Build the AI product-photo prompt for a listing (no image is generated).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val createListingAiImagePromptRequest : CreateListingAiImagePromptRequest =  // CreateListingAiImagePromptRequest | 
try {
    val result : CreateListingAiImagePromptResponse = apiInstance.createListingAiImagePrompt(createListingAiImagePromptRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#createListingAiImagePrompt")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#createListingAiImagePrompt")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingAiImagePromptRequest** | **CreateListingAiImagePromptRequest**|  | [optional]

### Return type

**CreateListingAiImagePromptResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteAiKey"></a>
# **deleteAiKey**
> SuccessResponse deleteAiKey(provider)

Remove the store&#39;s BYO-key for a provider.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val provider : kotlin.String = provider_example // kotlin.String | 
try {
    val result : SuccessResponse = apiInstance.deleteAiKey(provider)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#deleteAiKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#deleteAiKey")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **provider** | **kotlin.String**|  | [optional] [enum: custom, openai, anthropic, google, groq, openrouter, xai, together]

### Return type

**SuccessResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteAiKeyById"></a>
# **deleteAiKeyById**
> SuccessResponse deleteAiKeyById(id)

Disconnect an AI provider key.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : SuccessResponse = apiInstance.deleteAiKeyById(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#deleteAiKeyById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#deleteAiKeyById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**SuccessResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAiKey"></a>
# **getAiKey**
> GetAiKeyResponse getAiKey()

The store&#39;s AI provider keys with their scopes and priority (never the key).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
try {
    val result : GetAiKeyResponse = apiInstance.getAiKey()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#getAiKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#getAiKey")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAiKeyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAiKeyResolution"></a>
# **getAiKeyResolution**
> GetAiKeyResolutionResponse getAiKeyResolution()

Which key runs each AI feature (store providers, your personal key, Crossly credits) and its calls in the last 30 days.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
try {
    val result : GetAiKeyResolutionResponse = apiInstance.getAiKeyResolution()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#getAiKeyResolution")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#getAiKeyResolution")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAiKeyResolutionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAiProvider"></a>
# **getAiProvider**
> GetAiProviderResponse getAiProvider()

Static catalog of supported AI providers.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
try {
    val result : GetAiProviderResponse = apiInstance.getAiProvider()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#getAiProvider")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#getAiProvider")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAiProviderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAiRouting"></a>
# **getAiRouting**
> GetAiRoutingResponse getAiRouting()

Which AI provider serves each feature of the store, in order, and whether it is on.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
try {
    val result : GetAiRoutingResponse = apiInstance.getAiRouting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#getAiRouting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#getAiRouting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAiRoutingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAiStatus"></a>
# **getAiStatus**
> GetAiStatusResponse getAiStatus()

BYO-key state for the calling user.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
try {
    val result : GetAiStatusResponse = apiInstance.getAiStatus()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#getAiStatus")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#getAiStatus")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAiStatusResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateAiImageConfig"></a>
# **updateAiImageConfig**
> UpdateAiImageConfigResponse updateAiImageConfig(updateAiImageConfigRequest)

Choose the AI image provider/model, independently of the text provider.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val updateAiImageConfigRequest : UpdateAiImageConfigRequest =  // UpdateAiImageConfigRequest | 
try {
    val result : UpdateAiImageConfigResponse = apiInstance.updateAiImageConfig(updateAiImageConfigRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#updateAiImageConfig")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#updateAiImageConfig")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAiImageConfigRequest** | **UpdateAiImageConfigRequest**|  | [optional]

### Return type

**UpdateAiImageConfigResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateAiKey"></a>
# **updateAiKey**
> SuccessResponse updateAiKey(updateAiKeyRequest)

Save a BYO-key for an AI provider on the store and make it the store&#39;s default.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val updateAiKeyRequest : UpdateAiKeyRequest =  // UpdateAiKeyRequest | 
try {
    val result : SuccessResponse = apiInstance.updateAiKey(updateAiKeyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#updateAiKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#updateAiKey")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAiKeyRequest** | **UpdateAiKeyRequest**|  |

### Return type

**SuccessResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateAiKeyById"></a>
# **updateAiKeyById**
> CreateAiKeyResponse updateAiKeyById(id, updateAiKeyByIdRequest)

Edit an AI key: replace it, rename it, or change its scopes, priority and models.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateAiKeyByIdRequest : UpdateAiKeyByIdRequest =  // UpdateAiKeyByIdRequest | 
try {
    val result : CreateAiKeyResponse = apiInstance.updateAiKeyById(id, updateAiKeyByIdRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#updateAiKeyById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#updateAiKeyById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateAiKeyByIdRequest** | **UpdateAiKeyByIdRequest**|  | [optional]

### Return type

**CreateAiKeyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateAiRouting"></a>
# **updateAiRouting**
> UpdateAiRoutingResponse updateAiRouting(scope, updateAiRoutingRequest)

Set one AI feature&#39;s provider chain, model or on/off.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AIApi()
val scope : kotlin.String = scope_example // kotlin.String | 
val updateAiRoutingRequest : UpdateAiRoutingRequest =  // UpdateAiRoutingRequest | 
try {
    val result : UpdateAiRoutingResponse = apiInstance.updateAiRouting(scope, updateAiRoutingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AIApi#updateAiRouting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AIApi#updateAiRouting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **kotlin.String**|  |
 **updateAiRoutingRequest** | **UpdateAiRoutingRequest**|  | [optional]

### Return type

**UpdateAiRoutingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


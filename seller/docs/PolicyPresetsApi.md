# PolicyPresetsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createGeoLocationCheck**](PolicyPresetsApi.md#createGeoLocationCheck) | **POST** /v1/geo/location-check | Check whether a shipping policy ships to an address.
[**createPolicyPreset**](PolicyPresetsApi.md#createPolicyPreset) | **POST** /v1/policy-presets | Create a return / shipping / payment / pricing policy preset.
[**createPolicyPresetDuplicate**](PolicyPresetsApi.md#createPolicyPresetDuplicate) | **POST** /v1/policy-presets/{id}/duplicate | Copy a policy preset (\&quot;&lt;name&gt; (copy)\&quot;, never the default; a pricing copy applies nowhere yet).
[**deletePolicyPreset**](PolicyPresetsApi.md#deletePolicyPreset) | **DELETE** /v1/policy-presets/{id} | Delete a policy preset. Listings that used it switch to the default preset of its kind.
[**getPolicy**](PolicyPresetsApi.md#getPolicy) | **GET** /v1/policies | The store&#39;s shipping / return / payment policy presets by kind, with each kind&#39;s default (X-Storefront-Id, else the default store).
[**getPolicyGeneral**](PolicyPresetsApi.md#getPolicyGeneral) | **GET** /v1/policies/general | Settings that fit no policy kind: vacation mode (schedule, scope, message, auto-actions).
[**getPolicyPreset**](PolicyPresetsApi.md#getPolicyPreset) | **GET** /v1/policy-presets/{id} | One policy: its fields, how many listings use it, where it applies per platform account (use this policy / the marketplace&#39;s own setting / default for that marketplace) with what each marketplace receives, and its history.
[**listPolicyPresetAccounts**](PolicyPresetsApi.md#listPolicyPresetAccounts) | **GET** /v1/policy-presets/accounts | The connected platform accounts a policy can apply to (\&quot;Where this applies\&quot;).
[**listPolicyPresets**](PolicyPresetsApi.md#listPolicyPresets) | **GET** /v1/policy-presets | List the seller&#39;s return / shipping / payment / pricing policy presets (no kind &#x3D; the three listing kinds). meta.migrationNotices lists defaults the policy migration demoted (kind still has no default).
[**updatePolicyGeneral**](PolicyPresetsApi.md#updatePolicyGeneral) | **PUT** /v1/policies/general | Save vacation mode: on now or scheduled, everywhere or chosen accounts, message, auto-actions.
[**updatePolicyPreset**](PolicyPresetsApi.md#updatePolicyPreset) | **PATCH** /v1/policy-presets/{id} | Update a policy preset.
[**updatePolicyPresetApplication**](PolicyPresetsApi.md#updatePolicyPresetApplication) | **PUT** /v1/policy-presets/{id}/applications | Replace where a policy applies: per platform account, push (use this policy), marketplace (the marketplace&#39;s own setting, optionally an eBay business policy id) or off (pricing), and isDefault (default for that marketplace).


<a name="createGeoLocationCheck"></a>
# **createGeoLocationCheck**
> CreateGeoLocationCheckResponse createGeoLocationCheck(createGeoLocationCheckRequest)

Check whether a shipping policy ships to an address.

Pass an unsaved &#x60;policy&#x60; draft or a &#x60;presetId&#x60; (neither &#x3D; your default shipping policy), an &#x60;address&#x60;, and optionally &#x60;consolidateVia&#x60; (a ship-together hub). Returns &#x60;ships&#x60;, and when it does not: &#x60;reason&#x60;, &#x60;stage&#x60; (buyer | hub), &#x60;message&#x60; and the deciding &#x60;rule&#x60;. &#x60;partial&#x60; means a fuller address (state, ZIP) could change the answer. A draft that is not a valid shipping policy is a 422; a presetId that is not yours is a 404.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
val createGeoLocationCheckRequest : CreateGeoLocationCheckRequest =  // CreateGeoLocationCheckRequest | 
try {
    val result : CreateGeoLocationCheckResponse = apiInstance.createGeoLocationCheck(createGeoLocationCheckRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#createGeoLocationCheck")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#createGeoLocationCheck")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createGeoLocationCheckRequest** | **CreateGeoLocationCheckRequest**|  |

### Return type

**CreateGeoLocationCheckResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPolicyPreset"></a>
# **createPolicyPreset**
> CreatePolicyPresetResponse createPolicyPreset(createPolicyPresetRequest)

Create a return / shipping / payment / pricing policy preset.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
val createPolicyPresetRequest : CreatePolicyPresetRequest =  // CreatePolicyPresetRequest | 
try {
    val result : CreatePolicyPresetResponse = apiInstance.createPolicyPreset(createPolicyPresetRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#createPolicyPreset")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#createPolicyPreset")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPolicyPresetRequest** | **CreatePolicyPresetRequest**|  |

### Return type

**CreatePolicyPresetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPolicyPresetDuplicate"></a>
# **createPolicyPresetDuplicate**
> ListPolicyPresetsItem createPolicyPresetDuplicate(id)

Copy a policy preset (\&quot;&lt;name&gt; (copy)\&quot;, never the default; a pricing copy applies nowhere yet).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListPolicyPresetsItem = apiInstance.createPolicyPresetDuplicate(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#createPolicyPresetDuplicate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#createPolicyPresetDuplicate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListPolicyPresetsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deletePolicyPreset"></a>
# **deletePolicyPreset**
> DeletePolicyPresetResponse deletePolicyPreset(id)

Delete a policy preset. Listings that used it switch to the default preset of its kind.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : DeletePolicyPresetResponse = apiInstance.deletePolicyPreset(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#deletePolicyPreset")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#deletePolicyPreset")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**DeletePolicyPresetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPolicy"></a>
# **getPolicy**
> GetPolicyResponse getPolicy()

The store&#39;s shipping / return / payment policy presets by kind, with each kind&#39;s default (X-Storefront-Id, else the default store).

Pass a preset &#x60;id&#x60; as &#x60;policies.shippingPresetId&#x60; / &#x60;returnPresetId&#x60; / &#x60;paymentPresetId&#x60; on POST or PATCH /v1/listings (null &#x3D; the marketplace&#39;s own default). A kind you omit uses &#x60;defaultPresetId&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
try {
    val result : GetPolicyResponse = apiInstance.getPolicy()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#getPolicy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#getPolicy")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetPolicyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPolicyGeneral"></a>
# **getPolicyGeneral**
> GetPolicyGeneralResponse getPolicyGeneral()

Settings that fit no policy kind: vacation mode (schedule, scope, message, auto-actions).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
try {
    val result : GetPolicyGeneralResponse = apiInstance.getPolicyGeneral()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#getPolicyGeneral")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#getPolicyGeneral")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetPolicyGeneralResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPolicyPreset"></a>
# **getPolicyPreset**
> GetPolicyPresetResponse getPolicyPreset(id)

One policy: its fields, how many listings use it, where it applies per platform account (use this policy / the marketplace&#39;s own setting / default for that marketplace) with what each marketplace receives, and its history.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetPolicyPresetResponse = apiInstance.getPolicyPreset(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#getPolicyPreset")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#getPolicyPreset")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetPolicyPresetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPolicyPresetAccounts"></a>
# **listPolicyPresetAccounts**
> ListPolicyPresetAccountsResponse listPolicyPresetAccounts()

The connected platform accounts a policy can apply to (\&quot;Where this applies\&quot;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
try {
    val result : ListPolicyPresetAccountsResponse = apiInstance.listPolicyPresetAccounts()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#listPolicyPresetAccounts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#listPolicyPresetAccounts")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListPolicyPresetAccountsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPolicyPresets"></a>
# **listPolicyPresets**
> ListPolicyPresetsResponse listPolicyPresets(kind)

List the seller&#39;s return / shipping / payment / pricing policy presets (no kind &#x3D; the three listing kinds). meta.migrationNotices lists defaults the policy migration demoted (kind still has no default).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
val kind : kotlin.String = kind_example // kotlin.String | 
try {
    val result : ListPolicyPresetsResponse = apiInstance.listPolicyPresets(kind)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#listPolicyPresets")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#listPolicyPresets")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | **kotlin.String**|  | [optional] [enum: return, shipping, payment, pricing]

### Return type

**ListPolicyPresetsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updatePolicyGeneral"></a>
# **updatePolicyGeneral**
> UpdatePolicyGeneralResponse updatePolicyGeneral(updatePolicyGeneralRequest)

Save vacation mode: on now or scheduled, everywhere or chosen accounts, message, auto-actions.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
val updatePolicyGeneralRequest : UpdatePolicyGeneralRequest =  // UpdatePolicyGeneralRequest | 
try {
    val result : UpdatePolicyGeneralResponse = apiInstance.updatePolicyGeneral(updatePolicyGeneralRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#updatePolicyGeneral")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#updatePolicyGeneral")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updatePolicyGeneralRequest** | **UpdatePolicyGeneralRequest**|  |

### Return type

**UpdatePolicyGeneralResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePolicyPreset"></a>
# **updatePolicyPreset**
> CreatePolicyPresetResponse updatePolicyPreset(id, updatePolicyPresetRequest)

Update a policy preset.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updatePolicyPresetRequest : UpdatePolicyPresetRequest =  // UpdatePolicyPresetRequest | 
try {
    val result : CreatePolicyPresetResponse = apiInstance.updatePolicyPreset(id, updatePolicyPresetRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#updatePolicyPreset")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#updatePolicyPreset")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updatePolicyPresetRequest** | **UpdatePolicyPresetRequest**|  |

### Return type

**CreatePolicyPresetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePolicyPresetApplication"></a>
# **updatePolicyPresetApplication**
> UpdatePolicyPresetApplicationResponse updatePolicyPresetApplication(id, updatePolicyPresetApplicationRequest)

Replace where a policy applies: per platform account, push (use this policy), marketplace (the marketplace&#39;s own setting, optionally an eBay business policy id) or off (pricing), and isDefault (default for that marketplace).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PolicyPresetsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updatePolicyPresetApplicationRequest : UpdatePolicyPresetApplicationRequest =  // UpdatePolicyPresetApplicationRequest | 
try {
    val result : UpdatePolicyPresetApplicationResponse = apiInstance.updatePolicyPresetApplication(id, updatePolicyPresetApplicationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PolicyPresetsApi#updatePolicyPresetApplication")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PolicyPresetsApi#updatePolicyPresetApplication")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updatePolicyPresetApplicationRequest** | **UpdatePolicyPresetApplicationRequest**|  |

### Return type

**UpdatePolicyPresetApplicationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


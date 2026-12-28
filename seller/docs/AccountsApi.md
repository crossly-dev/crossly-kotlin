# AccountsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAccount**](AccountsApi.md#createAccount) | **POST** /v1/accounts | Connect a new platform account (kicks off OAuth or extension handshake).
[**createConnectionCardnexusApiKey**](AccountsApi.md#createConnectionCardnexusApiKey) | **POST** /v1/connections/cardnexus/api-key | Connect CardNexus with a personal API key (validated live before it is stored).
[**createConnectionEbayBusinessPolicyTurnOn**](AccountsApi.md#createConnectionEbayBusinessPolicyTurnOn) | **POST** /v1/connections/{accountId}/ebay-business-policies/turn-on | Turn on eBay Business Policies for an eBay account: opts it in (eBay can take up to 24 h), then Crossly sets up shipping, return and payment policies and publishes the listings that were waiting. Already on: no change.
[**createConnectionEmailCheck**](AccountsApi.md#createConnectionEmailCheck) | **POST** /v1/connections/email/{id}/check | Check an email connection now: sign in to it live (IMAP login, or a working Gmail / Outlook token) and, when that works and it is not paused, scan it straight away. data.ok false carries a plain reason.
[**createConnectionEmailImap**](AccountsApi.md#createConnectionEmailImap) | **POST** /v1/connections/email/imap | Add an IMAP mailbox. The sign-in is verified before it is saved; most providers need an app password. watchedPlatforms picks the marketplaces it is read for (null &#x3D; all).
[**createConnectionEmailImapTest**](AccountsApi.md#createConnectionEmailImapTest) | **POST** /v1/connections/email/imap/test | Check IMAP credentials without saving them. A failure is a 400 with a plain reason.
[**createConnectionLightspeedXToken**](AccountsApi.md#createConnectionLightspeedXToken) | **POST** /v1/connections/lightspeed_x/token | Connect Lightspeed X-Series with a personal token (Setup → Personal tokens, Plus plan) and the store prefix.
[**createConnectionSettingAction**](AccountsApi.md#createConnectionSettingAction) | **POST** /v1/connections/{accountId}/settings/{panelId}/actions/{actionId} | Run a settings panel&#39;s action (sync_business_policies: import the eBay account&#39;s business policies as Crossly policies).
[**createConnectionStoreAttach**](AccountsApi.md#createConnectionStoreAttach) | **POST** /v1/connections/stores/attach | Let this store (X-Storefront-Id) use one of your marketplace accounts.
[**createConnectionStoreCopy**](AccountsApi.md#createConnectionStoreCopy) | **POST** /v1/connections/stores/copy | Let several of your stores use a marketplace account at once.
[**createConnectionStoreDetach**](AccountsApi.md#createConnectionStoreDetach) | **POST** /v1/connections/stores/detach | Stop this store using a marketplace account. The account stays connected for your other stores.
[**createPlatformAccountConnect**](AccountsApi.md#createPlatformAccountConnect) | **POST** /v1/platform-accounts/{platform}/connect | Revive or initiate connection for a cookie platform.
[**createPlatformAccountDisconnect**](AccountsApi.md#createPlatformAccountDisconnect) | **POST** /v1/platform-accounts/{platform}/disconnect | Disconnect every account of a platform (archives the rows and deletes their stored sessions).
[**createPlatformAccountHistoryImport**](AccountsApi.md#createPlatformAccountHistoryImport) | **POST** /v1/platform-accounts/{platform}/history-import | Set how far back to backfill order history + active listings for a platform account (or every pending account of the platform), and run it now.
[**createPlatformAccountRefreshStatus**](AccountsApi.md#createPlatformAccountRefreshStatus) | **POST** /v1/platform-accounts/refresh-status | Run on-demand healthchecks across cookie accounts.
[**deleteAccount**](AccountsApi.md#deleteAccount) | **DELETE** /v1/accounts/{id} | Disconnect a platform account.
[**deleteConnectionById**](AccountsApi.md#deleteConnectionById) | **DELETE** /v1/connections/by-id/{id} | Disconnect a specific OAuth connection by id.
[**deleteConnectionEmail**](AccountsApi.md#deleteConnectionEmail) | **DELETE** /v1/connections/email/{id} | Disconnect an email connection.
[**deleteConnectionEmailImap**](AccountsApi.md#deleteConnectionEmailImap) | **DELETE** /v1/connections/email/imap/{id} | Disconnect an email connection.
[**deleteConnectionOwnApp**](AccountsApi.md#deleteConnectionOwnApp) | **DELETE** /v1/connections/own-apps/{platform} | Remove your own developer app for a marketplace; the connections it authorized are switched off.
[**getChannelAccountHistoryImport**](AccountsApi.md#getChannelAccountHistoryImport) | **GET** /v1/channel-accounts/{accountId}/history-import | Get one platform account&#39;s order-history import window (how far back its past sales and active listings import): days null &#x3D; All time, 0 &#x3D; None, N &#x3D; the last N days; chosen&#x3D;false &#x3D; never chosen.
[**getConnectionEbayBusinessPolicy**](AccountsApi.md#getConnectionEbayBusinessPolicy) | **GET** /v1/connections/{accountId}/ebay-business-policies | Whether an eBay account uses Business Policies (off, turning_on, on), and the publishes waiting for them.
[**getConnectionEmail**](AccountsApi.md#getConnectionEmail) | **GET** /v1/connections/email/{id} | One email connection: health, last scan, the marketplaces it watches and its 7-day counts.
[**getConnectionExtensionOnline**](AccountsApi.md#getConnectionExtensionOnline) | **GET** /v1/connections/extension-online | Check if the browser extension is online.
[**getConnectionPolicyManagementOption**](AccountsApi.md#getConnectionPolicyManagementOption) | **GET** /v1/connections/policy-management/{connectionId}/options/{source} | List the live options a marketplace policy field offers (e.g. Allegro delivery methods).
[**getConnectionSetting**](AccountsApi.md#getConnectionSetting) | **GET** /v1/connections/{accountId}/settings/{panelId} | One of a marketplace account&#39;s settings panels: every field&#39;s saved value, else its default.
[**getConnectionStore**](AccountsApi.md#getConnectionStore) | **GET** /v1/connections/stores | Your stores and which marketplace accounts each may use (its default per platform, and the store each account was connected from).
[**getOauthInit**](AccountsApi.md#getOauthInit) | **GET** /v1/oauth/{platform}/init | Return the OAuth authorize URL for an API-track platform.
[**getPlatformLimit**](AccountsApi.md#getPlatformLimit) | **GET** /v1/platforms/limits | eBay free-tier + Etsy fees aggregate.
[**listAccounts**](AccountsApi.md#listAccounts) | **GET** /v1/accounts | List your connected platform accounts.
[**listConnectionEmail**](AccountsApi.md#listConnectionEmail) | **GET** /v1/connections/email | List email connections (mailboxes Crossly reads marketplace email from).
[**listConnectionEmailEmails**](AccountsApi.md#listConnectionEmailEmails) | **GET** /v1/connections/email/{id}/emails | An email connection&#39;s inbox: the marketplace emails Crossly picked up from it and what it did with each, newest first. Filter by platform, type, matched/unmatched and date; page with next_cursor.
[**listConnectionHealth**](AccountsApi.md#listConnectionHealth) | **GET** /v1/connections/health | Each marketplace account with its expiry forecast and what depends on it (automations, detection rules, listings at risk).
[**listConnectionOwnApps**](AccountsApi.md#listConnectionOwnApps) | **GET** /v1/connections/own-apps | List the marketplaces you can connect with your own developer app, and what you&#39;ve saved.
[**listConnectionPolicyManagement**](AccountsApi.md#listConnectionPolicyManagement) | **GET** /v1/connections/policy-management | List eBay and Etsy accounts with whether Crossly manages their policies.
[**listConnections**](AccountsApi.md#listConnections) | **GET** /v1/connections | List OAuth-connected API platforms, each flagged with whether this store (X-Storefront-Id) uses it.
[**listPlatforms**](AccountsApi.md#listPlatforms) | **GET** /v1/platforms | List marketplaces with their availability (connect, own_app, coming_soon) and capability chips.
[**updateChannelAccountHistoryImport**](AccountsApi.md#updateChannelAccountHistoryImport) | **PUT** /v1/channel-accounts/{accountId}/history-import | Set one platform account&#39;s order-history import window (how far back its past sales and active listings import). Runs the one-time backfill now when the account has not had it yet.
[**updateConnectionEmail**](AccountsApi.md#updateConnectionEmail) | **PATCH** /v1/connections/email/{id} | Change an email connection: label, watchedPlatforms (null &#x3D; every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).
[**updateConnectionEmailImap**](AccountsApi.md#updateConnectionEmailImap) | **PATCH** /v1/connections/email/imap/{id} | Change an email connection: label, watchedPlatforms (null &#x3D; every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).
[**updateConnectionOwnApp**](AccountsApi.md#updateConnectionOwnApp) | **PUT** /v1/connections/own-apps/{platform} | Save your own developer app for a marketplace (client id, secret and any required parameters).
[**updateConnectionPolicyManagement**](AccountsApi.md#updateConnectionPolicyManagement) | **PUT** /v1/connections/policy-management/{connectionId} | Turn Crossly policy management on or off for one eBay or Etsy account.
[**updateConnectionSetting**](AccountsApi.md#updateConnectionSetting) | **PATCH** /v1/connections/{accountId}/settings/{panelId} | Change some fields of a marketplace account&#39;s settings panel (null puts a field back to its default).
[**updatePlatformPreference**](AccountsApi.md#updatePlatformPreference) | **PATCH** /v1/platforms/{platform}/preferences | Update per-platform connection preferences.


<a name="createAccount"></a>
# **createAccount**
> CreateAccountResponse createAccount(createAccountRequest)

Connect a new platform account (kicks off OAuth or extension handshake).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val createAccountRequest : CreateAccountRequest =  // CreateAccountRequest | 
try {
    val result : CreateAccountResponse = apiInstance.createAccount(createAccountRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createAccount")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createAccount")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAccountRequest** | **CreateAccountRequest**|  |

### Return type

**CreateAccountResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createConnectionCardnexusApiKey"></a>
# **createConnectionCardnexusApiKey**
> CreateConnectionCardnexusApiKeyResponse createConnectionCardnexusApiKey(updateWeb3MarketplaceKeyRequest)

Connect CardNexus with a personal API key (validated live before it is stored).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val updateWeb3MarketplaceKeyRequest : UpdateWeb3MarketplaceKeyRequest =  // UpdateWeb3MarketplaceKeyRequest | 
try {
    val result : CreateConnectionCardnexusApiKeyResponse = apiInstance.createConnectionCardnexusApiKey(updateWeb3MarketplaceKeyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createConnectionCardnexusApiKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createConnectionCardnexusApiKey")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateWeb3MarketplaceKeyRequest** | **UpdateWeb3MarketplaceKeyRequest**|  |

### Return type

**CreateConnectionCardnexusApiKeyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createConnectionEbayBusinessPolicyTurnOn"></a>
# **createConnectionEbayBusinessPolicyTurnOn**
> GetConnectionEbayBusinessPolicyResponse createConnectionEbayBusinessPolicyTurnOn(accountId)

Turn on eBay Business Policies for an eBay account: opts it in (eBay can take up to 24 h), then Crossly sets up shipping, return and payment policies and publishes the listings that were waiting. Already on: no change.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val accountId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | The eBay OAuth connection id (GET /v1/connections).
try {
    val result : GetConnectionEbayBusinessPolicyResponse = apiInstance.createConnectionEbayBusinessPolicyTurnOn(accountId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createConnectionEbayBusinessPolicyTurnOn")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createConnectionEbayBusinessPolicyTurnOn")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **java.util.UUID**| The eBay OAuth connection id (GET /v1/connections). |

### Return type

**GetConnectionEbayBusinessPolicyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createConnectionEmailCheck"></a>
# **createConnectionEmailCheck**
> CreateConnectionEmailCheckResponse createConnectionEmailCheck(id)

Check an email connection now: sign in to it live (IMAP login, or a working Gmail / Outlook token) and, when that works and it is not paused, scan it straight away. data.ok false carries a plain reason.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateConnectionEmailCheckResponse = apiInstance.createConnectionEmailCheck(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createConnectionEmailCheck")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createConnectionEmailCheck")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateConnectionEmailCheckResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createConnectionEmailImap"></a>
# **createConnectionEmailImap**
> CreateConnectionEmailImapResponse createConnectionEmailImap(createConnectionEmailImapRequest)

Add an IMAP mailbox. The sign-in is verified before it is saved; most providers need an app password. watchedPlatforms picks the marketplaces it is read for (null &#x3D; all).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val createConnectionEmailImapRequest : CreateConnectionEmailImapRequest =  // CreateConnectionEmailImapRequest | 
try {
    val result : CreateConnectionEmailImapResponse = apiInstance.createConnectionEmailImap(createConnectionEmailImapRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createConnectionEmailImap")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createConnectionEmailImap")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionEmailImapRequest** | **CreateConnectionEmailImapRequest**|  |

### Return type

**CreateConnectionEmailImapResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createConnectionEmailImapTest"></a>
# **createConnectionEmailImapTest**
> CreateConnectionEmailImapTestResponse createConnectionEmailImapTest(createConnectionEmailImapTestRequest)

Check IMAP credentials without saving them. A failure is a 400 with a plain reason.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val createConnectionEmailImapTestRequest : CreateConnectionEmailImapTestRequest =  // CreateConnectionEmailImapTestRequest | 
try {
    val result : CreateConnectionEmailImapTestResponse = apiInstance.createConnectionEmailImapTest(createConnectionEmailImapTestRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createConnectionEmailImapTest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createConnectionEmailImapTest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionEmailImapTestRequest** | **CreateConnectionEmailImapTestRequest**|  |

### Return type

**CreateConnectionEmailImapTestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createConnectionLightspeedXToken"></a>
# **createConnectionLightspeedXToken**
> CreateConnectionLightspeedXTokenResponse createConnectionLightspeedXToken(createConnectionLightspeedXTokenRequest)

Connect Lightspeed X-Series with a personal token (Setup → Personal tokens, Plus plan) and the store prefix.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val createConnectionLightspeedXTokenRequest : CreateConnectionLightspeedXTokenRequest =  // CreateConnectionLightspeedXTokenRequest | 
try {
    val result : CreateConnectionLightspeedXTokenResponse = apiInstance.createConnectionLightspeedXToken(createConnectionLightspeedXTokenRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createConnectionLightspeedXToken")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createConnectionLightspeedXToken")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionLightspeedXTokenRequest** | **CreateConnectionLightspeedXTokenRequest**|  |

### Return type

**CreateConnectionLightspeedXTokenResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createConnectionSettingAction"></a>
# **createConnectionSettingAction**
> CreateConnectionSettingActionResponse createConnectionSettingAction(accountId, panelId, actionId)

Run a settings panel&#39;s action (sync_business_policies: import the eBay account&#39;s business policies as Crossly policies).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val accountId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | A marketplace account id (browser-session account or OAuth / key connection).
val panelId : kotlin.String = panelId_example // kotlin.String | The settings panel; which ones an account has depends on its marketplace.
val actionId : kotlin.String = actionId_example // kotlin.String | 
try {
    val result : CreateConnectionSettingActionResponse = apiInstance.createConnectionSettingAction(accountId, panelId, actionId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createConnectionSettingAction")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createConnectionSettingAction")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **java.util.UUID**| A marketplace account id (browser-session account or OAuth / key connection). |
 **panelId** | **kotlin.String**| The settings panel; which ones an account has depends on its marketplace. | [enum: offer_defaults, mercari_smart_pricing, ebay_offers_and_policies, poshmark_listing_defaults, bump_defaults, whatnot_defaults]
 **actionId** | **kotlin.String**|  | [enum: sync_business_policies]

### Return type

**CreateConnectionSettingActionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createConnectionStoreAttach"></a>
# **createConnectionStoreAttach**
> CreateConnectionStoreAttachResponse createConnectionStoreAttach(createConnectionStoreAttachRequest)

Let this store (X-Storefront-Id) use one of your marketplace accounts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val createConnectionStoreAttachRequest : CreateConnectionStoreAttachRequest =  // CreateConnectionStoreAttachRequest | 
try {
    val result : CreateConnectionStoreAttachResponse = apiInstance.createConnectionStoreAttach(createConnectionStoreAttachRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createConnectionStoreAttach")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createConnectionStoreAttach")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionStoreAttachRequest** | **CreateConnectionStoreAttachRequest**|  | [optional]

### Return type

**CreateConnectionStoreAttachResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createConnectionStoreCopy"></a>
# **createConnectionStoreCopy**
> CreateConnectionStoreCopyResponse createConnectionStoreCopy(createConnectionStoreCopyRequest)

Let several of your stores use a marketplace account at once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val createConnectionStoreCopyRequest : CreateConnectionStoreCopyRequest =  // CreateConnectionStoreCopyRequest | 
try {
    val result : CreateConnectionStoreCopyResponse = apiInstance.createConnectionStoreCopy(createConnectionStoreCopyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createConnectionStoreCopy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createConnectionStoreCopy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionStoreCopyRequest** | **CreateConnectionStoreCopyRequest**|  | [optional]

### Return type

**CreateConnectionStoreCopyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createConnectionStoreDetach"></a>
# **createConnectionStoreDetach**
> CreateConnectionStoreDetachResponse createConnectionStoreDetach(createConnectionStoreAttachRequest)

Stop this store using a marketplace account. The account stays connected for your other stores.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val createConnectionStoreAttachRequest : CreateConnectionStoreAttachRequest =  // CreateConnectionStoreAttachRequest | 
try {
    val result : CreateConnectionStoreDetachResponse = apiInstance.createConnectionStoreDetach(createConnectionStoreAttachRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createConnectionStoreDetach")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createConnectionStoreDetach")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionStoreAttachRequest** | **CreateConnectionStoreAttachRequest**|  | [optional]

### Return type

**CreateConnectionStoreDetachResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPlatformAccountConnect"></a>
# **createPlatformAccountConnect**
> CreatePlatformAccountConnectResponse createPlatformAccountConnect(platform, createPlatformAccountConnectRequest)

Revive or initiate connection for a cookie platform.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val platform : kotlin.String = platform_example // kotlin.String | 
val createPlatformAccountConnectRequest : CreatePlatformAccountConnectRequest =  // CreatePlatformAccountConnectRequest | 
try {
    val result : CreatePlatformAccountConnectResponse = apiInstance.createPlatformAccountConnect(platform, createPlatformAccountConnectRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createPlatformAccountConnect")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createPlatformAccountConnect")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**|  |
 **createPlatformAccountConnectRequest** | **CreatePlatformAccountConnectRequest**|  | [optional]

### Return type

**CreatePlatformAccountConnectResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPlatformAccountDisconnect"></a>
# **createPlatformAccountDisconnect**
> CreatePlatformAccountDisconnectResponse createPlatformAccountDisconnect(platform)

Disconnect every account of a platform (archives the rows and deletes their stored sessions).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val platform : kotlin.String = platform_example // kotlin.String | 
try {
    val result : CreatePlatformAccountDisconnectResponse = apiInstance.createPlatformAccountDisconnect(platform)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createPlatformAccountDisconnect")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createPlatformAccountDisconnect")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**|  |

### Return type

**CreatePlatformAccountDisconnectResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createPlatformAccountHistoryImport"></a>
# **createPlatformAccountHistoryImport**
> CreatePlatformAccountHistoryImportResponse createPlatformAccountHistoryImport(platform, createPlatformAccountHistoryImportRequest)

Set how far back to backfill order history + active listings for a platform account (or every pending account of the platform), and run it now.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val platform : kotlin.String = platform_example // kotlin.String | 
val createPlatformAccountHistoryImportRequest : CreatePlatformAccountHistoryImportRequest =  // CreatePlatformAccountHistoryImportRequest | 
try {
    val result : CreatePlatformAccountHistoryImportResponse = apiInstance.createPlatformAccountHistoryImport(platform, createPlatformAccountHistoryImportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createPlatformAccountHistoryImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createPlatformAccountHistoryImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**|  |
 **createPlatformAccountHistoryImportRequest** | **CreatePlatformAccountHistoryImportRequest**|  |

### Return type

**CreatePlatformAccountHistoryImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPlatformAccountRefreshStatus"></a>
# **createPlatformAccountRefreshStatus**
> CreatePlatformAccountRefreshStatusResponse createPlatformAccountRefreshStatus()

Run on-demand healthchecks across cookie accounts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : CreatePlatformAccountRefreshStatusResponse = apiInstance.createPlatformAccountRefreshStatus()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#createPlatformAccountRefreshStatus")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#createPlatformAccountRefreshStatus")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreatePlatformAccountRefreshStatusResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteAccount"></a>
# **deleteAccount**
> OkResponse deleteAccount(id)

Disconnect a platform account.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteAccount(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#deleteAccount")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#deleteAccount")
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

<a name="deleteConnectionById"></a>
# **deleteConnectionById**
> SuccessResponse deleteConnectionById(id)

Disconnect a specific OAuth connection by id.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : SuccessResponse = apiInstance.deleteConnectionById(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#deleteConnectionById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#deleteConnectionById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**SuccessResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteConnectionEmail"></a>
# **deleteConnectionEmail**
> DeleteConnectionEmailResponse deleteConnectionEmail(id)

Disconnect an email connection.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : DeleteConnectionEmailResponse = apiInstance.deleteConnectionEmail(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#deleteConnectionEmail")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#deleteConnectionEmail")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**DeleteConnectionEmailResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteConnectionEmailImap"></a>
# **deleteConnectionEmailImap**
> DeleteConnectionEmailResponse deleteConnectionEmailImap(id)

Disconnect an email connection.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : DeleteConnectionEmailResponse = apiInstance.deleteConnectionEmailImap(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#deleteConnectionEmailImap")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#deleteConnectionEmailImap")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**DeleteConnectionEmailResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteConnectionOwnApp"></a>
# **deleteConnectionOwnApp**
> DeleteConnectionOwnAppResponse deleteConnectionOwnApp(platform)

Remove your own developer app for a marketplace; the connections it authorized are switched off.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val platform : kotlin.String = platform_example // kotlin.String | 
try {
    val result : DeleteConnectionOwnAppResponse = apiInstance.deleteConnectionOwnApp(platform)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#deleteConnectionOwnApp")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#deleteConnectionOwnApp")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**|  |

### Return type

**DeleteConnectionOwnAppResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getChannelAccountHistoryImport"></a>
# **getChannelAccountHistoryImport**
> GetChannelAccountHistoryImportResponse getChannelAccountHistoryImport(accountId)

Get one platform account&#39;s order-history import window (how far back its past sales and active listings import): days null &#x3D; All time, 0 &#x3D; None, N &#x3D; the last N days; chosen&#x3D;false &#x3D; never chosen.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val accountId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetChannelAccountHistoryImportResponse = apiInstance.getChannelAccountHistoryImport(accountId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#getChannelAccountHistoryImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#getChannelAccountHistoryImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **java.util.UUID**|  |

### Return type

**GetChannelAccountHistoryImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getConnectionEbayBusinessPolicy"></a>
# **getConnectionEbayBusinessPolicy**
> GetConnectionEbayBusinessPolicyResponse getConnectionEbayBusinessPolicy(accountId)

Whether an eBay account uses Business Policies (off, turning_on, on), and the publishes waiting for them.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val accountId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | The eBay OAuth connection id (GET /v1/connections).
try {
    val result : GetConnectionEbayBusinessPolicyResponse = apiInstance.getConnectionEbayBusinessPolicy(accountId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#getConnectionEbayBusinessPolicy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#getConnectionEbayBusinessPolicy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **java.util.UUID**| The eBay OAuth connection id (GET /v1/connections). |

### Return type

**GetConnectionEbayBusinessPolicyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getConnectionEmail"></a>
# **getConnectionEmail**
> GetConnectionEmailResponse getConnectionEmail(id)

One email connection: health, last scan, the marketplaces it watches and its 7-day counts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetConnectionEmailResponse = apiInstance.getConnectionEmail(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#getConnectionEmail")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#getConnectionEmail")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetConnectionEmailResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getConnectionExtensionOnline"></a>
# **getConnectionExtensionOnline**
> GetConnectionExtensionOnlineResponse getConnectionExtensionOnline()

Check if the browser extension is online.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : GetConnectionExtensionOnlineResponse = apiInstance.getConnectionExtensionOnline()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#getConnectionExtensionOnline")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#getConnectionExtensionOnline")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetConnectionExtensionOnlineResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getConnectionPolicyManagementOption"></a>
# **getConnectionPolicyManagementOption**
> GetConnectionPolicyManagementOptionResponse getConnectionPolicyManagementOption(connectionId, source)

List the live options a marketplace policy field offers (e.g. Allegro delivery methods).

For one of your managed connections, the choices a preset&#39;s &#x60;platformFields&#x60; picker offers, from the marketplace (&#x60;source&#x60; is the field&#39;s &#x60;optionsSource&#x60;, e.g. &#x60;delivery-methods&#x60;). An unknown connection or source is a 404.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val connectionId : kotlin.String = connectionId_example // kotlin.String | 
val source : kotlin.String = source_example // kotlin.String | 
try {
    val result : GetConnectionPolicyManagementOptionResponse = apiInstance.getConnectionPolicyManagementOption(connectionId, source)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#getConnectionPolicyManagementOption")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#getConnectionPolicyManagementOption")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connectionId** | **kotlin.String**|  |
 **source** | **kotlin.String**|  |

### Return type

**GetConnectionPolicyManagementOptionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getConnectionSetting"></a>
# **getConnectionSetting**
> GetConnectionSettingResponse getConnectionSetting(accountId, panelId)

One of a marketplace account&#39;s settings panels: every field&#39;s saved value, else its default.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val accountId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | A marketplace account id (browser-session account or OAuth / key connection).
val panelId : kotlin.String = panelId_example // kotlin.String | The settings panel; which ones an account has depends on its marketplace.
try {
    val result : GetConnectionSettingResponse = apiInstance.getConnectionSetting(accountId, panelId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#getConnectionSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#getConnectionSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **java.util.UUID**| A marketplace account id (browser-session account or OAuth / key connection). |
 **panelId** | **kotlin.String**| The settings panel; which ones an account has depends on its marketplace. | [enum: offer_defaults, mercari_smart_pricing, ebay_offers_and_policies, poshmark_listing_defaults, bump_defaults, whatnot_defaults]

### Return type

**GetConnectionSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getConnectionStore"></a>
# **getConnectionStore**
> GetConnectionStoreResponse getConnectionStore()

Your stores and which marketplace accounts each may use (its default per platform, and the store each account was connected from).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : GetConnectionStoreResponse = apiInstance.getConnectionStore()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#getConnectionStore")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#getConnectionStore")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetConnectionStoreResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOauthInit"></a>
# **getOauthInit**
> GetOauthInitResponse getOauthInit(platform, shop, region, siteUrl)

Return the OAuth authorize URL for an API-track platform.

Most platforms return &#x60;{ url }&#x60; (Shopify, Etsy, Amazon and the other marketplaces Atlas Connections connects: the URL Atlas returns for this seller). Bonanza adds &#x60;{ oneShot: true }&#x60;. WooCommerce requires &#x60;?siteUrl&#x3D;...&#x60;. Walmart (and CardNexus before its approval link) returns &#x60;{ status: \&quot;own_credentials\&quot;, connectWith, docsUrl, message }&#x60;: connect with your own keys. An own_app marketplace (GET /api/v1/platforms) needs your app saved first (PUT /api/v1/connections/own-apps/:platform), else 400 own_app_required.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val platform : kotlin.String = platform_example // kotlin.String | 
val shop : kotlin.String = shop_example // kotlin.String | 
val region : kotlin.String = region_example // kotlin.String | 
val siteUrl : kotlin.String = siteUrl_example // kotlin.String | 
try {
    val result : GetOauthInitResponse = apiInstance.getOauthInit(platform, shop, region, siteUrl)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#getOauthInit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#getOauthInit")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**|  |
 **shop** | **kotlin.String**|  | [optional]
 **region** | **kotlin.String**|  | [optional]
 **siteUrl** | **kotlin.String**|  | [optional]

### Return type

**GetOauthInitResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPlatformLimit"></a>
# **getPlatformLimit**
> GetPlatformLimitResponse getPlatformLimit()

eBay free-tier + Etsy fees aggregate.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : GetPlatformLimitResponse = apiInstance.getPlatformLimit()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#getPlatformLimit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#getPlatformLimit")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetPlatformLimitResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listAccounts"></a>
# **listAccounts**
> ListAccountsResponse listAccounts()

List your connected platform accounts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : ListAccountsResponse = apiInstance.listAccounts()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#listAccounts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#listAccounts")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListAccountsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listConnectionEmail"></a>
# **listConnectionEmail**
> ListConnectionEmailResponse listConnectionEmail()

List email connections (mailboxes Crossly reads marketplace email from).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : ListConnectionEmailResponse = apiInstance.listConnectionEmail()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#listConnectionEmail")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#listConnectionEmail")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListConnectionEmailResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listConnectionEmailEmails"></a>
# **listConnectionEmailEmails**
> ListConnectionEmailEmailsResponse listConnectionEmailEmails(id, q, platform, type, match, from, to, cursor, limit)

An email connection&#39;s inbox: the marketplace emails Crossly picked up from it and what it did with each, newest first. Filter by platform, type, matched/unmatched and date; page with next_cursor.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val q : kotlin.String = q_example // kotlin.String | 
val platform : kotlin.String = platform_example // kotlin.String | 
val type : kotlin.String = type_example // kotlin.String | 
val match : kotlin.String = match_example // kotlin.String | 
val from : java.time.LocalDate = 2013-10-20 // java.time.LocalDate | 
val to : java.time.LocalDate = 2013-10-20 // java.time.LocalDate | 
val cursor : kotlin.String = cursor_example // kotlin.String | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListConnectionEmailEmailsResponse = apiInstance.listConnectionEmailEmails(id, q, platform, type, match, from, to, cursor, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#listConnectionEmailEmails")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#listConnectionEmailEmails")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **q** | **kotlin.String**|  | [optional]
 **platform** | **kotlin.String**|  | [optional]
 **type** | **kotlin.String**|  | [optional] [enum: sale, offer, shipped, delist, label, message, cancel, payout, notice]
 **match** | **kotlin.String**|  | [optional] [enum: matched, unmatched]
 **from** | **java.time.LocalDate**|  | [optional]
 **to** | **java.time.LocalDate**|  | [optional]
 **cursor** | **kotlin.String**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional] [default to 25]

### Return type

**ListConnectionEmailEmailsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listConnectionHealth"></a>
# **listConnectionHealth**
> ListConnectionHealthResponse listConnectionHealth()

Each marketplace account with its expiry forecast and what depends on it (automations, detection rules, listings at risk).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : ListConnectionHealthResponse = apiInstance.listConnectionHealth()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#listConnectionHealth")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#listConnectionHealth")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListConnectionHealthResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listConnectionOwnApps"></a>
# **listConnectionOwnApps**
> ListConnectionOwnAppsResponse listConnectionOwnApps()

List the marketplaces you can connect with your own developer app, and what you&#39;ve saved.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : ListConnectionOwnAppsResponse = apiInstance.listConnectionOwnApps()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#listConnectionOwnApps")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#listConnectionOwnApps")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListConnectionOwnAppsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listConnectionPolicyManagement"></a>
# **listConnectionPolicyManagement**
> ListConnectionPolicyManagementResponse listConnectionPolicyManagement()

List eBay and Etsy accounts with whether Crossly manages their policies.

One row per connected eBay or Etsy account: &#x60;eligible&#x60; (eBay only on EBAY_US), &#x60;managed&#x60; (Crossly keeps its policies / shipping profiles in step with your default presets) and sync &#x60;notes&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : ListConnectionPolicyManagementResponse = apiInstance.listConnectionPolicyManagement()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#listConnectionPolicyManagement")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#listConnectionPolicyManagement")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListConnectionPolicyManagementResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listConnections"></a>
# **listConnections**
> ListConnectionsResponse listConnections()

List OAuth-connected API platforms, each flagged with whether this store (X-Storefront-Id) uses it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : ListConnectionsResponse = apiInstance.listConnections()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#listConnections")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#listConnections")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListConnectionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPlatforms"></a>
# **listPlatforms**
> ListPlatformsResponse listPlatforms()

List marketplaces with their availability (connect, own_app, coming_soon) and capability chips.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
try {
    val result : ListPlatformsResponse = apiInstance.listPlatforms()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#listPlatforms")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#listPlatforms")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListPlatformsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateChannelAccountHistoryImport"></a>
# **updateChannelAccountHistoryImport**
> UpdateChannelAccountHistoryImportResponse updateChannelAccountHistoryImport(accountId, updateChannelAccountHistoryImportRequest)

Set one platform account&#39;s order-history import window (how far back its past sales and active listings import). Runs the one-time backfill now when the account has not had it yet.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val accountId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateChannelAccountHistoryImportRequest : UpdateChannelAccountHistoryImportRequest =  // UpdateChannelAccountHistoryImportRequest | 
try {
    val result : UpdateChannelAccountHistoryImportResponse = apiInstance.updateChannelAccountHistoryImport(accountId, updateChannelAccountHistoryImportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#updateChannelAccountHistoryImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#updateChannelAccountHistoryImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **java.util.UUID**|  |
 **updateChannelAccountHistoryImportRequest** | **UpdateChannelAccountHistoryImportRequest**|  |

### Return type

**UpdateChannelAccountHistoryImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateConnectionEmail"></a>
# **updateConnectionEmail**
> UpdateConnectionEmailResponse updateConnectionEmail(id, updateConnectionEmailImapRequest)

Change an email connection: label, watchedPlatforms (null &#x3D; every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateConnectionEmailImapRequest : UpdateConnectionEmailImapRequest =  // UpdateConnectionEmailImapRequest | 
try {
    val result : UpdateConnectionEmailResponse = apiInstance.updateConnectionEmail(id, updateConnectionEmailImapRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#updateConnectionEmail")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#updateConnectionEmail")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateConnectionEmailImapRequest** | **UpdateConnectionEmailImapRequest**|  |

### Return type

**UpdateConnectionEmailResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateConnectionEmailImap"></a>
# **updateConnectionEmailImap**
> UpdateConnectionEmailResponse updateConnectionEmailImap(id, updateConnectionEmailImapRequest)

Change an email connection: label, watchedPlatforms (null &#x3D; every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateConnectionEmailImapRequest : UpdateConnectionEmailImapRequest =  // UpdateConnectionEmailImapRequest | 
try {
    val result : UpdateConnectionEmailResponse = apiInstance.updateConnectionEmailImap(id, updateConnectionEmailImapRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#updateConnectionEmailImap")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#updateConnectionEmailImap")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateConnectionEmailImapRequest** | **UpdateConnectionEmailImapRequest**|  |

### Return type

**UpdateConnectionEmailResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateConnectionOwnApp"></a>
# **updateConnectionOwnApp**
> UpdateConnectionOwnAppResponse updateConnectionOwnApp(platform, updateConnectionOwnAppRequest)

Save your own developer app for a marketplace (client id, secret and any required parameters).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val platform : kotlin.String = platform_example // kotlin.String | 
val updateConnectionOwnAppRequest : UpdateConnectionOwnAppRequest =  // UpdateConnectionOwnAppRequest | 
try {
    val result : UpdateConnectionOwnAppResponse = apiInstance.updateConnectionOwnApp(platform, updateConnectionOwnAppRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#updateConnectionOwnApp")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#updateConnectionOwnApp")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**|  |
 **updateConnectionOwnAppRequest** | **UpdateConnectionOwnAppRequest**|  |

### Return type

**UpdateConnectionOwnAppResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateConnectionPolicyManagement"></a>
# **updateConnectionPolicyManagement**
> ListConnectionPolicyManagementItem updateConnectionPolicyManagement(connectionId, updateConnectionPolicyManagementRequest)

Turn Crossly policy management on or off for one eBay or Etsy account.

Body &#x60;{ managed: boolean }&#x60;. On: Crossly may overwrite that account&#39;s own policies with your default presets and queues a sync now (409 for an ineligible account, e.g. non-US eBay). Off: Crossly stops touching them. A connection that is not yours (or not eBay/Etsy) is a 404.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val connectionId : kotlin.String = connectionId_example // kotlin.String | 
val updateConnectionPolicyManagementRequest : UpdateConnectionPolicyManagementRequest =  // UpdateConnectionPolicyManagementRequest | 
try {
    val result : ListConnectionPolicyManagementItem = apiInstance.updateConnectionPolicyManagement(connectionId, updateConnectionPolicyManagementRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#updateConnectionPolicyManagement")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#updateConnectionPolicyManagement")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connectionId** | **kotlin.String**|  |
 **updateConnectionPolicyManagementRequest** | **UpdateConnectionPolicyManagementRequest**|  |

### Return type

**ListConnectionPolicyManagementItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateConnectionSetting"></a>
# **updateConnectionSetting**
> GetConnectionSettingResponse updateConnectionSetting(accountId, panelId, requestBody)

Change some fields of a marketplace account&#39;s settings panel (null puts a field back to its default).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val accountId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | A marketplace account id (browser-session account or OAuth / key connection).
val panelId : kotlin.String = panelId_example // kotlin.String | The settings panel; which ones an account has depends on its marketplace.
val requestBody : kotlin.collections.Map<kotlin.String, kotlin.Any> =  // kotlin.collections.Map<kotlin.String, kotlin.Any> | 
try {
    val result : GetConnectionSettingResponse = apiInstance.updateConnectionSetting(accountId, panelId, requestBody)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#updateConnectionSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#updateConnectionSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **java.util.UUID**| A marketplace account id (browser-session account or OAuth / key connection). |
 **panelId** | **kotlin.String**| The settings panel; which ones an account has depends on its marketplace. | [enum: offer_defaults, mercari_smart_pricing, ebay_offers_and_policies, poshmark_listing_defaults, bump_defaults, whatnot_defaults]
 **requestBody** | **kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**|  |

### Return type

**GetConnectionSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePlatformPreference"></a>
# **updatePlatformPreference**
> UpdatePlatformPreferenceResponse updatePlatformPreference(platform, updatePlatformPreferenceRequest, connectionId)

Update per-platform connection preferences.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AccountsApi()
val platform : kotlin.String = platform_example // kotlin.String | 
val updatePlatformPreferenceRequest : UpdatePlatformPreferenceRequest =  // UpdatePlatformPreferenceRequest | 
val connectionId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : UpdatePlatformPreferenceResponse = apiInstance.updatePlatformPreference(platform, updatePlatformPreferenceRequest, connectionId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AccountsApi#updatePlatformPreference")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AccountsApi#updatePlatformPreference")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**|  |
 **updatePlatformPreferenceRequest** | **UpdatePlatformPreferenceRequest**|  |
 **connectionId** | **java.util.UUID**|  | [optional]

### Return type

**UpdatePlatformPreferenceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


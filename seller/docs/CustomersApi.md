# CustomersApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createCustomerBulkDelete**](CustomersApi.md#createCustomerBulkDelete) | **POST** /v1/customers/bulk-delete | Bulk blocklist customer handles.
[**createCustomerBulkExport**](CustomersApi.md#createCustomerBulkExport) | **POST** /v1/customers/bulk-export | Bulk export aggregated customers as CSV.
[**createCustomerRefreshProfile**](CustomersApi.md#createCustomerRefreshProfile) | **POST** /v1/customers/{handle}/refresh-profile | Queue a fresh read of a customer&#39;s buyer profiles on every platform they ordered on.
[**createCustomerSendCoupon**](CustomersApi.md#createCustomerSendCoupon) | **POST** /v1/customers/{handle}/send-coupon | Make a single-use coupon for a customer (a quick % off, or a copy of one of your codes) and send it in the buyer&#39;s thread.
[**createLoyaltyAirdropCancel**](CustomersApi.md#createLoyaltyAirdropCancel) | **POST** /v1/loyalty/airdrops/{id}/cancel | Cancel a queued or failed airdrop (one already sent is the member’s).
[**createLoyaltyAirdropCheck**](CustomersApi.md#createLoyaltyAirdropCheck) | **POST** /v1/loyalty/airdrops/{id}/check | Read a submitted airdrop’s receipt again now.
[**createLoyaltyAirdropPrepare**](CustomersApi.md#createLoyaltyAirdropPrepare) | **POST** /v1/loyalty/airdrops/{id}/prepare | The mint transaction for your launch owner wallet to send: chain, from, to (your launch contract) and calldata, to the member’s verified wallet. Refused airdrop_not_sendable with a reason when it cannot be built.
[**createLoyaltyAirdropSubmit**](CustomersApi.md#createLoyaltyAirdropSubmit) | **POST** /v1/loyalty/airdrops/{id}/submit | Record the hash your wallet broadcast; Crossly reads the receipt (now, then on a schedule) and marks it sent or failed.
[**createLoyaltyProgramInvite**](CustomersApi.md#createLoyaltyProgramInvite) | **POST** /v1/loyalty/program/invite | Invite Crossly buyers to your loyalty program by user id (up to 500); returns how many were newly invited.
[**createLoyaltyProgramMemberOverride**](CustomersApi.md#createLoyaltyProgramMemberOverride) | **POST** /v1/loyalty/program/members/{id}/override | Pin a member to a tier (tierId null clears the pin), with a reason.
[**createLoyaltyProgramMemberPoint**](CustomersApi.md#createLoyaltyProgramMemberPoint) | **POST** /v1/loyalty/program/members/{id}/points | Give a member points by hand (Idempotency-Key required: the same key awards once). Fires loyalty.points_awarded.
[**createLoyaltyTier**](CustomersApi.md#createLoyaltyTier) | **POST** /v1/loyalty/tiers | Add a tier: name, look, threshold and typed perks (% off, free shipping, early access, members-only listings, wholesale access, token gates, airdrops, Bucks, World items, event tickets, …).
[**createStoreCredit**](CustomersApi.md#createStoreCredit) | **POST** /v1/store-credit | Issue store credit to a buyer who has bought from you: amountCents, reason (goodwill, return, loyalty_reward, gift_card), an optional note and expiry (else the store policy). Idempotency-Key makes a retry issue once.
[**createStoreCreditAccountAdjust**](CustomersApi.md#createStoreCreditAccountAdjust) | **POST** /v1/store-credit/accounts/{id}/adjust | Adjust a store credit balance up or down (deltaCents, never below 0) with a note. Idempotency-Key makes a retry apply once.
[**deleteLoyaltyReward**](CustomersApi.md#deleteLoyaltyReward) | **DELETE** /v1/loyalty/rewards/{rewardId} | Take a reward off the shelf. Perks already redeemed stay with their buyers.
[**deleteLoyaltyTier**](CustomersApi.md#deleteLoyaltyTier) | **DELETE** /v1/loyalty/tiers/{id} | Delete a tier; its members are re-evaluated.
[**getCustomer**](CustomersApi.md#getCustomer) | **GET** /v1/customers/{handle} | Get one customer: recent 50 orders, buyer profiles per platform, and stats over all of their orders.
[**getCustomerNote**](CustomersApi.md#getCustomerNote) | **GET** /v1/customers/{handle}/notes | Your private notes on a customer (empty when none). Works before their first order.
[**getCustomerResolve**](CustomersApi.md#getCustomerResolve) | **GET** /v1/customers/resolve | The buyer panel for one buyer handle: lifetime orders and spend across platforms, returns, disputes, last order, loyalty tier and points, open offers, notes and VIP / Problem flags.
[**getLoyaltyAirdrop**](CustomersApi.md#getLoyaltyAirdrop) | **GET** /v1/loyalty/airdrops/{id} | One loyalty NFT airdrop: member, collection, recipient wallet, transaction hash and status.
[**getLoyaltyClub**](CustomersApi.md#getLoyaltyClub) | **GET** /v1/loyalty/club | Your loyalty club: tiers and how many members are in each.
[**getLoyaltyProgram**](CustomersApi.md#getLoyaltyProgram) | **GET** /v1/loyalty/program | Your loyalty program: qualification (spend, orders, points), window, joining, downgrade and grace, and its tiers with typed perks.
[**getLoyaltyProgramMember**](CustomersApi.md#getLoyaltyProgramMember) | **GET** /v1/loyalty/program/members/{id} | One member: standing, tier, progress, perks held, history and any override.
[**getStoreCreditAccount**](CustomersApi.md#getStoreCreditAccount) | **GET** /v1/store-credit/accounts/{id} | One buyer’s store credit account with its entry history: issued, spent at checkout, returned on refunds, expired and adjusted.
[**getStoreCreditCustomer**](CustomersApi.md#getStoreCreditCustomer) | **GET** /v1/store-credit/customers/{buyerId} | A customer’s store credit account at your store, or null when they hold none.
[**getStoreCreditCustomerByHandle**](CustomersApi.md#getStoreCreditCustomerByHandle) | **GET** /v1/store-credit/customers/by-handle/{handle} | The Crossly buyer behind a customer handle (from your Crossly orders under it) and their store credit account; nulls when the handle has no single Crossly buyer.
[**getStoreCreditPolicy**](CustomersApi.md#getStoreCreditPolicy) | **GET** /v1/store-credit/policy | Your store credit policy: how many days newly issued credit lasts (null &#x3D; never expires) and the bonus on returns refunded as credit (basis points).
[**listCustomers**](CustomersApi.md#listCustomers) | **GET** /v1/customers | List aggregated customers (group-by lower(buyer_username)), each with its best avatar, display name and star rating.
[**listLoyaltyAirdrops**](CustomersApi.md#listLoyaltyAirdrops) | **GET** /v1/loyalty/airdrops | NFT airdrops your loyalty tiers earned members: queued to send, submitted (waiting on the receipt), sent, failed (with why) or cancelled.
[**listLoyaltyMembers**](CustomersApi.md#listLoyaltyMembers) | **GET** /v1/loyalty/members | Your loyalty club’s members, by spend with you.
[**listLoyaltyProgramInviteCandidates**](CustomersApi.md#listLoyaltyProgramInviteCandidates) | **GET** /v1/loyalty/program/invite-candidates | Crossly buyers who bought from you and are not loyalty members yet (q searches by name): who you can invite.
[**listLoyaltyProgramMemberPoints**](CustomersApi.md#listLoyaltyProgramMemberPoints) | **GET** /v1/loyalty/program/members/{id}/points | A member’s points history: purchases, hunts, event check-ins, photo reviews, group buys, manual grants and redeemed rewards.
[**listLoyaltyProgramMembers**](CustomersApi.md#listLoyaltyProgramMembers) | **GET** /v1/loyalty/program/members | Your loyalty members with tier, standing, grace and overrides; search, tier, status and sort filters.
[**listLoyaltyRewards**](CustomersApi.md#listLoyaltyRewards) | **GET** /v1/loyalty/rewards | Your loyalty rewards shelf: typed perks members buy with points, each with its cost, stock left, per-member limit and how many were redeemed.
[**listStoreCredit**](CustomersApi.md#listStoreCredit) | **GET** /v1/store-credit | Your store’s buyers with store credit: balance, the soonest expiry, newest movement; biggest balance first. &#x60;meta.totalCents&#x60; is the credit outstanding.
[**updateCustomerFlag**](CustomersApi.md#updateCustomerFlag) | **PUT** /v1/customers/{handle}/flags | Flag a customer VIP and/or Problem buyer (one flag covers them on every marketplace).
[**updateCustomerNote**](CustomersApi.md#updateCustomerNote) | **PUT** /v1/customers/{handle}/notes | Save your private notes on a customer (an empty string clears them).
[**updateLoyaltyClub**](CustomersApi.md#updateLoyaltyClub) | **PUT** /v1/loyalty/club | Create or update your loyalty club: name, on/off, and up to 6 spend tiers each with a discount (≤ 30%) and perks.
[**updateLoyaltyProgram**](CustomersApi.md#updateLoyaltyProgram) | **PUT** /v1/loyalty/program | Create or update your loyalty program settings.
[**updateLoyaltyReward**](CustomersApi.md#updateLoyaltyReward) | **PUT** /v1/loyalty/rewards | Replace the rewards shelf (up to 50 rewards). A price perk (% off, $ off, free shipping) is redeemed as a single-use code.
[**updateLoyaltyRewardByRewardId**](CustomersApi.md#updateLoyaltyRewardByRewardId) | **PUT** /v1/loyalty/rewards/{rewardId} | Add a reward to the shelf, or replace the one with this id.
[**updateLoyaltyTier**](CustomersApi.md#updateLoyaltyTier) | **PUT** /v1/loyalty/tiers/{id} | Replace a tier. Members holding it get the edited perks.
[**updateStoreCreditPolicy**](CustomersApi.md#updateStoreCreditPolicy) | **PUT** /v1/store-credit/policy | Replace the store credit policy: expiryDays (1-3650 or null) and returnBonusBps (0-5000). Applies to credit issued from now on.


<a name="createCustomerBulkDelete"></a>
# **createCustomerBulkDelete**
> CreateCustomerBulkDeleteResponse createCustomerBulkDelete(createCustomerBulkDeleteRequest)

Bulk blocklist customer handles.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val createCustomerBulkDeleteRequest : CreateCustomerBulkDeleteRequest =  // CreateCustomerBulkDeleteRequest | 
try {
    val result : CreateCustomerBulkDeleteResponse = apiInstance.createCustomerBulkDelete(createCustomerBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createCustomerBulkDelete")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createCustomerBulkDelete")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCustomerBulkDeleteRequest** | **CreateCustomerBulkDeleteRequest**|  |

### Return type

**CreateCustomerBulkDeleteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createCustomerBulkExport"></a>
# **createCustomerBulkExport**
> kotlin.String createCustomerBulkExport(createCustomerBulkDeleteRequest)

Bulk export aggregated customers as CSV.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val createCustomerBulkDeleteRequest : CreateCustomerBulkDeleteRequest =  // CreateCustomerBulkDeleteRequest | 
try {
    val result : kotlin.String = apiInstance.createCustomerBulkExport(createCustomerBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createCustomerBulkExport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createCustomerBulkExport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCustomerBulkDeleteRequest** | **CreateCustomerBulkDeleteRequest**|  |

### Return type

**kotlin.String**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createCustomerRefreshProfile"></a>
# **createCustomerRefreshProfile**
> CreateCustomerRefreshProfileResponse createCustomerRefreshProfile(handle)

Queue a fresh read of a customer&#39;s buyer profiles on every platform they ordered on.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val handle : kotlin.String = handle_example // kotlin.String | 
try {
    val result : CreateCustomerRefreshProfileResponse = apiInstance.createCustomerRefreshProfile(handle)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createCustomerRefreshProfile")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createCustomerRefreshProfile")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **kotlin.String**|  |

### Return type

**CreateCustomerRefreshProfileResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createCustomerSendCoupon"></a>
# **createCustomerSendCoupon**
> CreateCustomerSendCouponResponse createCustomerSendCoupon(handle, createCustomerSendCouponRequest)

Make a single-use coupon for a customer (a quick % off, or a copy of one of your codes) and send it in the buyer&#39;s thread.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val handle : kotlin.String = handle_example // kotlin.String | 
val createCustomerSendCouponRequest : CreateCustomerSendCouponRequest =  // CreateCustomerSendCouponRequest | 
try {
    val result : CreateCustomerSendCouponResponse = apiInstance.createCustomerSendCoupon(handle, createCustomerSendCouponRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createCustomerSendCoupon")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createCustomerSendCoupon")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **kotlin.String**|  |
 **createCustomerSendCouponRequest** | **CreateCustomerSendCouponRequest**|  |

### Return type

**CreateCustomerSendCouponResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLoyaltyAirdropCancel"></a>
# **createLoyaltyAirdropCancel**
> LoyaltyAirdropResponse createLoyaltyAirdropCancel(id)

Cancel a queued or failed airdrop (one already sent is the member’s).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : LoyaltyAirdropResponse = apiInstance.createLoyaltyAirdropCancel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createLoyaltyAirdropCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createLoyaltyAirdropCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**LoyaltyAirdropResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createLoyaltyAirdropCheck"></a>
# **createLoyaltyAirdropCheck**
> LoyaltyAirdropResponse createLoyaltyAirdropCheck(id)

Read a submitted airdrop’s receipt again now.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : LoyaltyAirdropResponse = apiInstance.createLoyaltyAirdropCheck(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createLoyaltyAirdropCheck")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createLoyaltyAirdropCheck")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**LoyaltyAirdropResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createLoyaltyAirdropPrepare"></a>
# **createLoyaltyAirdropPrepare**
> CreateLoyaltyAirdropPrepareResponse createLoyaltyAirdropPrepare(id)

The mint transaction for your launch owner wallet to send: chain, from, to (your launch contract) and calldata, to the member’s verified wallet. Refused airdrop_not_sendable with a reason when it cannot be built.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateLoyaltyAirdropPrepareResponse = apiInstance.createLoyaltyAirdropPrepare(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createLoyaltyAirdropPrepare")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createLoyaltyAirdropPrepare")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateLoyaltyAirdropPrepareResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createLoyaltyAirdropSubmit"></a>
# **createLoyaltyAirdropSubmit**
> LoyaltyAirdropResponse createLoyaltyAirdropSubmit(id, createLoyaltyAirdropSubmitRequest)

Record the hash your wallet broadcast; Crossly reads the receipt (now, then on a schedule) and marks it sent or failed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
val createLoyaltyAirdropSubmitRequest : CreateLoyaltyAirdropSubmitRequest =  // CreateLoyaltyAirdropSubmitRequest | 
try {
    val result : LoyaltyAirdropResponse = apiInstance.createLoyaltyAirdropSubmit(id, createLoyaltyAirdropSubmitRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createLoyaltyAirdropSubmit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createLoyaltyAirdropSubmit")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createLoyaltyAirdropSubmitRequest** | **CreateLoyaltyAirdropSubmitRequest**|  |

### Return type

**LoyaltyAirdropResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLoyaltyProgramInvite"></a>
# **createLoyaltyProgramInvite**
> CreateLoyaltyProgramInviteResponse createLoyaltyProgramInvite(createLoyaltyProgramInviteRequest)

Invite Crossly buyers to your loyalty program by user id (up to 500); returns how many were newly invited.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val createLoyaltyProgramInviteRequest : CreateLoyaltyProgramInviteRequest =  // CreateLoyaltyProgramInviteRequest | 
try {
    val result : CreateLoyaltyProgramInviteResponse = apiInstance.createLoyaltyProgramInvite(createLoyaltyProgramInviteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createLoyaltyProgramInvite")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createLoyaltyProgramInvite")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLoyaltyProgramInviteRequest** | **CreateLoyaltyProgramInviteRequest**|  |

### Return type

**CreateLoyaltyProgramInviteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLoyaltyProgramMemberOverride"></a>
# **createLoyaltyProgramMemberOverride**
> GetLoyaltyProgramMemberResponse createLoyaltyProgramMemberOverride(id, createLoyaltyProgramMemberOverrideRequest)

Pin a member to a tier (tierId null clears the pin), with a reason.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
val createLoyaltyProgramMemberOverrideRequest : CreateLoyaltyProgramMemberOverrideRequest =  // CreateLoyaltyProgramMemberOverrideRequest | 
try {
    val result : GetLoyaltyProgramMemberResponse = apiInstance.createLoyaltyProgramMemberOverride(id, createLoyaltyProgramMemberOverrideRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createLoyaltyProgramMemberOverride")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createLoyaltyProgramMemberOverride")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createLoyaltyProgramMemberOverrideRequest** | **CreateLoyaltyProgramMemberOverrideRequest**|  |

### Return type

**GetLoyaltyProgramMemberResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLoyaltyProgramMemberPoint"></a>
# **createLoyaltyProgramMemberPoint**
> CreateLoyaltyProgramMemberPointResponse createLoyaltyProgramMemberPoint(id, createLoyaltyProgramMemberPointRequest)

Give a member points by hand (Idempotency-Key required: the same key awards once). Fires loyalty.points_awarded.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
val createLoyaltyProgramMemberPointRequest : CreateLoyaltyProgramMemberPointRequest =  // CreateLoyaltyProgramMemberPointRequest | 
try {
    val result : CreateLoyaltyProgramMemberPointResponse = apiInstance.createLoyaltyProgramMemberPoint(id, createLoyaltyProgramMemberPointRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createLoyaltyProgramMemberPoint")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createLoyaltyProgramMemberPoint")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createLoyaltyProgramMemberPointRequest** | **CreateLoyaltyProgramMemberPointRequest**|  |

### Return type

**CreateLoyaltyProgramMemberPointResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLoyaltyTier"></a>
# **createLoyaltyTier**
> CreateLoyaltyTierResponse createLoyaltyTier()

Add a tier: name, look, threshold and typed perks (% off, free shipping, early access, members-only listings, wholesale access, token gates, airdrops, Bucks, World items, event tickets, …).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : CreateLoyaltyTierResponse = apiInstance.createLoyaltyTier()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createLoyaltyTier")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createLoyaltyTier")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateLoyaltyTierResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStoreCredit"></a>
# **createStoreCredit**
> CreateStoreCreditResponse createStoreCredit()

Issue store credit to a buyer who has bought from you: amountCents, reason (goodwill, return, loyalty_reward, gift_card), an optional note and expiry (else the store policy). Idempotency-Key makes a retry issue once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : CreateStoreCreditResponse = apiInstance.createStoreCredit()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createStoreCredit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createStoreCredit")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateStoreCreditResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStoreCreditAccountAdjust"></a>
# **createStoreCreditAccountAdjust**
> CreateStoreCreditResponse createStoreCreditAccountAdjust(id)

Adjust a store credit balance up or down (deltaCents, never below 0) with a note. Idempotency-Key makes a retry apply once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateStoreCreditResponse = apiInstance.createStoreCreditAccountAdjust(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#createStoreCreditAccountAdjust")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#createStoreCreditAccountAdjust")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateStoreCreditResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteLoyaltyReward"></a>
# **deleteLoyaltyReward**
> DeleteLiveClipResponse deleteLoyaltyReward(rewardId)

Take a reward off the shelf. Perks already redeemed stay with their buyers.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val rewardId : kotlin.String = rewardId_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteLoyaltyReward(rewardId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#deleteLoyaltyReward")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#deleteLoyaltyReward")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rewardId** | **kotlin.String**|  |

### Return type

**DeleteLiveClipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteLoyaltyTier"></a>
# **deleteLoyaltyTier**
> DeleteLiveClipResponse deleteLoyaltyTier(id)

Delete a tier; its members are re-evaluated.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteLoyaltyTier(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#deleteLoyaltyTier")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#deleteLoyaltyTier")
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

<a name="getCustomer"></a>
# **getCustomer**
> GetCustomerResponse getCustomer(handle)

Get one customer: recent 50 orders, buyer profiles per platform, and stats over all of their orders.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val handle : kotlin.String = handle_example // kotlin.String | 
try {
    val result : GetCustomerResponse = apiInstance.getCustomer(handle)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getCustomer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getCustomer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **kotlin.String**|  |

### Return type

**GetCustomerResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getCustomerNote"></a>
# **getCustomerNote**
> GetCustomerNoteResponse getCustomerNote(handle)

Your private notes on a customer (empty when none). Works before their first order.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val handle : kotlin.String = handle_example // kotlin.String | 
try {
    val result : GetCustomerNoteResponse = apiInstance.getCustomerNote(handle)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getCustomerNote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getCustomerNote")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **kotlin.String**|  |

### Return type

**GetCustomerNoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getCustomerResolve"></a>
# **getCustomerResolve**
> GetCustomerResolveResponse getCustomerResolve(handle, platform)

The buyer panel for one buyer handle: lifetime orders and spend across platforms, returns, disputes, last order, loyalty tier and points, open offers, notes and VIP / Problem flags.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val handle : kotlin.String = handle_example // kotlin.String | 
val platform : kotlin.String = platform_example // kotlin.String | The platform the buyer is on in this thread / order.
try {
    val result : GetCustomerResolveResponse = apiInstance.getCustomerResolve(handle, platform)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getCustomerResolve")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getCustomerResolve")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **kotlin.String**|  |
 **platform** | **kotlin.String**| The platform the buyer is on in this thread / order. | [optional]

### Return type

**GetCustomerResolveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLoyaltyAirdrop"></a>
# **getLoyaltyAirdrop**
> LoyaltyAirdropResponse getLoyaltyAirdrop(id)

One loyalty NFT airdrop: member, collection, recipient wallet, transaction hash and status.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : LoyaltyAirdropResponse = apiInstance.getLoyaltyAirdrop(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getLoyaltyAirdrop")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getLoyaltyAirdrop")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**LoyaltyAirdropResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLoyaltyClub"></a>
# **getLoyaltyClub**
> GetLoyaltyClubResponse getLoyaltyClub()

Your loyalty club: tiers and how many members are in each.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : GetLoyaltyClubResponse = apiInstance.getLoyaltyClub()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getLoyaltyClub")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getLoyaltyClub")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetLoyaltyClubResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLoyaltyProgram"></a>
# **getLoyaltyProgram**
> GetLoyaltyProgramResponse getLoyaltyProgram()

Your loyalty program: qualification (spend, orders, points), window, joining, downgrade and grace, and its tiers with typed perks.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : GetLoyaltyProgramResponse = apiInstance.getLoyaltyProgram()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getLoyaltyProgram")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getLoyaltyProgram")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetLoyaltyProgramResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLoyaltyProgramMember"></a>
# **getLoyaltyProgramMember**
> GetLoyaltyProgramMemberResponse getLoyaltyProgramMember(id)

One member: standing, tier, progress, perks held, history and any override.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetLoyaltyProgramMemberResponse = apiInstance.getLoyaltyProgramMember(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getLoyaltyProgramMember")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getLoyaltyProgramMember")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetLoyaltyProgramMemberResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStoreCreditAccount"></a>
# **getStoreCreditAccount**
> GetStoreCreditAccountResponse getStoreCreditAccount(id)

One buyer’s store credit account with its entry history: issued, spent at checkout, returned on refunds, expired and adjusted.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetStoreCreditAccountResponse = apiInstance.getStoreCreditAccount(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getStoreCreditAccount")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getStoreCreditAccount")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetStoreCreditAccountResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStoreCreditCustomer"></a>
# **getStoreCreditCustomer**
> GetStoreCreditCustomerResponse getStoreCreditCustomer(buyerId)

A customer’s store credit account at your store, or null when they hold none.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val buyerId : kotlin.String = buyerId_example // kotlin.String | 
try {
    val result : GetStoreCreditCustomerResponse = apiInstance.getStoreCreditCustomer(buyerId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getStoreCreditCustomer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getStoreCreditCustomer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **buyerId** | **kotlin.String**|  |

### Return type

**GetStoreCreditCustomerResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStoreCreditCustomerByHandle"></a>
# **getStoreCreditCustomerByHandle**
> GetStoreCreditCustomerByHandleResponse getStoreCreditCustomerByHandle(handle)

The Crossly buyer behind a customer handle (from your Crossly orders under it) and their store credit account; nulls when the handle has no single Crossly buyer.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val handle : kotlin.String = handle_example // kotlin.String | 
try {
    val result : GetStoreCreditCustomerByHandleResponse = apiInstance.getStoreCreditCustomerByHandle(handle)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getStoreCreditCustomerByHandle")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getStoreCreditCustomerByHandle")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **kotlin.String**|  |

### Return type

**GetStoreCreditCustomerByHandleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStoreCreditPolicy"></a>
# **getStoreCreditPolicy**
> GetStoreCreditPolicyResponse getStoreCreditPolicy()

Your store credit policy: how many days newly issued credit lasts (null &#x3D; never expires) and the bonus on returns refunded as credit (basis points).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : GetStoreCreditPolicyResponse = apiInstance.getStoreCreditPolicy()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#getStoreCreditPolicy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#getStoreCreditPolicy")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetStoreCreditPolicyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listCustomers"></a>
# **listCustomers**
> ListCustomersResponse listCustomers(search, page, limit)

List aggregated customers (group-by lower(buyer_username)), each with its best avatar, display name and star rating.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val search : kotlin.String = search_example // kotlin.String | Match on the buyer handle.
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | Page size; values above 100 are clamped to 100.
try {
    val result : ListCustomersResponse = apiInstance.listCustomers(search, page, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#listCustomers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#listCustomers")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search** | **kotlin.String**| Match on the buyer handle. | [optional]
 **page** | **kotlin.Int**|  | [optional] [default to 1]
 **limit** | **kotlin.Int**| Page size; values above 100 are clamped to 100. | [optional] [default to 25]

### Return type

**ListCustomersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLoyaltyAirdrops"></a>
# **listLoyaltyAirdrops**
> ListLoyaltyAirdropsResponse listLoyaltyAirdrops(status, limit, q, page, pageSize)

NFT airdrops your loyalty tiers earned members: queued to send, submitted (waiting on the receipt), sent, failed (with why) or cancelled.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val status : kotlin.String = status_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val q : kotlin.String = q_example // kotlin.String | 
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListLoyaltyAirdropsResponse = apiInstance.listLoyaltyAirdrops(status, limit, q, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#listLoyaltyAirdrops")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#listLoyaltyAirdrops")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**|  | [optional] [enum: cancelled, sent, failed, queued, submitted]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **q** | **kotlin.String**|  | [optional]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListLoyaltyAirdropsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLoyaltyMembers"></a>
# **listLoyaltyMembers**
> ListLoyaltyMembersResponse listLoyaltyMembers()

Your loyalty club’s members, by spend with you.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : ListLoyaltyMembersResponse = apiInstance.listLoyaltyMembers()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#listLoyaltyMembers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#listLoyaltyMembers")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListLoyaltyMembersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLoyaltyProgramInviteCandidates"></a>
# **listLoyaltyProgramInviteCandidates**
> ListLoyaltyProgramInviteCandidatesResponse listLoyaltyProgramInviteCandidates()

Crossly buyers who bought from you and are not loyalty members yet (q searches by name): who you can invite.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : ListLoyaltyProgramInviteCandidatesResponse = apiInstance.listLoyaltyProgramInviteCandidates()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#listLoyaltyProgramInviteCandidates")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#listLoyaltyProgramInviteCandidates")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListLoyaltyProgramInviteCandidatesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLoyaltyProgramMemberPoints"></a>
# **listLoyaltyProgramMemberPoints**
> ListLoyaltyProgramMemberPointsResponse listLoyaltyProgramMemberPoints(id)

A member’s points history: purchases, hunts, event check-ins, photo reviews, group buys, manual grants and redeemed rewards.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListLoyaltyProgramMemberPointsResponse = apiInstance.listLoyaltyProgramMemberPoints(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#listLoyaltyProgramMemberPoints")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#listLoyaltyProgramMemberPoints")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListLoyaltyProgramMemberPointsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLoyaltyProgramMembers"></a>
# **listLoyaltyProgramMembers**
> ListLoyaltyProgramMembersResponse listLoyaltyProgramMembers()

Your loyalty members with tier, standing, grace and overrides; search, tier, status and sort filters.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : ListLoyaltyProgramMembersResponse = apiInstance.listLoyaltyProgramMembers()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#listLoyaltyProgramMembers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#listLoyaltyProgramMembers")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListLoyaltyProgramMembersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLoyaltyRewards"></a>
# **listLoyaltyRewards**
> ListLoyaltyRewardsResponse listLoyaltyRewards()

Your loyalty rewards shelf: typed perks members buy with points, each with its cost, stock left, per-member limit and how many were redeemed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : ListLoyaltyRewardsResponse = apiInstance.listLoyaltyRewards()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#listLoyaltyRewards")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#listLoyaltyRewards")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListLoyaltyRewardsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStoreCredit"></a>
# **listStoreCredit**
> ListStoreCreditResponse listStoreCredit(q, limit, offset)

Your store’s buyers with store credit: balance, the soonest expiry, newest movement; biggest balance first. &#x60;meta.totalCents&#x60; is the credit outstanding.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val q : kotlin.String = q_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val offset : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListStoreCreditResponse = apiInstance.listStoreCredit(q, limit, offset)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#listStoreCredit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#listStoreCredit")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **offset** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListStoreCreditResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateCustomerFlag"></a>
# **updateCustomerFlag**
> UpdateCustomerFlagRequest updateCustomerFlag(handle, updateCustomerFlagRequest)

Flag a customer VIP and/or Problem buyer (one flag covers them on every marketplace).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val handle : kotlin.String = handle_example // kotlin.String | 
val updateCustomerFlagRequest : UpdateCustomerFlagRequest =  // UpdateCustomerFlagRequest | 
try {
    val result : UpdateCustomerFlagRequest = apiInstance.updateCustomerFlag(handle, updateCustomerFlagRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#updateCustomerFlag")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#updateCustomerFlag")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **kotlin.String**|  |
 **updateCustomerFlagRequest** | **UpdateCustomerFlagRequest**|  |

### Return type

**UpdateCustomerFlagRequest**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateCustomerNote"></a>
# **updateCustomerNote**
> GetCustomerNoteResponse updateCustomerNote(handle, updateCustomerNoteRequest)

Save your private notes on a customer (an empty string clears them).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val handle : kotlin.String = handle_example // kotlin.String | 
val updateCustomerNoteRequest : UpdateCustomerNoteRequest =  // UpdateCustomerNoteRequest | 
try {
    val result : GetCustomerNoteResponse = apiInstance.updateCustomerNote(handle, updateCustomerNoteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#updateCustomerNote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#updateCustomerNote")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **kotlin.String**|  |
 **updateCustomerNoteRequest** | **UpdateCustomerNoteRequest**|  |

### Return type

**GetCustomerNoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateLoyaltyClub"></a>
# **updateLoyaltyClub**
> GetLoyaltyClubResponse updateLoyaltyClub(updateLoyaltyClubRequest)

Create or update your loyalty club: name, on/off, and up to 6 spend tiers each with a discount (≤ 30%) and perks.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val updateLoyaltyClubRequest : UpdateLoyaltyClubRequest =  // UpdateLoyaltyClubRequest | 
try {
    val result : GetLoyaltyClubResponse = apiInstance.updateLoyaltyClub(updateLoyaltyClubRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#updateLoyaltyClub")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#updateLoyaltyClub")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLoyaltyClubRequest** | **UpdateLoyaltyClubRequest**|  |

### Return type

**GetLoyaltyClubResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateLoyaltyProgram"></a>
# **updateLoyaltyProgram**
> UpdateLoyaltyProgramResponse updateLoyaltyProgram()

Create or update your loyalty program settings.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : UpdateLoyaltyProgramResponse = apiInstance.updateLoyaltyProgram()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#updateLoyaltyProgram")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#updateLoyaltyProgram")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**UpdateLoyaltyProgramResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateLoyaltyReward"></a>
# **updateLoyaltyReward**
> ListLoyaltyRewardsResponse updateLoyaltyReward(updateLoyaltyRewardRequest)

Replace the rewards shelf (up to 50 rewards). A price perk (% off, $ off, free shipping) is redeemed as a single-use code.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val updateLoyaltyRewardRequest : UpdateLoyaltyRewardRequest =  // UpdateLoyaltyRewardRequest | 
try {
    val result : ListLoyaltyRewardsResponse = apiInstance.updateLoyaltyReward(updateLoyaltyRewardRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#updateLoyaltyReward")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#updateLoyaltyReward")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLoyaltyRewardRequest** | **UpdateLoyaltyRewardRequest**|  |

### Return type

**ListLoyaltyRewardsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateLoyaltyRewardByRewardId"></a>
# **updateLoyaltyRewardByRewardId**
> UpdateLoyaltyRewardByRewardIdResponse updateLoyaltyRewardByRewardId(rewardId)

Add a reward to the shelf, or replace the one with this id.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val rewardId : kotlin.String = rewardId_example // kotlin.String | 
try {
    val result : UpdateLoyaltyRewardByRewardIdResponse = apiInstance.updateLoyaltyRewardByRewardId(rewardId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#updateLoyaltyRewardByRewardId")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#updateLoyaltyRewardByRewardId")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rewardId** | **kotlin.String**|  |

### Return type

**UpdateLoyaltyRewardByRewardIdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateLoyaltyTier"></a>
# **updateLoyaltyTier**
> CreateLoyaltyTierResponse updateLoyaltyTier(id)

Replace a tier. Members holding it get the edited perks.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateLoyaltyTierResponse = apiInstance.updateLoyaltyTier(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#updateLoyaltyTier")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#updateLoyaltyTier")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateLoyaltyTierResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateStoreCreditPolicy"></a>
# **updateStoreCreditPolicy**
> GetStoreCreditPolicyResponse updateStoreCreditPolicy()

Replace the store credit policy: expiryDays (1-3650 or null) and returnBonusBps (0-5000). Applies to credit issued from now on.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = CustomersApi()
try {
    val result : GetStoreCreditPolicyResponse = apiInstance.updateStoreCreditPolicy()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling CustomersApi#updateStoreCreditPolicy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling CustomersApi#updateStoreCreditPolicy")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetStoreCreditPolicyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


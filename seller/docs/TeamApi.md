# TeamApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createTeamAccept**](TeamApi.md#createTeamAccept) | **POST** /v1/team/accept | Accept a team invitation by the raw token from its link.
[**createTeamInvite**](TeamApi.md#createTeamInvite) | **POST** /v1/team/invites | Invite someone to one or more stores, each with its permissions; returns the one-time accept URL.
[**createTeamInvite2**](TeamApi.md#createTeamInvite2) | **POST** /v1/team/invite | Issue a team invitation; returns the one-time accept URL (nothing is emailed).
[**createTeamLeave**](TeamApi.md#createTeamLeave) | **POST** /v1/team/leave | Leave every team this user is currently a member of.
[**createTeamMemberStore**](TeamApi.md#createTeamMemberStore) | **POST** /v1/team/members/{id}/stores | Add a team member to a store with its permissions.
[**createTeamRevoke**](TeamApi.md#createTeamRevoke) | **POST** /v1/team/revoke | Revoke a pending invite OR an active team member.
[**createTeamRole**](TeamApi.md#createTeamRole) | **POST** /v1/team/roles | Save a custom team role: a name and the store permissions it holds.
[**deleteTeamMemberStore**](TeamApi.md#deleteTeamMemberStore) | **DELETE** /v1/team/members/{id}/stores/{store} | Remove a team member from one store (their other stores stay).
[**deleteTeamRole**](TeamApi.md#deleteTeamRole) | **DELETE** /v1/team/roles/{id} | Delete a saved team role; grants following it keep what they hold, as custom grants.
[**getAssignee**](TeamApi.md#getAssignee) | **GET** /v1/assignees | The teammates work can be assigned to (active seats; isMe marks yours).
[**getTeam**](TeamApi.md#getTeam) | **GET** /v1/team | List pending team invitations + active members.
[**getTeamAlertRouting**](TeamApi.md#getTeamAlertRouting) | **GET** /v1/team/alert-routing | Who gets each alert group of a store: the owner, routed teammates, and the teammates&#39; channels.
[**getTeamMember**](TeamApi.md#getTeamMember) | **GET** /v1/team/members/{id} | One team member: added, last active and the stores they staff.
[**getTeamMemberGovernance**](TeamApi.md#getTeamMemberGovernance) | **GET** /v1/team/members/{id}/governance | A teammate&#39;s access window (end date) and working hours.
[**getTeamMemberStore**](TeamApi.md#getTeamMemberStore) | **GET** /v1/team/members/{id}/stores/{store} | A member&#39;s permissions and limits in one store (&#x60;all&#x60; &#x3D; all current and future stores).
[**getTeamRole**](TeamApi.md#getTeamRole) | **GET** /v1/team/roles/{id} | One saved team role with the store grants following it.
[**getTeamSecurity**](TeamApi.md#getTeamSecurity) | **GET** /v1/team/security | The team&#39;s two-step sign-in rule, with which teammates have a second factor.
[**listTeamInvites**](TeamApi.md#listTeamInvites) | **GET** /v1/team/invites | List team invitations with the stores each adds the person to.
[**listTeamMembers**](TeamApi.md#listTeamMembers) | **GET** /v1/team/members | List team members with the stores each staffs (search, store, preset, permission, status, last active).
[**listTeamRoles**](TeamApi.md#listTeamRoles) | **GET** /v1/team/roles | List the saved custom team roles, each with how many store grants follow it.
[**listTeamStores**](TeamApi.md#listTeamStores) | **GET** /v1/team/stores | The stores whose team you may see, invite to and manage.
[**updateTeam**](TeamApi.md#updateTeam) | **PATCH** /v1/team/{memberId} | Update a team member&#39;s scopes (owner only).
[**updateTeamAlertRouting**](TeamApi.md#updateTeamAlertRouting) | **PATCH** /v1/team/alert-routing | Set who gets one alert group&#39;s alerts in a store (teammates, the owner, channels).
[**updateTeamMemberGovernance**](TeamApi.md#updateTeamMemberGovernance) | **PATCH** /v1/team/members/{id}/governance | Set or clear a teammate&#39;s access window (end date) and working hours.
[**updateTeamMemberStore**](TeamApi.md#updateTeamMemberStore) | **PUT** /v1/team/members/{id}/stores/{store} | Set a member&#39;s permissions and limits in one store.
[**updateTeamRole**](TeamApi.md#updateTeamRole) | **PATCH** /v1/team/roles/{id} | Change a saved team role; a permission change reaches every store grant following it.
[**updateTeamSecurity**](TeamApi.md#updateTeamSecurity) | **PATCH** /v1/team/security | Require (or stop requiring) two-step sign-in of every teammate.


<a name="createTeamAccept"></a>
# **createTeamAccept**
> CreateTeamAcceptResponse createTeamAccept(tokenObject)

Accept a team invitation by the raw token from its link.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val tokenObject : TokenObject =  // TokenObject | 
try {
    val result : CreateTeamAcceptResponse = apiInstance.createTeamAccept(tokenObject)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#createTeamAccept")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#createTeamAccept")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tokenObject** | **TokenObject**|  |

### Return type

**CreateTeamAcceptResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createTeamInvite"></a>
# **createTeamInvite**
> CreateTeamInviteResponse createTeamInvite(createTeamInviteRequest)

Invite someone to one or more stores, each with its permissions; returns the one-time accept URL.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val createTeamInviteRequest : CreateTeamInviteRequest =  // CreateTeamInviteRequest | 
try {
    val result : CreateTeamInviteResponse = apiInstance.createTeamInvite(createTeamInviteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#createTeamInvite")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#createTeamInvite")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTeamInviteRequest** | **CreateTeamInviteRequest**|  |

### Return type

**CreateTeamInviteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createTeamInvite2"></a>
# **createTeamInvite2**
> CreateTeamInvite2Response createTeamInvite2(createTeamInvite2Request)

Issue a team invitation; returns the one-time accept URL (nothing is emailed).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val createTeamInvite2Request : CreateTeamInvite2Request =  // CreateTeamInvite2Request | 
try {
    val result : CreateTeamInvite2Response = apiInstance.createTeamInvite2(createTeamInvite2Request)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#createTeamInvite2")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#createTeamInvite2")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTeamInvite2Request** | **CreateTeamInvite2Request**|  |

### Return type

**CreateTeamInvite2Response**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createTeamLeave"></a>
# **createTeamLeave**
> CreateTeamLeaveResponse createTeamLeave()

Leave every team this user is currently a member of.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
try {
    val result : CreateTeamLeaveResponse = apiInstance.createTeamLeave()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#createTeamLeave")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#createTeamLeave")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateTeamLeaveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createTeamMemberStore"></a>
# **createTeamMemberStore**
> TeamMemberStoreResponse createTeamMemberStore(id, createTeamMemberStoreRequest)

Add a team member to a store with its permissions.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val id : kotlin.String = id_example // kotlin.String | 
val createTeamMemberStoreRequest : CreateTeamMemberStoreRequest =  // CreateTeamMemberStoreRequest | 
try {
    val result : TeamMemberStoreResponse = apiInstance.createTeamMemberStore(id, createTeamMemberStoreRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#createTeamMemberStore")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#createTeamMemberStore")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createTeamMemberStoreRequest** | **CreateTeamMemberStoreRequest**|  |

### Return type

**TeamMemberStoreResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createTeamRevoke"></a>
# **createTeamRevoke**
> CreateTeamRevokeResponse createTeamRevoke(createTeamRevokeRequest)

Revoke a pending invite OR an active team member.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val createTeamRevokeRequest : CreateTeamRevokeRequest =  // CreateTeamRevokeRequest | 
try {
    val result : CreateTeamRevokeResponse = apiInstance.createTeamRevoke(createTeamRevokeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#createTeamRevoke")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#createTeamRevoke")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTeamRevokeRequest** | **CreateTeamRevokeRequest**|  |

### Return type

**CreateTeamRevokeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createTeamRole"></a>
# **createTeamRole**
> CreateTeamRoleResponse createTeamRole(createTeamRoleRequest)

Save a custom team role: a name and the store permissions it holds.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val createTeamRoleRequest : CreateTeamRoleRequest =  // CreateTeamRoleRequest | 
try {
    val result : CreateTeamRoleResponse = apiInstance.createTeamRole(createTeamRoleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#createTeamRole")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#createTeamRole")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTeamRoleRequest** | **CreateTeamRoleRequest**|  |

### Return type

**CreateTeamRoleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteTeamMemberStore"></a>
# **deleteTeamMemberStore**
> DeleteLiveClipResponse deleteTeamMemberStore(id, store)

Remove a team member from one store (their other stores stay).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val id : kotlin.String = id_example // kotlin.String | 
val store : kotlin.String = store_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteTeamMemberStore(id, store)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#deleteTeamMemberStore")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#deleteTeamMemberStore")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **store** | **kotlin.String**|  |

### Return type

**DeleteLiveClipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteTeamRole"></a>
# **deleteTeamRole**
> DeleteTeamRoleResponse deleteTeamRole(id)

Delete a saved team role; grants following it keep what they hold, as custom grants.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteTeamRoleResponse = apiInstance.deleteTeamRole(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#deleteTeamRole")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#deleteTeamRole")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteTeamRoleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAssignee"></a>
# **getAssignee**
> GetAssigneeResponse getAssignee()

The teammates work can be assigned to (active seats; isMe marks yours).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
try {
    val result : GetAssigneeResponse = apiInstance.getAssignee()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#getAssignee")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#getAssignee")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAssigneeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getTeam"></a>
# **getTeam**
> GetTeamResponse getTeam()

List pending team invitations + active members.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
try {
    val result : GetTeamResponse = apiInstance.getTeam()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#getTeam")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#getTeam")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetTeamResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getTeamAlertRouting"></a>
# **getTeamAlertRouting**
> GetTeamAlertRoutingResponse getTeamAlertRouting(storefrontId)

Who gets each alert group of a store: the owner, routed teammates, and the teammates&#39; channels.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val storefrontId : kotlin.String = storefrontId_example // kotlin.String | 
try {
    val result : GetTeamAlertRoutingResponse = apiInstance.getTeamAlertRouting(storefrontId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#getTeamAlertRouting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#getTeamAlertRouting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefrontId** | **kotlin.String**|  | [optional]

### Return type

**GetTeamAlertRoutingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getTeamMember"></a>
# **getTeamMember**
> GetTeamMemberResponse getTeamMember(id)

One team member: added, last active and the stores they staff.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetTeamMemberResponse = apiInstance.getTeamMember(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#getTeamMember")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#getTeamMember")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetTeamMemberResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getTeamMemberGovernance"></a>
# **getTeamMemberGovernance**
> GetTeamMemberGovernanceResponse getTeamMemberGovernance(id)

A teammate&#39;s access window (end date) and working hours.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetTeamMemberGovernanceResponse = apiInstance.getTeamMemberGovernance(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#getTeamMemberGovernance")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#getTeamMemberGovernance")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetTeamMemberGovernanceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getTeamMemberStore"></a>
# **getTeamMemberStore**
> TeamMemberStoreResponse getTeamMemberStore(id, store)

A member&#39;s permissions and limits in one store (&#x60;all&#x60; &#x3D; all current and future stores).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val id : kotlin.String = id_example // kotlin.String | 
val store : kotlin.String = store_example // kotlin.String | 
try {
    val result : TeamMemberStoreResponse = apiInstance.getTeamMemberStore(id, store)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#getTeamMemberStore")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#getTeamMemberStore")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **store** | **kotlin.String**|  |

### Return type

**TeamMemberStoreResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getTeamRole"></a>
# **getTeamRole**
> GetTeamRoleResponse getTeamRole(id)

One saved team role with the store grants following it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetTeamRoleResponse = apiInstance.getTeamRole(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#getTeamRole")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#getTeamRole")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetTeamRoleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getTeamSecurity"></a>
# **getTeamSecurity**
> GetTeamSecurityResponse getTeamSecurity()

The team&#39;s two-step sign-in rule, with which teammates have a second factor.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
try {
    val result : GetTeamSecurityResponse = apiInstance.getTeamSecurity()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#getTeamSecurity")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#getTeamSecurity")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetTeamSecurityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listTeamInvites"></a>
# **listTeamInvites**
> ListTeamInvitesResponse listTeamInvites(store, status, sort, q, page, pageSize)

List team invitations with the stores each adds the person to.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val store : kotlin.String = store_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
val sort : kotlin.String = sort_example // kotlin.String | 
val q : kotlin.String = q_example // kotlin.String | 
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListTeamInvitesResponse = apiInstance.listTeamInvites(store, status, sort, q, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#listTeamInvites")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#listTeamInvites")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional] [enum: all, expired, pending, accepted, revoked]
 **sort** | **kotlin.String**|  | [optional] [enum: email, expires, newest, oldest]
 **q** | **kotlin.String**|  | [optional]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListTeamInvitesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listTeamMembers"></a>
# **listTeamMembers**
> ListTeamMembersResponse listTeamMembers(store, role, permission, status, lastActive, sort, q, page, pageSize)

List team members with the stores each staffs (search, store, preset, permission, status, last active).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val store : kotlin.String = store_example // kotlin.String | A store id, or 'all' (members holding the all-stores entry).
val role : kotlin.String = role_example // kotlin.String | A preset id (viewer…admin), 'custom', the account role 'account_admin', or `role:<id>` (a saved team role's followers).
val permission : kotlin.String = permission_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | active = reaches at least one store; no_stores = a seat with no store yet.
val lastActive : kotlin.String = lastActive_example // kotlin.String | 
val sort : kotlin.String = sort_example // kotlin.String | 
val q : kotlin.String = q_example // kotlin.String | 
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListTeamMembersResponse = apiInstance.listTeamMembers(store, role, permission, status, lastActive, sort, q, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#listTeamMembers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#listTeamMembers")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store** | **kotlin.String**| A store id, or &#39;all&#39; (members holding the all-stores entry). | [optional]
 **role** | **kotlin.String**| A preset id (viewer…admin), &#39;custom&#39;, the account role &#39;account_admin&#39;, or &#x60;role:&lt;id&gt;&#x60; (a saved team role&#39;s followers). | [optional]
 **permission** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**| active &#x3D; reaches at least one store; no_stores &#x3D; a seat with no store yet. | [optional] [enum: active, no_stores]
 **lastActive** | **kotlin.String**|  | [optional] [enum: never, 7d, 30d, 90d, over_90d]
 **sort** | **kotlin.String**|  | [optional] [enum: name, added, last_active]
 **q** | **kotlin.String**|  | [optional]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListTeamMembersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listTeamRoles"></a>
# **listTeamRoles**
> ListTeamRolesResponse listTeamRoles(page, pageSize)

List the saved custom team roles, each with how many store grants follow it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListTeamRolesResponse = apiInstance.listTeamRoles(page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#listTeamRoles")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#listTeamRoles")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListTeamRolesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listTeamStores"></a>
# **listTeamStores**
> ListTeamStoresResponse listTeamStores()

The stores whose team you may see, invite to and manage.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
try {
    val result : ListTeamStoresResponse = apiInstance.listTeamStores()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#listTeamStores")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#listTeamStores")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListTeamStoresResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateTeam"></a>
# **updateTeam**
> OkResponse updateTeam(memberId, updateTeamRequest)

Update a team member&#39;s scopes (owner only).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val memberId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateTeamRequest : UpdateTeamRequest =  // UpdateTeamRequest | 
try {
    val result : OkResponse = apiInstance.updateTeam(memberId, updateTeamRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#updateTeam")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#updateTeam")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **memberId** | **java.util.UUID**|  |
 **updateTeamRequest** | **UpdateTeamRequest**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateTeamAlertRouting"></a>
# **updateTeamAlertRouting**
> UpdateTeamAlertRoutingResponse updateTeamAlertRouting(updateTeamAlertRoutingRequest)

Set who gets one alert group&#39;s alerts in a store (teammates, the owner, channels).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val updateTeamAlertRoutingRequest : UpdateTeamAlertRoutingRequest =  // UpdateTeamAlertRoutingRequest | 
try {
    val result : UpdateTeamAlertRoutingResponse = apiInstance.updateTeamAlertRouting(updateTeamAlertRoutingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#updateTeamAlertRouting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#updateTeamAlertRouting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateTeamAlertRoutingRequest** | **UpdateTeamAlertRoutingRequest**|  |

### Return type

**UpdateTeamAlertRoutingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateTeamMemberGovernance"></a>
# **updateTeamMemberGovernance**
> GetTeamMemberGovernanceResponse updateTeamMemberGovernance(id, updateTeamMemberGovernanceRequest)

Set or clear a teammate&#39;s access window (end date) and working hours.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateTeamMemberGovernanceRequest : UpdateTeamMemberGovernanceRequest =  // UpdateTeamMemberGovernanceRequest | 
try {
    val result : GetTeamMemberGovernanceResponse = apiInstance.updateTeamMemberGovernance(id, updateTeamMemberGovernanceRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#updateTeamMemberGovernance")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#updateTeamMemberGovernance")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateTeamMemberGovernanceRequest** | **UpdateTeamMemberGovernanceRequest**|  |

### Return type

**GetTeamMemberGovernanceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateTeamMemberStore"></a>
# **updateTeamMemberStore**
> TeamMemberStoreResponse updateTeamMemberStore(id, store, updateTeamMemberStoreRequest)

Set a member&#39;s permissions and limits in one store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val id : kotlin.String = id_example // kotlin.String | 
val store : kotlin.String = store_example // kotlin.String | 
val updateTeamMemberStoreRequest : UpdateTeamMemberStoreRequest =  // UpdateTeamMemberStoreRequest | 
try {
    val result : TeamMemberStoreResponse = apiInstance.updateTeamMemberStore(id, store, updateTeamMemberStoreRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#updateTeamMemberStore")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#updateTeamMemberStore")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **store** | **kotlin.String**|  |
 **updateTeamMemberStoreRequest** | **UpdateTeamMemberStoreRequest**|  |

### Return type

**TeamMemberStoreResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateTeamRole"></a>
# **updateTeamRole**
> CreateTeamRoleResponse updateTeamRole(id, updateTeamRoleRequest)

Change a saved team role; a permission change reaches every store grant following it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateTeamRoleRequest : UpdateTeamRoleRequest =  // UpdateTeamRoleRequest | 
try {
    val result : CreateTeamRoleResponse = apiInstance.updateTeamRole(id, updateTeamRoleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#updateTeamRole")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#updateTeamRole")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateTeamRoleRequest** | **UpdateTeamRoleRequest**|  |

### Return type

**CreateTeamRoleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateTeamSecurity"></a>
# **updateTeamSecurity**
> GetTeamSecurityResponse updateTeamSecurity(updateTeamSecurityRequest)

Require (or stop requiring) two-step sign-in of every teammate.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TeamApi()
val updateTeamSecurityRequest : UpdateTeamSecurityRequest =  // UpdateTeamSecurityRequest | 
try {
    val result : GetTeamSecurityResponse = apiInstance.updateTeamSecurity(updateTeamSecurityRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TeamApi#updateTeamSecurity")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TeamApi#updateTeamSecurity")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateTeamSecurityRequest** | **UpdateTeamSecurityRequest**|  |

### Return type

**GetTeamSecurityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


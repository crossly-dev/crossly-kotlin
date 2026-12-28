# AutomationApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAutomationPause**](AutomationApi.md#createAutomationPause) | **POST** /v1/automation/pause | Pause every automation of the store.
[**createAutomationResume**](AutomationApi.md#createAutomationResume) | **POST** /v1/automation/resume | Resume the store&#39;s automations.
[**createAutomationRule**](AutomationApi.md#createAutomationRule) | **POST** /v1/automation/rules | Create an automation rule.
[**createAutomationRuleImport**](AutomationApi.md#createAutomationRuleImport) | **POST** /v1/automation/rules/import | Import one or more rules from recipe JSON (single or bundle).
[**createAutomationRuleRunNow**](AutomationApi.md#createAutomationRuleRunNow) | **POST** /v1/automation/rules/{id}/run-now | Fire an automation rule immediately.
[**createAutomationRuleToggle**](AutomationApi.md#createAutomationRuleToggle) | **POST** /v1/automation/rules/{id}/toggle | Flip an automation rule between active and inactive.
[**createAutomationRuleValidateRecipe**](AutomationApi.md#createAutomationRuleValidateRecipe) | **POST** /v1/automation/rules/validate-recipe | Dry-run validate one or more recipes against the live catalog.
[**createAutomationSharingSchedule**](AutomationApi.md#createAutomationSharingSchedule) | **POST** /v1/automation/sharing-schedules | Create a sharing schedule for one marketplace: action (share | bump), source (closet | party with partyIds), order, pace, perRunCap, dailyCap, window { start, end }, days (0 &#x3D; Sunday), roundsPerDay, timezone, filters, followBack, returnShare. Unsent settings default; it starts on unless enabled is false.
[**createAutomationSharingScheduleRun**](AutomationApi.md#createAutomationSharingScheduleRun) | **POST** /v1/automation/sharing-schedules/{id}/run | Share now: run one round of the schedule right away (the store&#39;s automation guardrails still apply).
[**createRepriceEventApprove**](AutomationApi.md#createRepriceEventApprove) | **POST** /v1/reprice-events/{id}/approve | Apply a pending reprice proposal: the recorded price goes to the recorded platform listing. Proposals older than three days expire instead.
[**createRepriceEventSkip**](AutomationApi.md#createRepriceEventSkip) | **POST** /v1/reprice-events/{id}/skip | Skip a pending reprice proposal; the price stays as it is.
[**createRepricingAssignment**](AutomationApi.md#createRepricingAssignment) | **POST** /v1/repricing/assignments | Reprice a listing set, a saved listings view or a category with one strategy. The floor is never breached (breakEvenFloor raises it to cover cost); approvalMode \&quot;ask\&quot; records each change for approval instead of applying it.
[**deleteAutomationRule**](AutomationApi.md#deleteAutomationRule) | **DELETE** /v1/automation/rules/{id} | Delete an automation rule.
[**deleteAutomationSharingSchedule**](AutomationApi.md#deleteAutomationSharingSchedule) | **DELETE** /v1/automation/sharing-schedules/{id} | Remove a sharing schedule. Its workflow is archived; its runs stay readable.
[**deleteRepricingAssignment**](AutomationApi.md#deleteRepricingAssignment) | **DELETE** /v1/repricing/assignments/{id} | Stop a repricing assignment. Its past decisions stay in /v1/reprice-events.
[**getAutomationActivity**](AutomationApi.md#getAutomationActivity) | **GET** /v1/automation/activity | What your sharing and engagement bots did, what runs next, and today&#39;s cap usage.
[**getAutomationActivityOutcome**](AutomationApi.md#getAutomationActivityOutcome) | **GET** /v1/automation/activity/outcomes | What sharing and relisting earned: likes, offers and sales in the 72 hours after.
[**getAutomationAutoPrint**](AutomationApi.md#getAutomationAutoPrint) | **GET** /v1/automation/auto-print | Whether labels print automatically: enabled, workflowId, lastPrintedAt, printedToday.
[**getAutomationCatalog**](AutomationApi.md#getAutomationCatalog) | **GET** /v1/automation/catalog | Supported triggerType / actionType / conditionType values for automation rules.
[**getAutomationGuardrail**](AutomationApi.md#getAutomationGuardrail) | **GET** /v1/automation/guardrails | Get the store&#39;s automation guardrails.
[**getAutomationGuardrailUsage**](AutomationApi.md#getAutomationGuardrailUsage) | **GET** /v1/automation/guardrails/usage | Get today&#39;s automation usage against the daily limits.
[**getAutomationRule**](AutomationApi.md#getAutomationRule) | **GET** /v1/automation/rules/{id} | Get a single automation rule.
[**getAutomationRuleExport**](AutomationApi.md#getAutomationRuleExport) | **GET** /v1/automation/rules/export | Export the user&#39;s full rule library as a portable recipe bundle.
[**getAutomationRuleExportById**](AutomationApi.md#getAutomationRuleExportById) | **GET** /v1/automation/rules/{id}/export | Export a single automation rule as a portable recipe.
[**getAutomationSharingSchedule**](AutomationApi.md#getAutomationSharingSchedule) | **GET** /v1/automation/sharing-schedules/{id} | One sharing schedule.
[**getRepricingStrategy**](AutomationApi.md#getRepricingStrategy) | **GET** /v1/repricing/strategies | The repricing strategies with the settings each takes, the settings every strategy takes, how often an assignment can check, and the approval modes.
[**listAutomationActivityEvents**](AutomationApi.md#listAutomationActivityEvents) | **GET** /v1/automation/activity/events | The activity tracker: every share, relist, bump, offer and follow your automations made.
[**listAutomationRules**](AutomationApi.md#listAutomationRules) | **GET** /v1/automation/rules | List automation rules.
[**listAutomationRuns**](AutomationApi.md#listAutomationRuns) | **GET** /v1/automation/runs | Per-fire history for automation rules and workflow chain runs.
[**listAutomationSharingScheduleOptions**](AutomationApi.md#listAutomationSharingScheduleOptions) | **GET** /v1/automation/sharing-schedules/options | Every marketplace a sharing schedule can run on, with what it supports: share and/or bump, parties, follow-back and return shares.
[**listAutomationSharingSchedules**](AutomationApi.md#listAutomationSharingSchedules) | **GET** /v1/automation/sharing-schedules | Sharing schedules: per marketplace, what is shared or bumped, in which order and pace, in which active window, how many rounds a day, with on/off, the last and the next run.
[**listRepriceEvents**](AutomationApi.md#listRepriceEvents) | **GET** /v1/reprice-events | Reprice decisions, newest first: applied, held at a floor, or pending approval (pending&#x3D;true for only those waiting).
[**listRepricingAssignments**](AutomationApi.md#listRepricingAssignments) | **GET** /v1/repricing/assignments | Repricing assignments: which listings are repriced with which strategy, floor and approval mode, with the last price moved, the next check and how many changes wait for approval.
[**updateAutomationAutoPrint**](AutomationApi.md#updateAutomationAutoPrint) | **PUT** /v1/automation/auto-print | Turn auto-print labels on or off. On creates the one \&quot;Auto-print labels\&quot; workflow (or re-enables it); it never buys a label; labels print once per parcel and only while your print agent is online. Pause and quiet hours apply.
[**updateAutomationGuardrail**](AutomationApi.md#updateAutomationGuardrail) | **PUT** /v1/automation/guardrails | Update the store&#39;s automation guardrails.
[**updateAutomationRule**](AutomationApi.md#updateAutomationRule) | **PUT** /v1/automation/rules/{id} | Update an automation rule (full replace).
[**updateAutomationSharingSchedule**](AutomationApi.md#updateAutomationSharingSchedule) | **PATCH** /v1/automation/sharing-schedules/{id} | Change a sharing schedule (any setting; the marketplace is fixed), or pause / resume it with enabled.
[**updateRepricingAssignment**](AutomationApi.md#updateRepricingAssignment) | **PATCH** /v1/repricing/assignments/{id} | Change a repricing assignment (any field; a new strategy starts from the params sent with it), or pause / resume it with enabled.


<a name="createAutomationPause"></a>
# **createAutomationPause**
> AutomationResponse createAutomationPause(createAutomationPauseRequest)

Pause every automation of the store.

Runs still start and queue, but every step that shares, follows, relists, sends offers or changes prices skips with \&quot;Paused\&quot;. &#x60;until&#x60; (ISO time) lifts the pause by itself; without it the pause holds until resumed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val createAutomationPauseRequest : CreateAutomationPauseRequest =  // CreateAutomationPauseRequest | 
try {
    val result : AutomationResponse = apiInstance.createAutomationPause(createAutomationPauseRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createAutomationPause")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createAutomationPause")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomationPauseRequest** | **CreateAutomationPauseRequest**|  | [optional]

### Return type

**AutomationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAutomationResume"></a>
# **createAutomationResume**
> AutomationResponse createAutomationResume()

Resume the store&#39;s automations.

Lifts the pause.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : AutomationResponse = apiInstance.createAutomationResume()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createAutomationResume")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createAutomationResume")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**AutomationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createAutomationRule"></a>
# **createAutomationRule**
> ListAutomationRulesItem createAutomationRule()

Create an automation rule.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : ListAutomationRulesItem = apiInstance.createAutomationRule()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createAutomationRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createAutomationRule")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListAutomationRulesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createAutomationRuleImport"></a>
# **createAutomationRuleImport**
> CreateAutomationRuleImportResponse createAutomationRuleImport(createAutomationRuleImportRequest, activate)

Import one or more rules from recipe JSON (single or bundle).

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val createAutomationRuleImportRequest : CreateAutomationRuleImportRequest =  // CreateAutomationRuleImportRequest | 
val activate : kotlin.Boolean = true // kotlin.Boolean | 
try {
    val result : CreateAutomationRuleImportResponse = apiInstance.createAutomationRuleImport(createAutomationRuleImportRequest, activate)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createAutomationRuleImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createAutomationRuleImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomationRuleImportRequest** | **CreateAutomationRuleImportRequest**|  |
 **activate** | **kotlin.Boolean**|  | [optional] [default to false]

### Return type

**CreateAutomationRuleImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAutomationRuleRunNow"></a>
# **createAutomationRuleRunNow**
> CreateAutomationRuleRunNowResponse createAutomationRuleRunNow(id)

Fire an automation rule immediately.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateAutomationRuleRunNowResponse = apiInstance.createAutomationRuleRunNow(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createAutomationRuleRunNow")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createAutomationRuleRunNow")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateAutomationRuleRunNowResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createAutomationRuleToggle"></a>
# **createAutomationRuleToggle**
> GetAutomationRuleResponse createAutomationRuleToggle(id)

Flip an automation rule between active and inactive.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetAutomationRuleResponse = apiInstance.createAutomationRuleToggle(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createAutomationRuleToggle")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createAutomationRuleToggle")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetAutomationRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createAutomationRuleValidateRecipe"></a>
# **createAutomationRuleValidateRecipe**
> CreateAutomationRuleValidateRecipeResponse createAutomationRuleValidateRecipe(createAutomationRuleValidateRecipeRequest)

Dry-run validate one or more recipes against the live catalog.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val createAutomationRuleValidateRecipeRequest : CreateAutomationRuleValidateRecipeRequest =  // CreateAutomationRuleValidateRecipeRequest | 
try {
    val result : CreateAutomationRuleValidateRecipeResponse = apiInstance.createAutomationRuleValidateRecipe(createAutomationRuleValidateRecipeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createAutomationRuleValidateRecipe")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createAutomationRuleValidateRecipe")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomationRuleValidateRecipeRequest** | **CreateAutomationRuleValidateRecipeRequest**|  |

### Return type

**CreateAutomationRuleValidateRecipeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAutomationSharingSchedule"></a>
# **createAutomationSharingSchedule**
> AutomationSharingScheduleResponse createAutomationSharingSchedule(createAutomationSharingScheduleRequest)

Create a sharing schedule for one marketplace: action (share | bump), source (closet | party with partyIds), order, pace, perRunCap, dailyCap, window { start, end }, days (0 &#x3D; Sunday), roundsPerDay, timezone, filters, followBack, returnShare. Unsent settings default; it starts on unless enabled is false.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val createAutomationSharingScheduleRequest : CreateAutomationSharingScheduleRequest =  // CreateAutomationSharingScheduleRequest | 
try {
    val result : AutomationSharingScheduleResponse = apiInstance.createAutomationSharingSchedule(createAutomationSharingScheduleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createAutomationSharingSchedule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createAutomationSharingSchedule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomationSharingScheduleRequest** | **CreateAutomationSharingScheduleRequest**|  | [optional]

### Return type

**AutomationSharingScheduleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAutomationSharingScheduleRun"></a>
# **createAutomationSharingScheduleRun**
> CreateAutomationSharingScheduleRunResponse createAutomationSharingScheduleRun(id)

Share now: run one round of the schedule right away (the store&#39;s automation guardrails still apply).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateAutomationSharingScheduleRunResponse = apiInstance.createAutomationSharingScheduleRun(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createAutomationSharingScheduleRun")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createAutomationSharingScheduleRun")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateAutomationSharingScheduleRunResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRepriceEventApprove"></a>
# **createRepriceEventApprove**
> CreateRepriceEventSkipResponse createRepriceEventApprove(id)

Apply a pending reprice proposal: the recorded price goes to the recorded platform listing. Proposals older than three days expire instead.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateRepriceEventSkipResponse = apiInstance.createRepriceEventApprove(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createRepriceEventApprove")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createRepriceEventApprove")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateRepriceEventSkipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRepriceEventSkip"></a>
# **createRepriceEventSkip**
> CreateRepriceEventSkipResponse createRepriceEventSkip(id)

Skip a pending reprice proposal; the price stays as it is.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateRepriceEventSkipResponse = apiInstance.createRepriceEventSkip(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createRepriceEventSkip")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createRepriceEventSkip")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateRepriceEventSkipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRepricingAssignment"></a>
# **createRepricingAssignment**
> CreateRepricingAssignmentResponse createRepricingAssignment(createRepricingAssignmentRequest)

Reprice a listing set, a saved listings view or a category with one strategy. The floor is never breached (breakEvenFloor raises it to cover cost); approvalMode \&quot;ask\&quot; records each change for approval instead of applying it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val createRepricingAssignmentRequest : CreateRepricingAssignmentRequest =  // CreateRepricingAssignmentRequest | 
try {
    val result : CreateRepricingAssignmentResponse = apiInstance.createRepricingAssignment(createRepricingAssignmentRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#createRepricingAssignment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#createRepricingAssignment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createRepricingAssignmentRequest** | **CreateRepricingAssignmentRequest**|  | [optional]

### Return type

**CreateRepricingAssignmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteAutomationRule"></a>
# **deleteAutomationRule**
> OkResponse deleteAutomationRule(id)

Delete an automation rule.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteAutomationRule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#deleteAutomationRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#deleteAutomationRule")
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

<a name="deleteAutomationSharingSchedule"></a>
# **deleteAutomationSharingSchedule**
> DeleteStoryResponse deleteAutomationSharingSchedule(id)

Remove a sharing schedule. Its workflow is archived; its runs stay readable.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteStoryResponse = apiInstance.deleteAutomationSharingSchedule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#deleteAutomationSharingSchedule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#deleteAutomationSharingSchedule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteStoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteRepricingAssignment"></a>
# **deleteRepricingAssignment**
> DeleteStoryResponse deleteRepricingAssignment(id)

Stop a repricing assignment. Its past decisions stay in /v1/reprice-events.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteStoryResponse = apiInstance.deleteRepricingAssignment(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#deleteRepricingAssignment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#deleteRepricingAssignment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteStoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAutomationActivity"></a>
# **getAutomationActivity**
> GetAutomationActivityResponse getAutomationActivity(range)

What your sharing and engagement bots did, what runs next, and today&#39;s cap usage.

&#x60;summary&#x60;: per marketplace, how many closet / community / party shares, relists, bumps, offers sent, follows and unfollows went out in the range (&#x60;counts&#x60;), with &#x60;failed&#x60; and &#x60;skipped&#x60;. &#x60;next&#x60;: the next scheduled fires of the workflows that take those actions. &#x60;caps&#x60;: today&#39;s counters against the daily limits (&#x60;used&#x60; / &#x60;cap&#x60;). &#x60;summary.partial&#x60; is true when the range held more steps than one read covers.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val range : kotlin.String = range_example // kotlin.String | The window: last 24 hours, 7 days or 30 days.
try {
    val result : GetAutomationActivityResponse = apiInstance.getAutomationActivity(range)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getAutomationActivity")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getAutomationActivity")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **kotlin.String**| The window: last 24 hours, 7 days or 30 days. | [optional] [default to 24h] [enum: 24h, 7d, 30d]

### Return type

**GetAutomationActivityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAutomationActivityOutcome"></a>
# **getAutomationActivityOutcome**
> GetAutomationActivityOutcomeResponse getAutomationActivityOutcome(range)

What sharing and relisting earned: likes, offers and sales in the 72 hours after.

&#x60;treated&#x60;: listings shared, relisted or bumped in the range, with likes, offers and sales &#x60;per&#x60; action in the 72 hours after it (&#x60;byKind&#x60; splits share / relist / bump). &#x60;untreated&#x60;: listings live somewhere with none of those in the range, &#x60;per&#x60; listing per 72 hours. &#x60;lift&#x60; &#x3D; treated ÷ untreated (null when there is nothing to compare).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val range : kotlin.String = range_example // kotlin.String | The window: last 24 hours, 7 days or 30 days.
try {
    val result : GetAutomationActivityOutcomeResponse = apiInstance.getAutomationActivityOutcome(range)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getAutomationActivityOutcome")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getAutomationActivityOutcome")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **kotlin.String**| The window: last 24 hours, 7 days or 30 days. | [optional] [default to 24h] [enum: 24h, 7d, 30d]

### Return type

**GetAutomationActivityOutcomeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAutomationAutoPrint"></a>
# **getAutomationAutoPrint**
> GetAutomationAutoPrintResponse getAutomationAutoPrint()

Whether labels print automatically: enabled, workflowId, lastPrintedAt, printedToday.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : GetAutomationAutoPrintResponse = apiInstance.getAutomationAutoPrint()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getAutomationAutoPrint")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getAutomationAutoPrint")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAutomationAutoPrintResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAutomationCatalog"></a>
# **getAutomationCatalog**
> GetAutomationCatalogResponse getAutomationCatalog()

Supported triggerType / actionType / conditionType values for automation rules.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : GetAutomationCatalogResponse = apiInstance.getAutomationCatalog()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getAutomationCatalog")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getAutomationCatalog")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAutomationCatalogResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAutomationGuardrail"></a>
# **getAutomationGuardrail**
> AutomationResponse getAutomationGuardrail()

Get the store&#39;s automation guardrails.

&#x60;paused&#x60; / &#x60;pausedUntil&#x60; (and &#x60;pausedNow&#x60;, whether the pause is in force), &#x60;quietHours&#x60; ({ start, end, tz, days }), &#x60;platformCaps&#x60; (the seller&#39;s own daily limits; missing &#x3D; recommended), &#x60;limits&#x60; (every daily limit in force with its recommended value), and price safety: &#x60;maxSingleDropBps&#x60;, &#x60;maxDropPer30dBps&#x60;, &#x60;protectedTags&#x60;, &#x60;minMarginBps&#x60; (basis points; null &#x3D; off). &#x60;timezone&#x60; is the zone days and quiet hours are counted in.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : AutomationResponse = apiInstance.getAutomationGuardrail()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getAutomationGuardrail")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getAutomationGuardrail")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**AutomationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAutomationGuardrailUsage"></a>
# **getAutomationGuardrailUsage**
> GetAutomationGuardrailUsageResponse getAutomationGuardrailUsage()

Get today&#39;s automation usage against the daily limits.

One row per marketplace and action (&#x60;shares&#x60;, &#x60;follows&#x60;, &#x60;relists&#x60;, &#x60;offers&#x60;, &#x60;price_changes&#x60;, &#x60;likes&#x60;) with &#x60;used&#x60; today, the &#x60;cap&#x60; in force and the &#x60;recommended&#x60; value. &#x60;day&#x60; is the local day in &#x60;timezone&#x60;; counters reset at local midnight.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : GetAutomationGuardrailUsageResponse = apiInstance.getAutomationGuardrailUsage()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getAutomationGuardrailUsage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getAutomationGuardrailUsage")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAutomationGuardrailUsageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAutomationRule"></a>
# **getAutomationRule**
> GetAutomationRuleResponse getAutomationRule(id)

Get a single automation rule.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetAutomationRuleResponse = apiInstance.getAutomationRule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getAutomationRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getAutomationRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetAutomationRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAutomationRuleExport"></a>
# **getAutomationRuleExport**
> GetAutomationRuleExportResponse getAutomationRuleExport()

Export the user&#39;s full rule library as a portable recipe bundle.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : GetAutomationRuleExportResponse = apiInstance.getAutomationRuleExport()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getAutomationRuleExport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getAutomationRuleExport")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAutomationRuleExportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAutomationRuleExportById"></a>
# **getAutomationRuleExportById**
> GetAutomationRuleExportByIdResponse getAutomationRuleExportById(id)

Export a single automation rule as a portable recipe.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetAutomationRuleExportByIdResponse = apiInstance.getAutomationRuleExportById(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getAutomationRuleExportById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getAutomationRuleExportById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetAutomationRuleExportByIdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAutomationSharingSchedule"></a>
# **getAutomationSharingSchedule**
> AutomationSharingScheduleResponse getAutomationSharingSchedule(id)

One sharing schedule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : AutomationSharingScheduleResponse = apiInstance.getAutomationSharingSchedule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getAutomationSharingSchedule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getAutomationSharingSchedule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**AutomationSharingScheduleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getRepricingStrategy"></a>
# **getRepricingStrategy**
> GetRepricingStrategyResponse getRepricingStrategy()

The repricing strategies with the settings each takes, the settings every strategy takes, how often an assignment can check, and the approval modes.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : GetRepricingStrategyResponse = apiInstance.getRepricingStrategy()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#getRepricingStrategy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#getRepricingStrategy")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetRepricingStrategyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listAutomationActivityEvents"></a>
# **listAutomationActivityEvents**
> ListAutomationActivityEventsResponse listAutomationActivityEvents(range, view, action, platform, status, workflowId, page, limit)

The activity tracker: every share, relist, bump, offer and follow your automations made.

Newest first. Each row: &#x60;at&#x60;, &#x60;platform&#x60;, &#x60;action&#x60;, &#x60;status&#x60; (done | failed | skipped), the &#x60;listingId&#x60; and &#x60;listingTitle&#x60; (or the follow &#x60;target&#x60;), &#x60;reason&#x60; + &#x60;reasonLabel&#x60; when skipped (excluded by filter, daily cap reached, likers got an offer recently…), &#x60;error&#x60; when failed, and the workflow and run.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val range : kotlin.String = range_example // kotlin.String | The window: last 24 hours, 7 days or 30 days.
val view : kotlin.String = view_example // kotlin.String | Only one family of actions.
val action : kotlin.String = action_example // kotlin.String | 
val platform : kotlin.String = platform_example // kotlin.String | A marketplace id, e.g. poshmark.
val status : kotlin.String = status_example // kotlin.String | 
val workflowId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListAutomationActivityEventsResponse = apiInstance.listAutomationActivityEvents(range, view, action, platform, status, workflowId, page, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#listAutomationActivityEvents")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#listAutomationActivityEvents")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **kotlin.String**| The window: last 24 hours, 7 days or 30 days. | [optional] [default to 24h] [enum: 24h, 7d, 30d]
 **view** | **kotlin.String**| Only one family of actions. | [optional] [enum: shares, relists, offers, follows]
 **action** | **kotlin.String**|  | [optional] [enum: self_share, community_share, party_share, relist, bump, offer_sent, follow, unfollow]
 **platform** | **kotlin.String**| A marketplace id, e.g. poshmark. | [optional]
 **status** | **kotlin.String**|  | [optional] [enum: done, failed, skipped]
 **workflowId** | **java.util.UUID**|  | [optional]
 **page** | **kotlin.Int**|  | [optional] [default to 1]
 **limit** | **kotlin.Int**|  | [optional] [default to 25]

### Return type

**ListAutomationActivityEventsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listAutomationRules"></a>
# **listAutomationRules**
> ListAutomationRulesResponse listAutomationRules()

List automation rules.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : ListAutomationRulesResponse = apiInstance.listAutomationRules()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#listAutomationRules")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#listAutomationRules")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListAutomationRulesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listAutomationRuns"></a>
# **listAutomationRuns**
> ListAutomationRunsResponse listAutomationRuns(ruleId, chainId, limit)

Per-fire history for automation rules and workflow chain runs.

Deprecated: use /v1/workflow-runs.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val ruleId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val chainId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListAutomationRunsResponse = apiInstance.listAutomationRuns(ruleId, chainId, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#listAutomationRuns")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#listAutomationRuns")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ruleId** | **java.util.UUID**|  | [optional]
 **chainId** | **java.util.UUID**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional] [default to 100]

### Return type

**ListAutomationRunsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listAutomationSharingScheduleOptions"></a>
# **listAutomationSharingScheduleOptions**
> ListAutomationSharingScheduleOptionsResponse listAutomationSharingScheduleOptions()

Every marketplace a sharing schedule can run on, with what it supports: share and/or bump, parties, follow-back and return shares.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : ListAutomationSharingScheduleOptionsResponse = apiInstance.listAutomationSharingScheduleOptions()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#listAutomationSharingScheduleOptions")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#listAutomationSharingScheduleOptions")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListAutomationSharingScheduleOptionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listAutomationSharingSchedules"></a>
# **listAutomationSharingSchedules**
> ListAutomationSharingSchedulesResponse listAutomationSharingSchedules()

Sharing schedules: per marketplace, what is shared or bumped, in which order and pace, in which active window, how many rounds a day, with on/off, the last and the next run.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : ListAutomationSharingSchedulesResponse = apiInstance.listAutomationSharingSchedules()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#listAutomationSharingSchedules")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#listAutomationSharingSchedules")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListAutomationSharingSchedulesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listRepriceEvents"></a>
# **listRepriceEvents**
> ListRepriceEventsResponse listRepriceEvents(pending, listingId, limit)

Reprice decisions, newest first: applied, held at a floor, or pending approval (pending&#x3D;true for only those waiting).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val pending : kotlin.String = pending_example // kotlin.String | 
val listingId : kotlin.String = listingId_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListRepriceEventsResponse = apiInstance.listRepriceEvents(pending, listingId, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#listRepriceEvents")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#listRepriceEvents")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pending** | **kotlin.String**|  | [optional] [enum: true, false]
 **listingId** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListRepriceEventsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listRepricingAssignments"></a>
# **listRepricingAssignments**
> ListRepricingAssignmentsResponse listRepricingAssignments()

Repricing assignments: which listings are repriced with which strategy, floor and approval mode, with the last price moved, the next check and how many changes wait for approval.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
try {
    val result : ListRepricingAssignmentsResponse = apiInstance.listRepricingAssignments()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#listRepricingAssignments")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#listRepricingAssignments")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListRepricingAssignmentsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateAutomationAutoPrint"></a>
# **updateAutomationAutoPrint**
> GetAutomationAutoPrintResponse updateAutomationAutoPrint(enabledRequest)

Turn auto-print labels on or off. On creates the one \&quot;Auto-print labels\&quot; workflow (or re-enables it); it never buys a label; labels print once per parcel and only while your print agent is online. Pause and quiet hours apply.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val enabledRequest : EnabledRequest =  // EnabledRequest | 
try {
    val result : GetAutomationAutoPrintResponse = apiInstance.updateAutomationAutoPrint(enabledRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#updateAutomationAutoPrint")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#updateAutomationAutoPrint")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **enabledRequest** | **EnabledRequest**|  | [optional]

### Return type

**GetAutomationAutoPrintResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateAutomationGuardrail"></a>
# **updateAutomationGuardrail**
> AutomationResponse updateAutomationGuardrail(updateAutomationGuardrailRequest)

Update the store&#39;s automation guardrails.

Only the fields sent change. &#x60;platformCaps&#x60; replaces the seller&#39;s own daily limits (&#x60;{ poshmark: { shares: 6000 } }&#x60;; a missing action uses the recommended limit, max 100000). &#x60;quietHours&#x60; is &#x60;{ start: \&quot;HH:MM\&quot;, end: \&quot;HH:MM\&quot;, tz?, days? }&#x60; (days 0 &#x3D; Sunday) or null. Price safety is in basis points (2500 &#x3D; 25%), null &#x3D; off. Returns the guardrails.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val updateAutomationGuardrailRequest : UpdateAutomationGuardrailRequest =  // UpdateAutomationGuardrailRequest | 
try {
    val result : AutomationResponse = apiInstance.updateAutomationGuardrail(updateAutomationGuardrailRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#updateAutomationGuardrail")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#updateAutomationGuardrail")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAutomationGuardrailRequest** | **UpdateAutomationGuardrailRequest**|  | [optional]

### Return type

**AutomationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateAutomationRule"></a>
# **updateAutomationRule**
> GetAutomationRuleResponse updateAutomationRule(id)

Update an automation rule (full replace).

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetAutomationRuleResponse = apiInstance.updateAutomationRule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#updateAutomationRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#updateAutomationRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetAutomationRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateAutomationSharingSchedule"></a>
# **updateAutomationSharingSchedule**
> AutomationSharingScheduleResponse updateAutomationSharingSchedule(id, updateAutomationSharingScheduleRequest)

Change a sharing schedule (any setting; the marketplace is fixed), or pause / resume it with enabled.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateAutomationSharingScheduleRequest : UpdateAutomationSharingScheduleRequest =  // UpdateAutomationSharingScheduleRequest | 
try {
    val result : AutomationSharingScheduleResponse = apiInstance.updateAutomationSharingSchedule(id, updateAutomationSharingScheduleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#updateAutomationSharingSchedule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#updateAutomationSharingSchedule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateAutomationSharingScheduleRequest** | **UpdateAutomationSharingScheduleRequest**|  | [optional]

### Return type

**AutomationSharingScheduleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateRepricingAssignment"></a>
# **updateRepricingAssignment**
> CreateRepricingAssignmentResponse updateRepricingAssignment(id, updateRepricingAssignmentRequest)

Change a repricing assignment (any field; a new strategy starts from the params sent with it), or pause / resume it with enabled.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AutomationApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateRepricingAssignmentRequest : UpdateRepricingAssignmentRequest =  // UpdateRepricingAssignmentRequest | 
try {
    val result : CreateRepricingAssignmentResponse = apiInstance.updateRepricingAssignment(id, updateRepricingAssignmentRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AutomationApi#updateRepricingAssignment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AutomationApi#updateRepricingAssignment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateRepricingAssignmentRequest** | **UpdateRepricingAssignmentRequest**|  | [optional]

### Return type

**CreateRepricingAssignmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


# AnalyticsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAnalyticExperiment**](AnalyticsApi.md#createAnalyticExperiment) | **POST** /v1/analytics/experiments | Start a listing experiment. split: 2-4 live platform listings observed over the same window; sequential: one platform listing, before vs after changeAt (optionally applying a new price).
[**createAnalyticExperimentDeclare**](AnalyticsApi.md#createAnalyticExperimentDeclare) | **POST** /v1/analytics/experiments/{id}/declare | Record the outcome: a winning arm, no difference, or inconclusive. Concludes the experiment.
[**createAnalyticExperimentStop**](AnalyticsApi.md#createAnalyticExperimentStop) | **POST** /v1/analytics/experiments/{id}/stop | Stop an experiment: no more data is counted after now.
[**createAnalyticGoal**](AnalyticsApi.md#createAnalyticGoal) | **POST** /v1/analytics/goals | Set a goal: metric (profit, revenue, units_sold, listings_created, sell_through), period (week, month, quarter, year) and targetValue in the metric unit (integer cents, a count, or a fraction 0-1 for sell_through).
[**deleteAnalyticExperiment**](AnalyticsApi.md#deleteAnalyticExperiment) | **DELETE** /v1/analytics/experiments/{id} | Delete an experiment. The listings are untouched.
[**deleteAnalyticGoal**](AnalyticsApi.md#deleteAnalyticGoal) | **DELETE** /v1/analytics/goals/{id} | Delete a goal.
[**getAnalyticAutomation**](AnalyticsApi.md#getAnalyticAutomation) | **GET** /v1/analytics/automation | Automation impact: runs, touches, attributed orders and net profit, offers accepted and cost per workflow.
[**getAnalyticAutomationByWorkflowId**](AnalyticsApi.md#getAnalyticAutomationByWorkflowId) | **GET** /v1/analytics/automation/{workflowId} | One workflow&#39;s automation impact with a daily series.
[**getAnalyticBenchmark**](AnalyticsApi.md#getAnalyticBenchmark) | **GET** /v1/analytics/benchmarks | How your sell-through (90 days), days to sell, take rate and average offer discount compare with similar sellers (same marketplace, top-level category and size band): your value, the cohort p25 / p50 / p75 and the share of the cohort you beat, overall, per marketplace and per category. A cohort under 20 sellers is hidden. Empty with sharing false when you opted out.
[**getAnalyticBenchmarkSharing**](AnalyticsApi.md#getAnalyticBenchmarkSharing) | **GET** /v1/analytics/benchmarks/sharing | Whether your numbers are shared, anonymously, in seller benchmarks (default on).
[**getAnalyticBookkeeping**](AnalyticsApi.md#getAnalyticBookkeeping) | **GET** /v1/analytics/bookkeeping | Monthly P&amp;L + per-platform breakdown for a calendar year.
[**getAnalyticByPlatform**](AnalyticsApi.md#getAnalyticByPlatform) | **GET** /v1/analytics/by-platform | Sales, net sales, fees and net profit by platform for the last N days.
[**getAnalyticCompare**](AnalyticsApi.md#getAnalyticCompare) | **GET** /v1/analytics/compare | Compare 2-4 of your listings: columns of price, quality, channels, views, favorites, offers and outcome, engagement curves, the fields that differ, and observational tests of favorite rate, view-to-offer rate and views per day.
[**getAnalyticDashboard**](AnalyticsApi.md#getAnalyticDashboard) | **GET** /v1/analytics/dashboard | Composite dashboard: KPIs + breakdowns + recent activity.
[**getAnalyticExperiment**](AnalyticsApi.md#getAnalyticExperiment) | **GET** /v1/analytics/experiments | Your listing A/B experiments, newest first, with status, days running and the current verdict.
[**getAnalyticExperimentById**](AnalyticsApi.md#getAnalyticExperimentById) | **GET** /v1/analytics/experiments/{id} | One experiment: arms with their windows, exposure and rates, the primary-metric test per arm against A, guardrail tests, the daily series and what to do next.
[**getAnalyticGoal**](AnalyticsApi.md#getAnalyticGoal) | **GET** /v1/analytics/goals | Your store&#39;s goals: a target for net profit, net sales, units sold, listings or sell-through per week, month, quarter or year.
[**getAnalyticGoalProgress**](AnalyticsApi.md#getAnalyticGoalProgress) | **GET** /v1/analytics/goals/progress | Each active goal this period: actual to date, where you should be by now (straight line and by your usual day-of-week pattern), the projection and ahead / on_pace / behind / achieved.
[**getAnalyticInventory**](AnalyticsApi.md#getAnalyticInventory) | **GET** /v1/analytics/inventory | Unsold stock: aging buckets with cost, listed value and market value, the 20 listings most in need of attention, shelf value over time, cohort sell-through at the chosen maturity, listed vs sold velocity and data health.
[**getAnalyticItem**](AnalyticsApi.md#getAnalyticItem) | **GET** /v1/analytics/items | Per-item P&amp;L for sold inventory.
[**getAnalyticItemByListingId**](AnalyticsApi.md#getAnalyticItemByListingId) | **GET** /v1/analytics/items/{listingId} | One listing in depth: channels with views, favorites and offers, the merged timeline, engagement series, price history, comps, money waterfall, days on market, offers, messages, experiments and suggestions.
[**getAnalyticMarketplace**](AnalyticsApi.md#getAnalyticMarketplace) | **GET** /v1/analytics/marketplaces | Every marketplace side by side: net sales and profit, units, ASP, take rate, margin, shipping subsidy, days to sell, sell-through, cancel and return rates, offers and engagement; with vs&#x3D;2-3 platforms, a head-to-head over listings live on all of them.
[**getAnalyticMarketplaceByPlatform**](AnalyticsApi.md#getAnalyticMarketplaceByPlatform) | **GET** /v1/analytics/marketplaces/{platform} | One marketplace in depth: its row, the money series, fee breakdown, days-to-sell and price-realization histograms, categories, top items, at-risk listings, a day-by-hour sales heatmap and offer stats.
[**getAnalyticOffer**](AnalyticsApi.md#getAnalyticOffer) | **GET** /v1/analytics/offers | Offers analytics: offers received and sent, accept rate, average offer vs ask, conversion to a sale, sales and net profit from offers and the discount given, with a series, a split by marketplace, by who answered (you, a workflow, a rule, a detected-event policy, the marketplace) and by discount band, and the band that earns the most per offer.
[**getAnalyticOverview**](AnalyticsApi.md#getAnalyticOverview) | **GET** /v1/analytics/overview | KPIs with deltas (net sales, net profit, units, ASP, margin, sell-through, median days to sell, active listings, take rate), the trend series, by-marketplace split, top categories, brands and items, sell-through cohort, data health and insights.
[**getAnalyticPerformance**](AnalyticsApi.md#getAnalyticPerformance) | **GET** /v1/analytics/performance | Per-listing performance: channels, views, favorites, offers and conversations in the period, units sold, net sales and profit, margin, days to sell and a 0-100 health score, paged and sortable.
[**getAnalyticProgram**](AnalyticsApi.md#getAnalyticProgram) | **GET** /v1/analytics/programs/{program} | One program&#39;s report over a date range (default the last 30 days, at most 366): KPIs, a daily trend and a breakdown table. Money in integer cents.
[**getAnalyticSegment**](AnalyticsApi.md#getAnalyticSegment) | **GET** /v1/analytics/segments | Niches along one dimension: listed and active counts, units sold, cohort sell-through, median days to sell, net sales and profit, margin, ROI, ASP and discount from ask; rows under minN are flagged lowSample.
[**getAnalyticSegmentByKey**](AnalyticsApi.md#getAnalyticSegmentByKey) | **GET** /v1/analytics/segments/{dim}/{key} | One niche in depth: its row, series, by-marketplace split, days-to-sell histogram, price bands, top items and the 10 oldest unsold listings in it.
[**getAnalyticSummary**](AnalyticsApi.md#getAnalyticSummary) | **GET** /v1/analytics/summary | Headline KPIs for the last N days (the same numbers as the analytics overview).
[**getAnalyticTimesery**](AnalyticsApi.md#getAnalyticTimesery) | **GET** /v1/analytics/timeseries | Sales and net sales over the last N days, zero-filled, one row per calendar day.
[**getAnalyticToday**](AnalyticsApi.md#getAnalyticToday) | **GET** /v1/analytics/today | Today&#39;s checklist + 14-day activity streak.
[**listInsightByPlatform**](AnalyticsApi.md#listInsightByPlatform) | **GET** /v1/insights/by-platform | Platform velocity + margin insight (90-day window): units, net sales, median days to sell, ASP and net after the real marketplace fees.
[**updateAnalyticBenchmarkSharing**](AnalyticsApi.md#updateAnalyticBenchmarkSharing) | **PUT** /v1/analytics/benchmarks/sharing | Turn sharing your numbers in the anonymous seller benchmarks on or off. Off: your numbers leave every cohort and you see no benchmarks.
[**updateAnalyticExperiment**](AnalyticsApi.md#updateAnalyticExperiment) | **PATCH** /v1/analytics/experiments/{id} | Rename an experiment or change its hypothesis, notes or planned end.
[**updateAnalyticGoal**](AnalyticsApi.md#updateAnalyticGoal) | **PATCH** /v1/analytics/goals/{id} | Change a goal’s target or start date, pause it (active false) or resume it.


<a name="createAnalyticExperiment"></a>
# **createAnalyticExperiment**
> AnalyticExperimentResponse createAnalyticExperiment(createAnalyticExperimentRequest)

Start a listing experiment. split: 2-4 live platform listings observed over the same window; sequential: one platform listing, before vs after changeAt (optionally applying a new price).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val createAnalyticExperimentRequest : CreateAnalyticExperimentRequest =  // CreateAnalyticExperimentRequest | 
try {
    val result : AnalyticExperimentResponse = apiInstance.createAnalyticExperiment(createAnalyticExperimentRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#createAnalyticExperiment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#createAnalyticExperiment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAnalyticExperimentRequest** | **CreateAnalyticExperimentRequest**|  |

### Return type

**AnalyticExperimentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAnalyticExperimentDeclare"></a>
# **createAnalyticExperimentDeclare**
> AnalyticExperimentResponse createAnalyticExperimentDeclare(id, createAnalyticExperimentDeclareRequest)

Record the outcome: a winning arm, no difference, or inconclusive. Concludes the experiment.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val id : kotlin.String = id_example // kotlin.String | The experiment id (a uuid; any other id is a 404).
val createAnalyticExperimentDeclareRequest : CreateAnalyticExperimentDeclareRequest =  // CreateAnalyticExperimentDeclareRequest | 
try {
    val result : AnalyticExperimentResponse = apiInstance.createAnalyticExperimentDeclare(id, createAnalyticExperimentDeclareRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#createAnalyticExperimentDeclare")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#createAnalyticExperimentDeclare")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**| The experiment id (a uuid; any other id is a 404). |
 **createAnalyticExperimentDeclareRequest** | **CreateAnalyticExperimentDeclareRequest**|  |

### Return type

**AnalyticExperimentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAnalyticExperimentStop"></a>
# **createAnalyticExperimentStop**
> AnalyticExperimentResponse createAnalyticExperimentStop(id)

Stop an experiment: no more data is counted after now.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val id : kotlin.String = id_example // kotlin.String | The experiment id (a uuid; any other id is a 404).
try {
    val result : AnalyticExperimentResponse = apiInstance.createAnalyticExperimentStop(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#createAnalyticExperimentStop")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#createAnalyticExperimentStop")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**| The experiment id (a uuid; any other id is a 404). |

### Return type

**AnalyticExperimentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createAnalyticGoal"></a>
# **createAnalyticGoal**
> CreateAnalyticGoalResponse createAnalyticGoal()

Set a goal: metric (profit, revenue, units_sold, listings_created, sell_through), period (week, month, quarter, year) and targetValue in the metric unit (integer cents, a count, or a fraction 0-1 for sell_through).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
try {
    val result : CreateAnalyticGoalResponse = apiInstance.createAnalyticGoal()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#createAnalyticGoal")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#createAnalyticGoal")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateAnalyticGoalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteAnalyticExperiment"></a>
# **deleteAnalyticExperiment**
> DeleteStoryResponse deleteAnalyticExperiment(id)

Delete an experiment. The listings are untouched.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val id : kotlin.String = id_example // kotlin.String | The experiment id (a uuid; any other id is a 404).
try {
    val result : DeleteStoryResponse = apiInstance.deleteAnalyticExperiment(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#deleteAnalyticExperiment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#deleteAnalyticExperiment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**| The experiment id (a uuid; any other id is a 404). |

### Return type

**DeleteStoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteAnalyticGoal"></a>
# **deleteAnalyticGoal**
> DeleteStoryResponse deleteAnalyticGoal(id)

Delete a goal.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val id : kotlin.String = id_example // kotlin.String | The goal id (a uuid; any other id is a 404).
try {
    val result : DeleteStoryResponse = apiInstance.deleteAnalyticGoal(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#deleteAnalyticGoal")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#deleteAnalyticGoal")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**| The goal id (a uuid; any other id is a 404). |

### Return type

**DeleteStoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticAutomation"></a>
# **getAnalyticAutomation**
> GetAnalyticAutomationResponse getAnalyticAutomation()

Automation impact: runs, touches, attributed orders and net profit, offers accepted and cost per workflow.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
try {
    val result : GetAnalyticAutomationResponse = apiInstance.getAnalyticAutomation()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticAutomation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticAutomation")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAnalyticAutomationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticAutomationByWorkflowId"></a>
# **getAnalyticAutomationByWorkflowId**
> GetAnalyticAutomationByWorkflowIdResponse getAnalyticAutomationByWorkflowId(workflowId)

One workflow&#39;s automation impact with a daily series.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val workflowId : kotlin.String = workflowId_example // kotlin.String | 
try {
    val result : GetAnalyticAutomationByWorkflowIdResponse = apiInstance.getAnalyticAutomationByWorkflowId(workflowId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticAutomationByWorkflowId")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticAutomationByWorkflowId")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workflowId** | **kotlin.String**|  |

### Return type

**GetAnalyticAutomationByWorkflowIdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticBenchmark"></a>
# **getAnalyticBenchmark**
> GetAnalyticBenchmarkResponse getAnalyticBenchmark()

How your sell-through (90 days), days to sell, take rate and average offer discount compare with similar sellers (same marketplace, top-level category and size band): your value, the cohort p25 / p50 / p75 and the share of the cohort you beat, overall, per marketplace and per category. A cohort under 20 sellers is hidden. Empty with sharing false when you opted out.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
try {
    val result : GetAnalyticBenchmarkResponse = apiInstance.getAnalyticBenchmark()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticBenchmark")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticBenchmark")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAnalyticBenchmarkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticBenchmarkSharing"></a>
# **getAnalyticBenchmarkSharing**
> GetAnalyticBenchmarkSharingResponse getAnalyticBenchmarkSharing()

Whether your numbers are shared, anonymously, in seller benchmarks (default on).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
try {
    val result : GetAnalyticBenchmarkSharingResponse = apiInstance.getAnalyticBenchmarkSharing()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticBenchmarkSharing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticBenchmarkSharing")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAnalyticBenchmarkSharingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticBookkeeping"></a>
# **getAnalyticBookkeeping**
> GetAnalyticBookkeepingResponse getAnalyticBookkeeping(year)

Monthly P&amp;L + per-platform breakdown for a calendar year.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val year : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : GetAnalyticBookkeepingResponse = apiInstance.getAnalyticBookkeeping(year)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticBookkeeping")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticBookkeeping")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **java.math.BigDecimal**|  | [optional]

### Return type

**GetAnalyticBookkeepingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticByPlatform"></a>
# **getAnalyticByPlatform**
> GetAnalyticByPlatformResponse getAnalyticByPlatform(days, tz)

Sales, net sales, fees and net profit by platform for the last N days.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val days : kotlin.Int = 56 // kotlin.Int | Calendar days back, today included. Larger values are clamped to 365.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC.
try {
    val result : GetAnalyticByPlatformResponse = apiInstance.getAnalyticByPlatform(days, tz)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticByPlatform")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticByPlatform")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **days** | **kotlin.Int**| Calendar days back, today included. Larger values are clamped to 365. | [optional] [default to 30]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. | [optional]

### Return type

**GetAnalyticByPlatformResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticCompare"></a>
# **getAnalyticCompare**
> GetAnalyticCompareResponse getAnalyticCompare(ids, align, platform, tz)

Compare 2-4 of your listings: columns of price, quality, channels, views, favorites, offers and outcome, engagement curves, the fields that differ, and observational tests of favorite rate, view-to-offer rate and views per day.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val ids : kotlin.String = ids_example // kotlin.String | Comma-separated listing ids, 2 to 4. The first is arm A.
val align : kotlin.String = align_example // kotlin.String | age = x is days since first listed (default); calendar = x is the date.
val platform : kotlin.String = platform_example // kotlin.String | Restrict engagement to one channel (platform id).
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone. Default UTC.
try {
    val result : GetAnalyticCompareResponse = apiInstance.getAnalyticCompare(ids, align, platform, tz)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticCompare")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticCompare")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ids** | **kotlin.String**| Comma-separated listing ids, 2 to 4. The first is arm A. |
 **align** | **kotlin.String**| age &#x3D; x is days since first listed (default); calendar &#x3D; x is the date. | [optional] [enum: age, calendar]
 **platform** | **kotlin.String**| Restrict engagement to one channel (platform id). | [optional]
 **tz** | **kotlin.String**| IANA time zone. Default UTC. | [optional]

### Return type

**GetAnalyticCompareResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticDashboard"></a>
# **getAnalyticDashboard**
> GetAnalyticDashboardResponse getAnalyticDashboard(range, startDate, endDate, labels, tz)

Composite dashboard: KPIs + breakdowns + recent activity.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val range : kotlin.String = range_example // kotlin.String | 
val startDate : kotlin.String = startDate_example // kotlin.String | 
val endDate : kotlin.String = endDate_example // kotlin.String | 
val labels : kotlin.String = labels_example // kotlin.String | 
val tz : kotlin.String = tz_example // kotlin.String | 
try {
    val result : GetAnalyticDashboardResponse = apiInstance.getAnalyticDashboard(range, startDate, endDate, labels, tz)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticDashboard")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticDashboard")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **kotlin.String**|  | [optional] [enum: custom, 7d, 30d, 90d, 1y]
 **startDate** | **kotlin.String**|  | [optional]
 **endDate** | **kotlin.String**|  | [optional]
 **labels** | **kotlin.String**|  | [optional]
 **tz** | **kotlin.String**|  | [optional]

### Return type

**GetAnalyticDashboardResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticExperiment"></a>
# **getAnalyticExperiment**
> GetAnalyticExperimentResponse getAnalyticExperiment(status, page, size)

Your listing A/B experiments, newest first, with status, days running and the current verdict.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val status : kotlin.String = status_example // kotlin.String | Default all.
val page : kotlin.Int = 56 // kotlin.Int | 1-indexed page. Default 1.
val size : kotlin.Int = 56 // kotlin.Int | Rows per page. Default 20.
try {
    val result : GetAnalyticExperimentResponse = apiInstance.getAnalyticExperiment(status, page, size)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticExperiment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticExperiment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**| Default all. | [optional] [enum: all, running, concluded, draft]
 **page** | **kotlin.Int**| 1-indexed page. Default 1. | [optional]
 **size** | **kotlin.Int**| Rows per page. Default 20. | [optional]

### Return type

**GetAnalyticExperimentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticExperimentById"></a>
# **getAnalyticExperimentById**
> GetAnalyticExperimentByIdResponse getAnalyticExperimentById(id)

One experiment: arms with their windows, exposure and rates, the primary-metric test per arm against A, guardrail tests, the daily series and what to do next.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val id : kotlin.String = id_example // kotlin.String | The experiment id (a uuid).
try {
    val result : GetAnalyticExperimentByIdResponse = apiInstance.getAnalyticExperimentById(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticExperimentById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticExperimentById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**| The experiment id (a uuid). |

### Return type

**GetAnalyticExperimentByIdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticGoal"></a>
# **getAnalyticGoal**
> GetAnalyticGoalResponse getAnalyticGoal(scope)

Your store&#39;s goals: a target for net profit, net sales, units sold, listings or sell-through per week, month, quarter or year.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val scope : kotlin.String = scope_example // kotlin.String | 'store' (default): the store X-Storefront-Id names, else your default store. 'all': every store's goals, each naming its store in storefrontId (the account owner or an admin teammate only).
try {
    val result : GetAnalyticGoalResponse = apiInstance.getAnalyticGoal(scope)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticGoal")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticGoal")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **kotlin.String**| &#39;store&#39; (default): the store X-Storefront-Id names, else your default store. &#39;all&#39;: every store&#39;s goals, each naming its store in storefrontId (the account owner or an admin teammate only). | [optional] [enum: store, all]

### Return type

**GetAnalyticGoalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticGoalProgress"></a>
# **getAnalyticGoalProgress**
> GetAnalyticGoalProgressResponse getAnalyticGoalProgress(scope)

Each active goal this period: actual to date, where you should be by now (straight line and by your usual day-of-week pattern), the projection and ahead / on_pace / behind / achieved.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val scope : kotlin.String = scope_example // kotlin.String | 'store' (default): the store X-Storefront-Id names, else your default store. 'all': every store's goals, each naming its store in storefrontId (the account owner or an admin teammate only).
try {
    val result : GetAnalyticGoalProgressResponse = apiInstance.getAnalyticGoalProgress(scope)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticGoalProgress")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticGoalProgress")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **kotlin.String**| &#39;store&#39; (default): the store X-Storefront-Id names, else your default store. &#39;all&#39;: every store&#39;s goals, each naming its store in storefrontId (the account owner or an admin teammate only). | [optional] [enum: store, all]

### Return type

**GetAnalyticGoalProgressResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticInventory"></a>
# **getAnalyticInventory**
> GetAnalyticInventoryResponse getAnalyticInventory(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, maturity)

Unsold stock: aging buckets with cost, listed value and market value, the 20 listings most in need of attention, shelf value over time, cohort sell-through at the chosen maturity, listed vs sold velocity and data health.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val range : kotlin.String = range_example // kotlin.String | Reporting window. Default 30d. custom needs from and to.
val from : kotlin.String = from_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val to : kotlin.String = to_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val compare : kotlin.String = compare_example // kotlin.String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
val cmpFrom : kotlin.String = cmpFrom_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val cmpTo : kotlin.String = cmpTo_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val labels : kotlin.String = labels_example // kotlin.String | Comma-separated inventory labels (any of them).
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated platform ids.
val category : kotlin.String = category_example // kotlin.String | Canonical main-category key.
val brand : kotlin.String = brand_example // kotlin.String | Brand name.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
val maturity : kotlin.Int = 56 // kotlin.Int | Days an item has to sell within to count as sold in the cohort. Default 30.
try {
    val result : GetAnalyticInventoryResponse = apiInstance.getAnalyticInventory(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, maturity)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticInventory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **kotlin.String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **kotlin.String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **kotlin.String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **kotlin.String**| Comma-separated platform ids. | [optional]
 **category** | **kotlin.String**| Canonical main-category key. | [optional]
 **brand** | **kotlin.String**| Brand name. | [optional]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **maturity** | **kotlin.Int**| Days an item has to sell within to count as sold in the cohort. Default 30. | [optional] [enum: 30, 60, 90]

### Return type

**GetAnalyticInventoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticItem"></a>
# **getAnalyticItem**
> GetAnalyticItemResponse getAnalyticItem(page, limit, sortBy, sortOrder)

Per-item P&amp;L for sold inventory.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val sortBy : kotlin.String = sortBy_example // kotlin.String | 
val sortOrder : kotlin.String = sortOrder_example // kotlin.String | 
try {
    val result : GetAnalyticItemResponse = apiInstance.getAnalyticItem(page, limit, sortBy, sortOrder)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticItem")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticItem")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **java.math.BigDecimal**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **sortBy** | **kotlin.String**|  | [optional] [enum: platform, netProfit, costOfGoods, salePrice, detectedAt, itemTitle, daysToSell, margin]
 **sortOrder** | **kotlin.String**|  | [optional] [enum: asc, desc]

### Return type

**GetAnalyticItemResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticItemByListingId"></a>
# **getAnalyticItemByListingId**
> GetAnalyticItemByListingIdResponse getAnalyticItemByListingId(listingId, by, tz)

One listing in depth: channels with views, favorites and offers, the merged timeline, engagement series, price history, comps, money waterfall, days on market, offers, messages, experiments and suggestions.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val listingId : kotlin.String = listingId_example // kotlin.String | A listings.id you own (or an inventory item id with by=inventory).
val by : kotlin.String = by_example // kotlin.String | inventory = the id is an inventory item id; the answer is { redirectListingId }. Default listing.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC.
try {
    val result : GetAnalyticItemByListingIdResponse = apiInstance.getAnalyticItemByListingId(listingId, by, tz)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticItemByListingId")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticItemByListingId")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **listingId** | **kotlin.String**| A listings.id you own (or an inventory item id with by&#x3D;inventory). |
 **by** | **kotlin.String**| inventory &#x3D; the id is an inventory item id; the answer is { redirectListingId }. Default listing. | [optional] [enum: listing, inventory]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. | [optional]

### Return type

**GetAnalyticItemByListingIdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticMarketplace"></a>
# **getAnalyticMarketplace**
> GetAnalyticMarketplaceResponse getAnalyticMarketplace(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, vs, sort, dir)

Every marketplace side by side: net sales and profit, units, ASP, take rate, margin, shipping subsidy, days to sell, sell-through, cancel and return rates, offers and engagement; with vs&#x3D;2-3 platforms, a head-to-head over listings live on all of them.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val range : kotlin.String = range_example // kotlin.String | Reporting window. Default 30d. custom needs from and to.
val from : kotlin.String = from_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val to : kotlin.String = to_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val compare : kotlin.String = compare_example // kotlin.String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
val cmpFrom : kotlin.String = cmpFrom_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val cmpTo : kotlin.String = cmpTo_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val labels : kotlin.String = labels_example // kotlin.String | Comma-separated inventory labels (any of them).
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated platform ids.
val category : kotlin.String = category_example // kotlin.String | Canonical main-category key.
val brand : kotlin.String = brand_example // kotlin.String | Brand name.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
val vs : kotlin.String = vs_example // kotlin.String | Comma-separated 2-3 platform ids for the head-to-head.
val sort : kotlin.String = sort_example // kotlin.String | Default netSales.
val dir : kotlin.String = dir_example // kotlin.String | Default desc.
try {
    val result : GetAnalyticMarketplaceResponse = apiInstance.getAnalyticMarketplace(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, vs, sort, dir)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticMarketplace")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticMarketplace")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **kotlin.String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **kotlin.String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **kotlin.String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **kotlin.String**| Comma-separated platform ids. | [optional]
 **category** | **kotlin.String**| Canonical main-category key. | [optional]
 **brand** | **kotlin.String**| Brand name. | [optional]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **vs** | **kotlin.String**| Comma-separated 2-3 platform ids for the head-to-head. | [optional]
 **sort** | **kotlin.String**| Default netSales. | [optional] [enum: netSales, netProfit, unitsSold, asp, takeRate, marginRate, shippingSubsidy, medianDaysToSell, sellThroughRate, cancelRate, returnRate, offerAcceptRate, avgOfferPctOfAsk, viewsPerListingDay, favoriteRate, platform, activeListings, staleListings]
 **dir** | **kotlin.String**| Default desc. | [optional] [enum: asc, desc]

### Return type

**GetAnalyticMarketplaceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticMarketplaceByPlatform"></a>
# **getAnalyticMarketplaceByPlatform**
> GetAnalyticMarketplaceByPlatformResponse getAnalyticMarketplaceByPlatform(platform, range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz)

One marketplace in depth: its row, the money series, fee breakdown, days-to-sell and price-realization histograms, categories, top items, at-risk listings, a day-by-hour sales heatmap and offer stats.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val platform : kotlin.String = platform_example // kotlin.String | A platform id, e.g. ebay, poshmark.
val range : kotlin.String = range_example // kotlin.String | Reporting window. Default 30d. custom needs from and to.
val from : kotlin.String = from_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val to : kotlin.String = to_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val compare : kotlin.String = compare_example // kotlin.String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
val cmpFrom : kotlin.String = cmpFrom_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val cmpTo : kotlin.String = cmpTo_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val labels : kotlin.String = labels_example // kotlin.String | Comma-separated inventory labels (any of them).
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated platform ids.
val category : kotlin.String = category_example // kotlin.String | Canonical main-category key.
val brand : kotlin.String = brand_example // kotlin.String | Brand name.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
try {
    val result : GetAnalyticMarketplaceByPlatformResponse = apiInstance.getAnalyticMarketplaceByPlatform(platform, range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticMarketplaceByPlatform")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticMarketplaceByPlatform")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **kotlin.String**| A platform id, e.g. ebay, poshmark. |
 **range** | **kotlin.String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **kotlin.String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **kotlin.String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **kotlin.String**| Comma-separated platform ids. | [optional]
 **category** | **kotlin.String**| Canonical main-category key. | [optional]
 **brand** | **kotlin.String**| Brand name. | [optional]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]

### Return type

**GetAnalyticMarketplaceByPlatformResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticOffer"></a>
# **getAnalyticOffer**
> GetAnalyticOfferResponse getAnalyticOffer(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, platform)

Offers analytics: offers received and sent, accept rate, average offer vs ask, conversion to a sale, sales and net profit from offers and the discount given, with a series, a split by marketplace, by who answered (you, a workflow, a rule, a detected-event policy, the marketplace) and by discount band, and the band that earns the most per offer.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val range : kotlin.String = range_example // kotlin.String | Reporting window. Default 30d. custom needs from and to.
val from : kotlin.String = from_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val to : kotlin.String = to_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val compare : kotlin.String = compare_example // kotlin.String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
val cmpFrom : kotlin.String = cmpFrom_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val cmpTo : kotlin.String = cmpTo_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val labels : kotlin.String = labels_example // kotlin.String | Comma-separated inventory labels (any of them).
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated platform ids.
val category : kotlin.String = category_example // kotlin.String | Canonical main-category key.
val brand : kotlin.String = brand_example // kotlin.String | Brand name.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
val platform : kotlin.String = platform_example // kotlin.String | Only this marketplace (a platform id, e.g. ebay, poshmark).
try {
    val result : GetAnalyticOfferResponse = apiInstance.getAnalyticOffer(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, platform)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticOffer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticOffer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **kotlin.String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **kotlin.String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **kotlin.String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **kotlin.String**| Comma-separated platform ids. | [optional]
 **category** | **kotlin.String**| Canonical main-category key. | [optional]
 **brand** | **kotlin.String**| Brand name. | [optional]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **platform** | **kotlin.String**| Only this marketplace (a platform id, e.g. ebay, poshmark). | [optional]

### Return type

**GetAnalyticOfferResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticOverview"></a>
# **getAnalyticOverview**
> GetAnalyticOverviewResponse getAnalyticOverview(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, stores)

KPIs with deltas (net sales, net profit, units, ASP, margin, sell-through, median days to sell, active listings, take rate), the trend series, by-marketplace split, top categories, brands and items, sell-through cohort, data health and insights.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val range : kotlin.String = range_example // kotlin.String | Reporting window. Default 30d. custom needs from and to.
val from : kotlin.String = from_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val to : kotlin.String = to_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val compare : kotlin.String = compare_example // kotlin.String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
val cmpFrom : kotlin.String = cmpFrom_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val cmpTo : kotlin.String = cmpTo_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val labels : kotlin.String = labels_example // kotlin.String | Comma-separated inventory labels (any of them).
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated platform ids.
val category : kotlin.String = category_example // kotlin.String | Canonical main-category key.
val brand : kotlin.String = brand_example // kotlin.String | Brand name.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
val stores : kotlin.String = stores_example // kotlin.String | Comma-separated store ids.
try {
    val result : GetAnalyticOverviewResponse = apiInstance.getAnalyticOverview(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, stores)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticOverview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticOverview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **kotlin.String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **kotlin.String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **kotlin.String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **kotlin.String**| Comma-separated platform ids. | [optional]
 **category** | **kotlin.String**| Canonical main-category key. | [optional]
 **brand** | **kotlin.String**| Brand name. | [optional]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **stores** | **kotlin.String**| Comma-separated store ids. | [optional]

### Return type

**GetAnalyticOverviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticPerformance"></a>
# **getAnalyticPerformance**
> GetAnalyticPerformanceResponse getAnalyticPerformance(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, status, q, sort, dir, page, size, minDays)

Per-listing performance: channels, views, favorites, offers and conversations in the period, units sold, net sales and profit, margin, days to sell and a 0-100 health score, paged and sortable.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val range : kotlin.String = range_example // kotlin.String | Reporting window. Default 30d. custom needs from and to.
val from : kotlin.String = from_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val to : kotlin.String = to_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val compare : kotlin.String = compare_example // kotlin.String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
val cmpFrom : kotlin.String = cmpFrom_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val cmpTo : kotlin.String = cmpTo_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val labels : kotlin.String = labels_example // kotlin.String | Comma-separated inventory labels (any of them).
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated platform ids.
val category : kotlin.String = category_example // kotlin.String | Canonical main-category key.
val brand : kotlin.String = brand_example // kotlin.String | Brand name.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
val status : kotlin.String = status_example // kotlin.String | unsold = listed at least minDays with no completed sale.
val q : kotlin.String = q_example // kotlin.String | Title, SKU or brand contains.
val sort : kotlin.String = sort_example // kotlin.String | Default lastActivity.
val dir : kotlin.String = dir_example // kotlin.String | Default desc.
val page : kotlin.Int = 56 // kotlin.Int | 1-indexed page. Default 1.
val size : kotlin.Int = 56 // kotlin.Int | Rows per page. Default 50.
val minDays : kotlin.Int = 56 // kotlin.Int | Minimum days listed (for status=unsold). Default 0.
try {
    val result : GetAnalyticPerformanceResponse = apiInstance.getAnalyticPerformance(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, status, q, sort, dir, page, size, minDays)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticPerformance")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticPerformance")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **kotlin.String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **kotlin.String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **kotlin.String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **kotlin.String**| Comma-separated platform ids. | [optional]
 **category** | **kotlin.String**| Canonical main-category key. | [optional]
 **brand** | **kotlin.String**| Brand name. | [optional]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **status** | **kotlin.String**| unsold &#x3D; listed at least minDays with no completed sale. | [optional] [enum: all, active, sold, unsold, ended]
 **q** | **kotlin.String**| Title, SKU or brand contains. | [optional]
 **sort** | **kotlin.String**| Default lastActivity. | [optional] [enum: lastActivity, title, price, daysListed, views, favorites, offers, unitsSold, netSales, netProfit, margin, daysToSell, health]
 **dir** | **kotlin.String**| Default desc. | [optional] [enum: asc, desc]
 **page** | **kotlin.Int**| 1-indexed page. Default 1. | [optional]
 **size** | **kotlin.Int**| Rows per page. Default 50. | [optional] [enum: 25, 50, 100]
 **minDays** | **kotlin.Int**| Minimum days listed (for status&#x3D;unsold). Default 0. | [optional]

### Return type

**GetAnalyticPerformanceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticProgram"></a>
# **getAnalyticProgram**
> GetAnalyticProgramResponse getAnalyticProgram(program, from, to, by)

One program&#39;s report over a date range (default the last 30 days, at most 366): KPIs, a daily trend and a breakdown table. Money in integer cents.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val program : kotlin.String = program_example // kotlin.String | 
val from : java.time.LocalDate = 2013-10-20 // java.time.LocalDate | First UTC day (YYYY-MM-DD), inclusive.
val to : java.time.LocalDate = 2013-10-20 // java.time.LocalDate | Last UTC day (YYYY-MM-DD), inclusive. Default today.
val by : kotlin.String = by_example // kotlin.String | Breakdown dimension, when the program offers one (worlds: showroom, property, event).
try {
    val result : GetAnalyticProgramResponse = apiInstance.getAnalyticProgram(program, from, to, by)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticProgram")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticProgram")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program** | **kotlin.String**|  | [enum: wholesale, ads, rentals, branding, events, drops, discounts, market, worlds, funding, marketing, live, vault, team, referrals, developer-apps]
 **from** | **java.time.LocalDate**| First UTC day (YYYY-MM-DD), inclusive. | [optional]
 **to** | **java.time.LocalDate**| Last UTC day (YYYY-MM-DD), inclusive. Default today. | [optional]
 **by** | **kotlin.String**| Breakdown dimension, when the program offers one (worlds: showroom, property, event). | [optional]

### Return type

**GetAnalyticProgramResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticSegment"></a>
# **getAnalyticSegment**
> GetAnalyticSegmentResponse getAnalyticSegment(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, dim, sort, dir, minN, q)

Niches along one dimension: listed and active counts, units sold, cohort sell-through, median days to sell, net sales and profit, margin, ROI, ASP and discount from ask; rows under minN are flagged lowSample.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val range : kotlin.String = range_example // kotlin.String | Reporting window. Default 30d. custom needs from and to.
val from : kotlin.String = from_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val to : kotlin.String = to_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val compare : kotlin.String = compare_example // kotlin.String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
val cmpFrom : kotlin.String = cmpFrom_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val cmpTo : kotlin.String = cmpTo_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val labels : kotlin.String = labels_example // kotlin.String | Comma-separated inventory labels (any of them).
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated platform ids.
val category : kotlin.String = category_example // kotlin.String | Canonical main-category key.
val brand : kotlin.String = brand_example // kotlin.String | Brand name.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
val dim : kotlin.String = dim_example // kotlin.String | category = main category; subcategory = main > sub; brand; condition; size; source = where you acquired it (else the vendor of its sourcing-log receipt); department; priceBand = ask in <$10, $10-25, $25-50, $50-100, $100-250, $250+; ageBand = days live at sale or now (<7, 7-30, 30-90, 90+); label = inventory label and tag = listing or item tag (a sale counts under each one it carries); buyer_region = where the sale shipped: US-XX for a US state, US when the state is unknown, else the country code (sales figures and avgShippingCostCents only, no listings or sell-through).
val sort : kotlin.String = sort_example // kotlin.String | Default netSales.
val dir : kotlin.String = dir_example // kotlin.String | Default desc.
val minN : kotlin.Int = 56 // kotlin.Int | Minimum sample for a row to count as a winner or loser. Default 3.
val q : kotlin.String = q_example // kotlin.String | Segment label contains.
try {
    val result : GetAnalyticSegmentResponse = apiInstance.getAnalyticSegment(range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz, dim, sort, dir, minN, q)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticSegment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticSegment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **kotlin.String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **kotlin.String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **kotlin.String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **kotlin.String**| Comma-separated platform ids. | [optional]
 **category** | **kotlin.String**| Canonical main-category key. | [optional]
 **brand** | **kotlin.String**| Brand name. | [optional]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **dim** | **kotlin.String**| category &#x3D; main category; subcategory &#x3D; main &gt; sub; brand; condition; size; source &#x3D; where you acquired it (else the vendor of its sourcing-log receipt); department; priceBand &#x3D; ask in &lt;$10, $10-25, $25-50, $50-100, $100-250, $250+; ageBand &#x3D; days live at sale or now (&lt;7, 7-30, 30-90, 90+); label &#x3D; inventory label and tag &#x3D; listing or item tag (a sale counts under each one it carries); buyer_region &#x3D; where the sale shipped: US-XX for a US state, US when the state is unknown, else the country code (sales figures and avgShippingCostCents only, no listings or sell-through). | [optional] [enum: category, subcategory, brand, condition, size, source, department, priceBand, ageBand, label, tag, buyer_region]
 **sort** | **kotlin.String**| Default netSales. | [optional] [enum: label, listedCount, activeCount, unitsSold, sellThrough, medianDaysToSell, netSales, netProfit, marginRate, margin, roi, asp, share]
 **dir** | **kotlin.String**| Default desc. | [optional] [enum: asc, desc]
 **minN** | **kotlin.Int**| Minimum sample for a row to count as a winner or loser. Default 3. | [optional]
 **q** | **kotlin.String**| Segment label contains. | [optional]

### Return type

**GetAnalyticSegmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticSegmentByKey"></a>
# **getAnalyticSegmentByKey**
> GetAnalyticSegmentByKeyResponse getAnalyticSegmentByKey(dim, key, range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz)

One niche in depth: its row, series, by-marketplace split, days-to-sell histogram, price bands, top items and the 10 oldest unsold listings in it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val dim : kotlin.String = dim_example // kotlin.String | One of category, subcategory, brand, condition, size, source, department, priceBand, ageBand, label, tag, buyer_region. category = main category; subcategory = main > sub; brand; condition; size; source = where you acquired it (else the vendor of its sourcing-log receipt); department; priceBand = ask in <$10, $10-25, $25-50, $50-100, $100-250, $250+; ageBand = days live at sale or now (<7, 7-30, 30-90, 90+); label = inventory label and tag = listing or item tag (a sale counts under each one it carries); buyer_region = where the sale shipped: US-XX for a US state, US when the state is unknown, else the country code (sales figures and avgShippingCostCents only, no listings or sell-through).
val key : kotlin.String = key_example // kotlin.String | The segment key from a segments row (URL-encoded). A key with no data in scope is a 404.
val range : kotlin.String = range_example // kotlin.String | Reporting window. Default 30d. custom needs from and to.
val from : kotlin.String = from_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val to : kotlin.String = to_example // kotlin.String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
val compare : kotlin.String = compare_example // kotlin.String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
val cmpFrom : kotlin.String = cmpFrom_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val cmpTo : kotlin.String = cmpTo_example // kotlin.String | YYYY-MM-DD. Only with compare=custom.
val labels : kotlin.String = labels_example // kotlin.String | Comma-separated inventory labels (any of them).
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated platform ids.
val category : kotlin.String = category_example // kotlin.String | Canonical main-category key.
val brand : kotlin.String = brand_example // kotlin.String | Brand name.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
try {
    val result : GetAnalyticSegmentByKeyResponse = apiInstance.getAnalyticSegmentByKey(dim, key, range, from, to, compare, cmpFrom, cmpTo, labels, platforms, category, brand, tz)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticSegmentByKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticSegmentByKey")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dim** | **kotlin.String**| One of category, subcategory, brand, condition, size, source, department, priceBand, ageBand, label, tag, buyer_region. category &#x3D; main category; subcategory &#x3D; main &gt; sub; brand; condition; size; source &#x3D; where you acquired it (else the vendor of its sourcing-log receipt); department; priceBand &#x3D; ask in &lt;$10, $10-25, $25-50, $50-100, $100-250, $250+; ageBand &#x3D; days live at sale or now (&lt;7, 7-30, 30-90, 90+); label &#x3D; inventory label and tag &#x3D; listing or item tag (a sale counts under each one it carries); buyer_region &#x3D; where the sale shipped: US-XX for a US state, US when the state is unknown, else the country code (sales figures and avgShippingCostCents only, no listings or sell-through). |
 **key** | **kotlin.String**| The segment key from a segments row (URL-encoded). A key with no data in scope is a 404. |
 **range** | **kotlin.String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **kotlin.String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **kotlin.String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **kotlin.String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **kotlin.String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **kotlin.String**| Comma-separated platform ids. | [optional]
 **category** | **kotlin.String**| Canonical main-category key. | [optional]
 **brand** | **kotlin.String**| Brand name. | [optional]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]

### Return type

**GetAnalyticSegmentByKeyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticSummary"></a>
# **getAnalyticSummary**
> GetAnalyticSummaryResponse getAnalyticSummary(days, tz)

Headline KPIs for the last N days (the same numbers as the analytics overview).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val days : kotlin.Int = 56 // kotlin.Int | Calendar days back, today included. Larger values are clamped to 365.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC.
try {
    val result : GetAnalyticSummaryResponse = apiInstance.getAnalyticSummary(days, tz)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticSummary")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticSummary")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **days** | **kotlin.Int**| Calendar days back, today included. Larger values are clamped to 365. | [optional] [default to 30]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. | [optional]

### Return type

**GetAnalyticSummaryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticTimesery"></a>
# **getAnalyticTimesery**
> GetAnalyticTimeseryResponse getAnalyticTimesery(days, tz)

Sales and net sales over the last N days, zero-filled, one row per calendar day.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val days : kotlin.Int = 56 // kotlin.Int | Calendar days back, today included. Larger values are clamped to 365.
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC.
try {
    val result : GetAnalyticTimeseryResponse = apiInstance.getAnalyticTimesery(days, tz)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticTimesery")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticTimesery")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **days** | **kotlin.Int**| Calendar days back, today included. Larger values are clamped to 365. | [optional] [default to 30]
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. | [optional]

### Return type

**GetAnalyticTimeseryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAnalyticToday"></a>
# **getAnalyticToday**
> GetAnalyticTodayResponse getAnalyticToday()

Today&#39;s checklist + 14-day activity streak.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
try {
    val result : GetAnalyticTodayResponse = apiInstance.getAnalyticToday()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#getAnalyticToday")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#getAnalyticToday")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAnalyticTodayResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInsightByPlatform"></a>
# **listInsightByPlatform**
> ListInsightByPlatformResponse listInsightByPlatform(tz)

Platform velocity + margin insight (90-day window): units, net sales, median days to sell, ASP and net after the real marketplace fees.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val tz : kotlin.String = tz_example // kotlin.String | IANA time zone for day boundaries. Default UTC.
try {
    val result : ListInsightByPlatformResponse = apiInstance.listInsightByPlatform(tz)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#listInsightByPlatform")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#listInsightByPlatform")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tz** | **kotlin.String**| IANA time zone for day boundaries. Default UTC. | [optional]

### Return type

**ListInsightByPlatformResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateAnalyticBenchmarkSharing"></a>
# **updateAnalyticBenchmarkSharing**
> GetAnalyticBenchmarkSharingResponse updateAnalyticBenchmarkSharing(updateAnalyticBenchmarkSharingRequest)

Turn sharing your numbers in the anonymous seller benchmarks on or off. Off: your numbers leave every cohort and you see no benchmarks.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val updateAnalyticBenchmarkSharingRequest : UpdateAnalyticBenchmarkSharingRequest =  // UpdateAnalyticBenchmarkSharingRequest | 
try {
    val result : GetAnalyticBenchmarkSharingResponse = apiInstance.updateAnalyticBenchmarkSharing(updateAnalyticBenchmarkSharingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#updateAnalyticBenchmarkSharing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#updateAnalyticBenchmarkSharing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAnalyticBenchmarkSharingRequest** | **UpdateAnalyticBenchmarkSharingRequest**|  |

### Return type

**GetAnalyticBenchmarkSharingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateAnalyticExperiment"></a>
# **updateAnalyticExperiment**
> AnalyticExperimentResponse updateAnalyticExperiment(id, updateAnalyticExperimentRequest)

Rename an experiment or change its hypothesis, notes or planned end.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val id : kotlin.String = id_example // kotlin.String | The experiment id (a uuid; any other id is a 404).
val updateAnalyticExperimentRequest : UpdateAnalyticExperimentRequest =  // UpdateAnalyticExperimentRequest | 
try {
    val result : AnalyticExperimentResponse = apiInstance.updateAnalyticExperiment(id, updateAnalyticExperimentRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#updateAnalyticExperiment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#updateAnalyticExperiment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**| The experiment id (a uuid; any other id is a 404). |
 **updateAnalyticExperimentRequest** | **UpdateAnalyticExperimentRequest**|  |

### Return type

**AnalyticExperimentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateAnalyticGoal"></a>
# **updateAnalyticGoal**
> CreateAnalyticGoalResponse updateAnalyticGoal(id)

Change a goal’s target or start date, pause it (active false) or resume it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = AnalyticsApi()
val id : kotlin.String = id_example // kotlin.String | The goal id (a uuid; any other id is a 404).
try {
    val result : CreateAnalyticGoalResponse = apiInstance.updateAnalyticGoal(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling AnalyticsApi#updateAnalyticGoal")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling AnalyticsApi#updateAnalyticGoal")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**| The goal id (a uuid; any other id is a 404). |

### Return type

**CreateAnalyticGoalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


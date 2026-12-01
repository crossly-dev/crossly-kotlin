# TaxApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createMileage**](TaxApi.md#createMileage) | **POST** /v1/mileage | Create a mileage entry. roundTrip doubles miles (miles is then one way); fromPlaceId/toPlaceId name saved places (miles may be left out when the pair was driven before); repeatWeeklyUntil writes one trip per week up to that date (not past today); sourcingLogRef ties the trip to a sourcing receipt (one trip per receipt, else 409).
[**createMileageFromSourcing**](TaxApi.md#createMileageFromSourcing) | **POST** /v1/mileage/from-sourcing | Suggested round trips for sourcing-log receipts that name a vendor: each with a ready POST /v1/mileage draft (from the home place to the saved place the vendor names) and the trip already logged for it, if any. Writes nothing.
[**createMileagePlace**](TaxApi.md#createMileagePlace) | **POST** /v1/mileage/places | Save a mileage place (name, address, optional lat/lng; isHome makes it the one home).
[**deleteMileage**](TaxApi.md#deleteMileage) | **DELETE** /v1/mileage/{id} | Delete a mileage entry.
[**deleteMileagePlace**](TaxApi.md#deleteMileagePlace) | **DELETE** /v1/mileage/places/{id} | Delete a saved mileage place.
[**getMileagePlace**](TaxApi.md#getMileagePlace) | **GET** /v1/mileage/places/{id} | One saved mileage place.
[**getMileagePlaceRoute**](TaxApi.md#getMileagePlaceRoute) | **GET** /v1/mileage/places/route | The one-way miles of the newest trip logged between two saved places (either direction); legMiles null when never driven.
[**getMileageSummary**](TaxApi.md#getMileageSummary) | **GET** /v1/mileage/summary | Annual mileage totals + IRS deduction. Each trip is priced at the IRS rate on its own date (2026 has two rates, listed in &#x60;rates&#x60;); &#x60;ratePerMile&#x60; is the January rate.
[**getTaxSalesTax**](TaxApi.md#getTaxSalesTax) | **GET** /v1/tax/sales-tax | Crossly marketplace sales Crossly did not collect sales tax on, by jurisdiction.
[**getTaxScheduleC**](TaxApi.md#getTaxScheduleC) | **GET** /v1/tax/schedule-c | Schedule C JSON for a tax year (default the current year), from the same P&amp;L as GET /v1/books: line 1 gross receipts before refunds, line 2 refunds, COGS in Part III, completed sales only. GET /v1/books has the full P&amp;L by period.
[**listMileage**](TaxApi.md#listMileage) | **GET** /v1/mileage | List mileage entries, newest trip first, paged (limit up to 500). Narrow by year and/or an inclusive from/to date range.
[**listMileagePlaces**](TaxApi.md#listMileagePlaces) | **GET** /v1/mileage/places | List saved mileage places (home first).
[**listTaxCrosslyCollects**](TaxApi.md#listTaxCrosslyCollects) | **GET** /v1/tax/crossly-collects | Where Crossly collects sales tax today (its active Stripe Tax registrations).
[**listTaxSalesTaxNotCollected**](TaxApi.md#listTaxSalesTaxNotCollected) | **GET** /v1/tax/sales-tax/not-collected | The individual Crossly sales Crossly did not collect sales tax on, newest first.
[**updateMileage**](TaxApi.md#updateMileage) | **PATCH** /v1/mileage/{id} | Update a mileage entry. Toggling roundTrip without miles keeps the one-way leg and recomputes the total.
[**updateMileagePlace**](TaxApi.md#updateMileagePlace) | **PATCH** /v1/mileage/places/{id} | Update a saved mileage place.


<a name="createMileage"></a>
# **createMileage**
> CreateMileageResponse createMileage(createMileageRequest)

Create a mileage entry. roundTrip doubles miles (miles is then one way); fromPlaceId/toPlaceId name saved places (miles may be left out when the pair was driven before); repeatWeeklyUntil writes one trip per week up to that date (not past today); sourcingLogRef ties the trip to a sourcing receipt (one trip per receipt, else 409).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val createMileageRequest : CreateMileageRequest =  // CreateMileageRequest | 
try {
    val result : CreateMileageResponse = apiInstance.createMileage(createMileageRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#createMileage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#createMileage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMileageRequest** | **CreateMileageRequest**|  |

### Return type

**CreateMileageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createMileageFromSourcing"></a>
# **createMileageFromSourcing**
> CreateMileageFromSourcingResponse createMileageFromSourcing(createMileageFromSourcingRequest)

Suggested round trips for sourcing-log receipts that name a vendor: each with a ready POST /v1/mileage draft (from the home place to the saved place the vendor names) and the trip already logged for it, if any. Writes nothing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val createMileageFromSourcingRequest : CreateMileageFromSourcingRequest =  // CreateMileageFromSourcingRequest | 
try {
    val result : CreateMileageFromSourcingResponse = apiInstance.createMileageFromSourcing(createMileageFromSourcingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#createMileageFromSourcing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#createMileageFromSourcing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMileageFromSourcingRequest** | **CreateMileageFromSourcingRequest**|  | [optional]

### Return type

**CreateMileageFromSourcingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createMileagePlace"></a>
# **createMileagePlace**
> ListMileagePlacesItem createMileagePlace(createMileagePlaceRequest)

Save a mileage place (name, address, optional lat/lng; isHome makes it the one home).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val createMileagePlaceRequest : CreateMileagePlaceRequest =  // CreateMileagePlaceRequest | 
try {
    val result : ListMileagePlacesItem = apiInstance.createMileagePlace(createMileagePlaceRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#createMileagePlace")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#createMileagePlace")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMileagePlaceRequest** | **CreateMileagePlaceRequest**|  |

### Return type

**ListMileagePlacesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteMileage"></a>
# **deleteMileage**
> OkResponse deleteMileage(id)

Delete a mileage entry.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteMileage(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#deleteMileage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#deleteMileage")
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

<a name="deleteMileagePlace"></a>
# **deleteMileagePlace**
> OkResponse deleteMileagePlace(id)

Delete a saved mileage place.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteMileagePlace(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#deleteMileagePlace")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#deleteMileagePlace")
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

<a name="getMileagePlace"></a>
# **getMileagePlace**
> ListMileagePlacesItem getMileagePlace(id)

One saved mileage place.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListMileagePlacesItem = apiInstance.getMileagePlace(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#getMileagePlace")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#getMileagePlace")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListMileagePlacesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getMileagePlaceRoute"></a>
# **getMileagePlaceRoute**
> GetMileagePlaceRouteResponse getMileagePlaceRoute(fromPlaceId, toPlaceId)

The one-way miles of the newest trip logged between two saved places (either direction); legMiles null when never driven.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val fromPlaceId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val toPlaceId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetMileagePlaceRouteResponse = apiInstance.getMileagePlaceRoute(fromPlaceId, toPlaceId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#getMileagePlaceRoute")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#getMileagePlaceRoute")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **fromPlaceId** | **java.util.UUID**|  |
 **toPlaceId** | **java.util.UUID**|  |

### Return type

**GetMileagePlaceRouteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getMileageSummary"></a>
# **getMileageSummary**
> GetMileageSummaryResponse getMileageSummary(year)

Annual mileage totals + IRS deduction. Each trip is priced at the IRS rate on its own date (2026 has two rates, listed in &#x60;rates&#x60;); &#x60;ratePerMile&#x60; is the January rate.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val year : kotlin.Int = 56 // kotlin.Int | Calendar tax year. Default the current year.
try {
    val result : GetMileageSummaryResponse = apiInstance.getMileageSummary(year)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#getMileageSummary")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#getMileageSummary")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **kotlin.Int**| Calendar tax year. Default the current year. | [optional]

### Return type

**GetMileageSummaryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getTaxSalesTax"></a>
# **getTaxSalesTax**
> GetTaxSalesTaxResponse getTaxSalesTax(from, to)

Crossly marketplace sales Crossly did not collect sales tax on, by jurisdiction.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val from : kotlin.String = from_example // kotlin.String | YYYY-MM-DD, inclusive. Default 1 January this year.
val to : kotlin.String = to_example // kotlin.String | YYYY-MM-DD, inclusive. Default now.
try {
    val result : GetTaxSalesTaxResponse = apiInstance.getTaxSalesTax(from, to)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#getTaxSalesTax")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#getTaxSalesTax")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **kotlin.String**| YYYY-MM-DD, inclusive. Default 1 January this year. | [optional]
 **to** | **kotlin.String**| YYYY-MM-DD, inclusive. Default now. | [optional]

### Return type

**GetTaxSalesTaxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getTaxScheduleC"></a>
# **getTaxScheduleC**
> GetTaxScheduleCResponse getTaxScheduleC(year)

Schedule C JSON for a tax year (default the current year), from the same P&amp;L as GET /v1/books: line 1 gross receipts before refunds, line 2 refunds, COGS in Part III, completed sales only. GET /v1/books has the full P&amp;L by period.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val year : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : GetTaxScheduleCResponse = apiInstance.getTaxScheduleC(year)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#getTaxScheduleC")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#getTaxScheduleC")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **java.math.BigDecimal**|  | [optional]

### Return type

**GetTaxScheduleCResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listMileage"></a>
# **listMileage**
> ListMileageResponse listMileage(year, from, to, page, limit)

List mileage entries, newest trip first, paged (limit up to 500). Narrow by year and/or an inclusive from/to date range.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val year : kotlin.Int = 56 // kotlin.Int | Only trips dated in this calendar year.
val from : kotlin.String = from_example // kotlin.String | YYYY-MM-DD, inclusive. Only trips on or after this date. Combines with year.
val to : kotlin.String = to_example // kotlin.String | YYYY-MM-DD, inclusive. Only trips on or before this date; from <= to.
val page : kotlin.Int = 56 // kotlin.Int | 1-indexed page. Default 1.
val limit : kotlin.Int = 56 // kotlin.Int | Rows per page, default 100, clamped to 500.
try {
    val result : ListMileageResponse = apiInstance.listMileage(year, from, to, page, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#listMileage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#listMileage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **kotlin.Int**| Only trips dated in this calendar year. | [optional]
 **from** | **kotlin.String**| YYYY-MM-DD, inclusive. Only trips on or after this date. Combines with year. | [optional]
 **to** | **kotlin.String**| YYYY-MM-DD, inclusive. Only trips on or before this date; from &lt;&#x3D; to. | [optional]
 **page** | **kotlin.Int**| 1-indexed page. Default 1. | [optional]
 **limit** | **kotlin.Int**| Rows per page, default 100, clamped to 500. | [optional]

### Return type

**ListMileageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listMileagePlaces"></a>
# **listMileagePlaces**
> ListMileagePlacesResponse listMileagePlaces()

List saved mileage places (home first).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
try {
    val result : ListMileagePlacesResponse = apiInstance.listMileagePlaces()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#listMileagePlaces")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#listMileagePlaces")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListMileagePlacesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listTaxCrosslyCollects"></a>
# **listTaxCrosslyCollects**
> ListTaxCrosslyCollectsResponse listTaxCrosslyCollects()

Where Crossly collects sales tax today (its active Stripe Tax registrations).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
try {
    val result : ListTaxCrosslyCollectsResponse = apiInstance.listTaxCrosslyCollects()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#listTaxCrosslyCollects")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#listTaxCrosslyCollects")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListTaxCrosslyCollectsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listTaxSalesTaxNotCollected"></a>
# **listTaxSalesTaxNotCollected**
> ListTaxSalesTaxNotCollectedResponse listTaxSalesTaxNotCollected(from, to, page, limit)

The individual Crossly sales Crossly did not collect sales tax on, newest first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val from : kotlin.String = from_example // kotlin.String | 
val to : kotlin.String = to_example // kotlin.String | 
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListTaxSalesTaxNotCollectedResponse = apiInstance.listTaxSalesTaxNotCollected(from, to, page, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#listTaxSalesTaxNotCollected")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#listTaxSalesTaxNotCollected")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **kotlin.String**|  | [optional]
 **to** | **kotlin.String**|  | [optional]
 **page** | **kotlin.Int**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**ListTaxSalesTaxNotCollectedResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateMileage"></a>
# **updateMileage**
> UpdateMileageResponse updateMileage(id, updateMileageRequest)

Update a mileage entry. Toggling roundTrip without miles keeps the one-way leg and recomputes the total.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateMileageRequest : UpdateMileageRequest =  // UpdateMileageRequest | 
try {
    val result : UpdateMileageResponse = apiInstance.updateMileage(id, updateMileageRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#updateMileage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#updateMileage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateMileageRequest** | **UpdateMileageRequest**|  |

### Return type

**UpdateMileageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateMileagePlace"></a>
# **updateMileagePlace**
> ListMileagePlacesItem updateMileagePlace(id, updateMileagePlaceRequest)

Update a saved mileage place.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = TaxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateMileagePlaceRequest : UpdateMileagePlaceRequest =  // UpdateMileagePlaceRequest | 
try {
    val result : ListMileagePlacesItem = apiInstance.updateMileagePlace(id, updateMileagePlaceRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling TaxApi#updateMileagePlace")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling TaxApi#updateMileagePlace")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateMileagePlaceRequest** | **UpdateMileagePlaceRequest**|  |

### Return type

**ListMileagePlacesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


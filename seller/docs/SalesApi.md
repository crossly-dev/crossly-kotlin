# SalesApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createSaleBulkDelete**](SalesApi.md#createSaleBulkDelete) | **POST** /v1/sales/bulk-delete | Bulk soft-delete sales rows.
[**listSales**](SalesApi.md#listSales) | **GET** /v1/sales | List sales (each unique sale event).


<a name="createSaleBulkDelete"></a>
# **createSaleBulkDelete**
> CreateSaleBulkDeleteResponse createSaleBulkDelete(createSaleBulkDeleteRequest)

Bulk soft-delete sales rows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SalesApi()
val createSaleBulkDeleteRequest : CreateSaleBulkDeleteRequest =  // CreateSaleBulkDeleteRequest | 
try {
    val result : CreateSaleBulkDeleteResponse = apiInstance.createSaleBulkDelete(createSaleBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SalesApi#createSaleBulkDelete")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SalesApi#createSaleBulkDelete")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  |

### Return type

**CreateSaleBulkDeleteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="listSales"></a>
# **listSales**
> ListSalesResponse listSales(page, limit, clientReferenceId)

List sales (each unique sale event).

Each sale carries &#x60;clientReferenceId&#x60;: YOUR id for the listing that sold, as you set it on POST or PATCH /v1/listings (null when you gave none; another app’s id is never shown). Filter with ?clientReferenceId&#x3D;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SalesApi()
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
val clientReferenceId : kotlin.String = clientReferenceId_example // kotlin.String | Only rows whose listing carries this clientReferenceId of yours (your own item id, set on POST or PATCH /v1/listings).
try {
    val result : ListSalesResponse = apiInstance.listSales(page, limit, clientReferenceId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling SalesApi#listSales")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling SalesApi#listSales")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **kotlin.Int**|  | [optional] [default to 1]
 **limit** | **kotlin.Int**|  | [optional] [default to 25]
 **clientReferenceId** | **kotlin.String**| Only rows whose listing carries this clientReferenceId of yours (your own item id, set on POST or PATCH /v1/listings). | [optional]

### Return type

**ListSalesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


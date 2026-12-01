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
> ListSalesResponse listSales(page, limit)

List sales (each unique sale event).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = SalesApi()
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListSalesResponse = apiInstance.listSales(page, limit)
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

### Return type

**ListSalesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


# PriceHistoryApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createPriceList**](PriceHistoryApi.md#createPriceList) | **POST** /v1/price-lists | Create a watch list (a named group of your watches).
[**createPriceListImport**](PriceHistoryApi.md#createPriceListImport) | **POST** /v1/price-lists/import | Watch many items at once from pasted barcodes, product keys or store links (up to 100).
[**createPriceListWatch**](PriceHistoryApi.md#createPriceListWatch) | **POST** /v1/price-lists/{id}/watches | Put watches in a list.
[**createPriceMatch**](PriceHistoryApi.md#createPriceMatch) | **POST** /v1/price-matches/{id} | Answer a \&quot;same item?\&quot; suggestion: confirm merges the two products&#39; histories, reject drops it.
[**createPriceWatch**](PriceHistoryApi.md#createPriceWatch) | **POST** /v1/price-watches | Watch an item: track its price and optionally set a target price and a note.
[**createPriceWatchRule**](PriceHistoryApi.md#createPriceWatchRule) | **POST** /v1/price-watches/{id}/rules | Add an alert rule to a watch (price at or below / above, % drop, back in stock, out of stock, profit).
[**deletePriceAlertRule**](PriceHistoryApi.md#deletePriceAlertRule) | **DELETE** /v1/price-alert-rules/{ruleId} | Delete an alert rule.
[**deletePriceList**](PriceHistoryApi.md#deletePriceList) | **DELETE** /v1/price-lists/{id} | Delete a watch list (its watches stay watched).
[**deletePriceListWatch**](PriceHistoryApi.md#deletePriceListWatch) | **DELETE** /v1/price-lists/{id}/watches/{watchId} | Take a watch out of a list.
[**deletePriceWatch**](PriceHistoryApi.md#deletePriceWatch) | **DELETE** /v1/price-watches/{id} | Stop watching an item. Its alert rules go with it; the price history itself stays.
[**getPriceCompare**](PriceHistoryApi.md#getPriceCompare) | **GET** /v1/price-compare | Compare up to 4 products: best-retail series on one shared day axis plus current / lowest / average.
[**getPriceHistory**](PriceHistoryApi.md#getPriceHistory) | **GET** /v1/price-history | Price history of one item: retail, resale asking and resale sold series with stats.
[**getPriceHistoryBrand**](PriceHistoryApi.md#getPriceHistoryBrand) | **GET** /v1/price-history/brands/{key} | One brand: products with current price, price distribution, stores, rating, product-count trend.
[**getPriceHistoryCategory**](PriceHistoryApi.md#getPriceHistoryCategory) | **GET** /v1/price-history/categories | The category tree per store, with the ranked lists (bestsellers, new_releases, movers) seen per node.
[**getPriceHistoryCategoryByKey**](PriceHistoryApi.md#getPriceHistoryCategoryByKey) | **GET** /v1/price-history/categories/{source}/{key} | Latest best-sellers / new-releases / movers snapshot of a category, with position changes.
[**getPriceHistoryCategoryRank**](PriceHistoryApi.md#getPriceHistoryCategoryRank) | **GET** /v1/price-history/category-ranks | A product&#39;s position history in every best-seller / new-release / movers list it appeared in.
[**getPriceHistoryDepth**](PriceHistoryApi.md#getPriceHistoryDepth) | **GET** /v1/price-history/depth | Typed price series, metric series and Keepa-style stats for one product.
[**getPriceHistoryFact**](PriceHistoryApi.md#getPriceHistoryFact) | **GET** /v1/price-history/facts | Canonical product facts merged across stores, with the source of each field.
[**getPriceHistoryFactLookup**](PriceHistoryApi.md#getPriceHistoryFactLookup) | **GET** /v1/price-history/facts/lookup | A listing-ready draft for a barcode, brand + MPN or store product link.
[**getPriceHistoryOffer**](PriceHistoryApi.md#getPriceHistoryOffer) | **GET** /v1/price-history/offers | Current offers for a product: sellers by condition and fulfilment, buy box flagged.
[**getPriceHistorySeller**](PriceHistoryApi.md#getPriceHistorySeller) | **GET** /v1/price-history/sellers/{source}/{key} | A public marketplace seller: name, rating and how many products it offers.
[**getPriceHistorySellerStorefront**](PriceHistoryApi.md#getPriceHistorySellerStorefront) | **GET** /v1/price-history/sellers/{source}/{key}/storefront | A seller storefront: latest catalog snapshot, product-count and rating history.
[**getPriceListExport**](PriceHistoryApi.md#getPriceListExport) | **GET** /v1/price-lists/export | Export your watchlist as CSV: current price, target, 30-day low and more per watch.
[**getPriceListExportDepth**](PriceHistoryApi.md#getPriceListExportDepth) | **GET** /v1/price-lists/export-depth | Export the depth data of your watched products as CSV or NDJSON.
[**listPriceDeals**](PriceHistoryApi.md#listPriceDeals) | **GET** /v1/price-deals | Deals feed: products whose retail price just dropped against the prior window average.
[**listPriceHistoryBrands**](PriceHistoryApi.md#listPriceHistoryBrands) | **GET** /v1/price-history/brands | Search and rank brands seen on store list pages.
[**listPriceHistorySellerProducts**](PriceHistoryApi.md#listPriceHistorySellerProducts) | **GET** /v1/price-history/sellers/{source}/{key}/products | Where a seller offers products: current price, first and last seen. Paged.
[**listPriceLists**](PriceHistoryApi.md#listPriceLists) | **GET** /v1/price-lists | Your price watch lists (up to 20) with the ids of the watches in each.
[**listPriceMatches**](PriceHistoryApi.md#listPriceMatches) | **GET** /v1/price-matches | Open \&quot;is this the same item?\&quot; suggestions for products on your watchlist, awaiting your decision.
[**listPriceProducts**](PriceHistoryApi.md#listPriceProducts) | **GET** /v1/price-products | Product finder: search the shared price catalog by title, brand, model or barcode.
[**listPriceStoreFields**](PriceHistoryApi.md#listPriceStoreFields) | **GET** /v1/price-store-fields | Price field catalog: what is tracked per store.
[**listPriceWatchRules**](PriceHistoryApi.md#listPriceWatchRules) | **GET** /v1/price-watches/{id}/rules | The alert rules on one of your price watches (up to 5 per watch).
[**listPriceWatches**](PriceHistoryApi.md#listPriceWatches) | **GET** /v1/price-watches | Your price watchlist (up to 200 items) with the current price, 30-day average, lows and rule count.
[**updatePriceAlertRule**](PriceHistoryApi.md#updatePriceAlertRule) | **PATCH** /v1/price-alert-rules/{ruleId} | Change an alert rule, or switch it off with &#x60;active: false&#x60;. The whole rule is re-validated.
[**updatePriceList**](PriceHistoryApi.md#updatePriceList) | **PATCH** /v1/price-lists/{id} | Rename a watch list.
[**updatePriceWatch**](PriceHistoryApi.md#updatePriceWatch) | **PATCH** /v1/price-watches/{id} | Change a watch&#39;s target price and/or note (null clears one).


<a name="createPriceList"></a>
# **createPriceList**
> ListPriceListsItem createPriceList(createPriceListRequest)

Create a watch list (a named group of your watches).

&#x60;name&#x60; is 1 to 60 characters, unique per account ignoring case. 409 past 20 lists.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val createPriceListRequest : CreatePriceListRequest =  // CreatePriceListRequest | 
try {
    val result : ListPriceListsItem = apiInstance.createPriceList(createPriceListRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#createPriceList")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#createPriceList")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPriceListRequest** | **CreatePriceListRequest**|  |

### Return type

**ListPriceListsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPriceListImport"></a>
# **createPriceListImport**
> CreatePriceListImportResponse createPriceListImport(createPriceListImportRequest)

Watch many items at once from pasted barcodes, product keys or store links (up to 100).

Pass &#x60;text&#x60; (entries separated by whitespace, commas or semicolons) or &#x60;lines&#x60;. Each entry is a barcode, a &#x60;gtin:&#x60; / &#x60;mpn:&#x60; key or an https store product link. The reply has one result per entry (&#x60;added&#x60;, &#x60;exists&#x60;, &#x60;not_found&#x60;, &#x60;invalid&#x60;, &#x60;limit&#x60;, &#x60;error&#x60;); one bad entry never fails the rest. A link or barcode Crossly has never seen is &#x60;not_found&#x60;. &#x60;listId&#x60; also puts the watches in one of your lists; &#x60;targetPriceCents&#x60; (integer cents) sets the alert price on every entry.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val createPriceListImportRequest : CreatePriceListImportRequest =  // CreatePriceListImportRequest | 
try {
    val result : CreatePriceListImportResponse = apiInstance.createPriceListImport(createPriceListImportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#createPriceListImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#createPriceListImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPriceListImportRequest** | **CreatePriceListImportRequest**|  |

### Return type

**CreatePriceListImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPriceListWatch"></a>
# **createPriceListWatch**
> CreatePriceListWatchResponse createPriceListWatch(id, createPriceListWatchRequest)

Put watches in a list.

&#x60;watchIds&#x60; are your watch ids (1 to 200). Ids that are not yours are skipped; &#x60;added&#x60; counts the new ones.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createPriceListWatchRequest : CreatePriceListWatchRequest =  // CreatePriceListWatchRequest | 
try {
    val result : CreatePriceListWatchResponse = apiInstance.createPriceListWatch(id, createPriceListWatchRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#createPriceListWatch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#createPriceListWatch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createPriceListWatchRequest** | **CreatePriceListWatchRequest**|  |

### Return type

**CreatePriceListWatchResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPriceMatch"></a>
# **createPriceMatch**
> OkResponse createPriceMatch(id, createPriceMatchRequest)

Answer a \&quot;same item?\&quot; suggestion: confirm merges the two products&#39; histories, reject drops it.

Body &#x60;{ decision: \&quot;confirm\&quot; | \&quot;reject\&quot; }&#x60;. A suggestion already answered is a 409.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createPriceMatchRequest : CreatePriceMatchRequest =  // CreatePriceMatchRequest | 
try {
    val result : OkResponse = apiInstance.createPriceMatch(id, createPriceMatchRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#createPriceMatch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#createPriceMatch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createPriceMatchRequest** | **CreatePriceMatchRequest**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPriceWatch"></a>
# **createPriceWatch**
> CreatePriceWatchResponse createPriceWatch(createPriceWatchRequest)

Watch an item: track its price and optionally set a target price and a note.

Name the item by &#x60;key&#x60; or &#x60;productId&#x60; (Crossly must have seen it: an unknown item is a 404). Watching an item you already watch updates its target and note (&#x60;created: false&#x60;). &#x60;targetPriceCents&#x60; is an integer in cents (null clears it). 409 past 200 watches.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val createPriceWatchRequest : CreatePriceWatchRequest =  // CreatePriceWatchRequest | 
try {
    val result : CreatePriceWatchResponse = apiInstance.createPriceWatch(createPriceWatchRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#createPriceWatch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#createPriceWatch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPriceWatchRequest** | **CreatePriceWatchRequest**|  |

### Return type

**CreatePriceWatchResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPriceWatchRule"></a>
# **createPriceWatchRule**
> ListPriceWatchRulesItem createPriceWatchRule(id)

Add an alert rule to a watch (price at or below / above, % drop, back in stock, out of stock, profit).

Body: &#x60;kind&#x60; plus its threshold: &#x60;thresholdCents&#x60; (integer cents) for the price and profit kinds, &#x60;thresholdPct&#x60; (a fraction, 0.02 to 0.9) for drop_pct. Optional &#x60;series&#x60; (retail, resale_active, resale_sold), &#x60;platform&#x60;, &#x60;rearmMinutes&#x60; (60 to 43200; 0 fires once). 409 past 5 rules per watch or 500 per account.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListPriceWatchRulesItem = apiInstance.createPriceWatchRule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#createPriceWatchRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#createPriceWatchRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListPriceWatchRulesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deletePriceAlertRule"></a>
# **deletePriceAlertRule**
> OkResponse deletePriceAlertRule(ruleId)

Delete an alert rule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val ruleId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deletePriceAlertRule(ruleId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#deletePriceAlertRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#deletePriceAlertRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ruleId** | **java.util.UUID**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deletePriceList"></a>
# **deletePriceList**
> OkResponse deletePriceList(id)

Delete a watch list (its watches stay watched).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deletePriceList(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#deletePriceList")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#deletePriceList")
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

<a name="deletePriceListWatch"></a>
# **deletePriceListWatch**
> OkResponse deletePriceListWatch(id, watchId)

Take a watch out of a list.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val watchId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deletePriceListWatch(id, watchId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#deletePriceListWatch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#deletePriceListWatch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **watchId** | **java.util.UUID**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deletePriceWatch"></a>
# **deletePriceWatch**
> OkResponse deletePriceWatch(id)

Stop watching an item. Its alert rules go with it; the price history itself stays.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deletePriceWatch(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#deletePriceWatch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#deletePriceWatch")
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

<a name="getPriceCompare"></a>
# **getPriceCompare**
> GetPriceCompareResponse getPriceCompare(ids, days)

Compare up to 4 products: best-retail series on one shared day axis plus current / lowest / average.

&#x60;ids&#x60; is a comma list of 1 to 4 product ids. &#x60;days&#x60; is 7 to 1095 (default 90). Each product has &#x60;values&#x60;, aligned with the reply &#x60;days&#x60; (null before its first read, then carried forward). Unknown product &#x3D; 404. Integer cents.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val ids : kotlin.String = ids_example // kotlin.String | Comma list of product uuids, at most 4.
val days : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : GetPriceCompareResponse = apiInstance.getPriceCompare(ids, days)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceCompare")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceCompare")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ids** | **kotlin.String**| Comma list of product uuids, at most 4. |
 **days** | **kotlin.Int**|  | [optional]

### Return type

**GetPriceCompareResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistory"></a>
# **getPriceHistory**
> GetPriceHistoryResponse getPriceHistory(key, productId, days, variant, condition, include, hintTitle, hintBrand)

Price history of one item: retail, resale asking and resale sold series with stats.

Name the item by &#x60;key&#x60; (a Crossly product key such as &#x60;gtin:00012345678905&#x60;) or by &#x60;productId&#x60;. 404 when Crossly has never seen it. Every price is an integer in cents. &#x60;days&#x60; is 7, 30, 90, 180, 365, 730 or 1095 &#x3D; all history (default 90). &#x60;variant&#x60; and &#x60;condition&#x60; (new, open_box, refurb, used, graded, unknown) narrow the series: new, used and graded never share a line. &#x60;include&#x60; is a comma list of sources, insights, reseller, signals, ownSold; an unknown token is a 400. &#x60;ownSold&#x60; is your OWN eBay sold rows from your own browser read (private to you; gtin keys only).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val key : kotlin.String = key_example // kotlin.String | 
val productId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val days : kotlin.Int = 56 // kotlin.Int | 7, 30, 90, 180, 365, 730 or 1095 (all history). Default 90.
val variant : kotlin.String = variant_example // kotlin.String | 
val condition : kotlin.String = condition_example // kotlin.String | new, open_box, refurb, used, graded or unknown.
val include : kotlin.String = include_example // kotlin.String | Comma list: sources,insights,reseller,signals,ownSold.
val hintTitle : kotlin.String = hintTitle_example // kotlin.String | The extension's title/brand FALLBACK: only honoured when `key` resolves to no product and no `productId` is given. Identifier tokens are extracted from the title (never a title comparison) to find the product.
val hintBrand : kotlin.String = hintBrand_example // kotlin.String | 
try {
    val result : GetPriceHistoryResponse = apiInstance.getPriceHistory(key, productId, days, variant, condition, include, hintTitle, hintBrand)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **kotlin.String**|  | [optional]
 **productId** | **java.util.UUID**|  | [optional]
 **days** | **kotlin.Int**| 7, 30, 90, 180, 365, 730 or 1095 (all history). Default 90. | [optional]
 **variant** | **kotlin.String**|  | [optional]
 **condition** | **kotlin.String**| new, open_box, refurb, used, graded or unknown. | [optional]
 **include** | **kotlin.String**| Comma list: sources,insights,reseller,signals,ownSold. | [optional]
 **hintTitle** | **kotlin.String**| The extension&#39;s title/brand FALLBACK: only honoured when &#x60;key&#x60; resolves to no product and no &#x60;productId&#x60; is given. Identifier tokens are extracted from the title (never a title comparison) to find the product. | [optional]
 **hintBrand** | **kotlin.String**|  | [optional]

### Return type

**GetPriceHistoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistoryBrand"></a>
# **getPriceHistoryBrand**
> GetPriceHistoryBrandResponse getPriceHistoryBrand(key, source, days, limit)

One brand: products with current price, price distribution, stores, rating, product-count trend.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val key : kotlin.String = key_example // kotlin.String | Brand key from the brands list (brandKey).
val source : kotlin.String = source_example // kotlin.String | Marketplace id, e.g. amazon or walmart.
val days : kotlin.Int = 56 // kotlin.Int | Window in days. Default 90 (list-page rows are kept 90 days).
val limit : kotlin.Int = 56 // kotlin.Int | Products returned. Default 30.
try {
    val result : GetPriceHistoryBrandResponse = apiInstance.getPriceHistoryBrand(key, source, days, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistoryBrand")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistoryBrand")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **kotlin.String**| Brand key from the brands list (brandKey). |
 **source** | **kotlin.String**| Marketplace id, e.g. amazon or walmart. | [optional]
 **days** | **kotlin.Int**| Window in days. Default 90 (list-page rows are kept 90 days). | [optional] [enum: 30, 90, 180, 365]
 **limit** | **kotlin.Int**| Products returned. Default 30. | [optional]

### Return type

**GetPriceHistoryBrandResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistoryCategory"></a>
# **getPriceHistoryCategory**
> GetPriceHistoryCategoryResponse getPriceHistoryCategory(source)

The category tree per store, with the ranked lists (bestsellers, new_releases, movers) seen per node.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val source : kotlin.String = source_example // kotlin.String | Marketplace id, e.g. amazon or walmart.
try {
    val result : GetPriceHistoryCategoryResponse = apiInstance.getPriceHistoryCategory(source)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistoryCategory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistoryCategory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **source** | **kotlin.String**| Marketplace id, e.g. amazon or walmart. | [optional]

### Return type

**GetPriceHistoryCategoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistoryCategoryByKey"></a>
# **getPriceHistoryCategoryByKey**
> GetPriceHistoryCategoryByKeyResponse getPriceHistoryCategoryByKey(source, key, kind)

Latest best-sellers / new-releases / movers snapshot of a category, with position changes.

Each row carries previousPosition and change (positive &#x3D; climbed) against the previous snapshot, a streak of snapshots held, plus &#x60;dropped&#x60; rows and a summary (new entries, climbed, fell, biggest moves) and price stats (cents).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val source : kotlin.String = source_example // kotlin.String | Marketplace id, e.g. amazon or walmart.
val key : kotlin.String = key_example // kotlin.String | Category key (categoryKey).
val kind : kotlin.String = kind_example // kotlin.String | Which ranked list. Default bestsellers.
try {
    val result : GetPriceHistoryCategoryByKeyResponse = apiInstance.getPriceHistoryCategoryByKey(source, key, kind)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistoryCategoryByKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistoryCategoryByKey")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **source** | **kotlin.String**| Marketplace id, e.g. amazon or walmart. |
 **key** | **kotlin.String**| Category key (categoryKey). |
 **kind** | **kotlin.String**| Which ranked list. Default bestsellers. | [optional] [enum: bestsellers, new_releases, movers, most_wished]

### Return type

**GetPriceHistoryCategoryByKeyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistoryCategoryRank"></a>
# **getPriceHistoryCategoryRank**
> GetPriceHistoryCategoryRankResponse getPriceHistoryCategoryRank(productId, days)

A product&#39;s position history in every best-seller / new-release / movers list it appeared in.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val productId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | Crossly price product id.
val days : kotlin.Int = 56 // kotlin.Int | Window in days. Default 90 (list-page rows are kept 90 days).
try {
    val result : GetPriceHistoryCategoryRankResponse = apiInstance.getPriceHistoryCategoryRank(productId, days)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistoryCategoryRank")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistoryCategoryRank")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **productId** | **java.util.UUID**| Crossly price product id. |
 **days** | **kotlin.Int**| Window in days. Default 90 (list-page rows are kept 90 days). | [optional] [enum: 30, 90, 180, 365]

### Return type

**GetPriceHistoryCategoryRankResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistoryDepth"></a>
# **getPriceHistoryDepth**
> GetPriceHistoryDepthResponse getPriceHistoryDepth(productId, days)

Typed price series, metric series and Keepa-style stats for one product.

typed &#x3D; one series per price type (amazon, new_3p, new_fba, buybox, used grades...) per source, points are change-only (priceCents integer cents). metrics &#x3D; sales rank (per category), rating x10, review and offer counts, coupon, deal flag. stats &#x3D; lowest / highest / time-weighted average per type, estimated monthly sales from sales-rank improvements (a heuristic), out-of-stock percent, offer-count and rating trend. Unknown product &#x3D; 404.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val productId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | Crossly price product id (from price-products / price-deals).
val days : kotlin.Int = 56 // kotlin.Int | Window in days (1095 = all). Default 90.
try {
    val result : GetPriceHistoryDepthResponse = apiInstance.getPriceHistoryDepth(productId, days)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistoryDepth")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistoryDepth")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **productId** | **java.util.UUID**| Crossly price product id (from price-products / price-deals). |
 **days** | **kotlin.Int**| Window in days (1095 &#x3D; all). Default 90. | [optional] [enum: 7, 30, 90, 180, 365, 730, 1095]

### Return type

**GetPriceHistoryDepthResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistoryFact"></a>
# **getPriceHistoryFact**
> GetPriceHistoryFactResponse getPriceHistoryFact(productId)

Canonical product facts merged across stores, with the source of each field.

brand, gtins, mpn, category path, images, bullets, description, rating, dimensions and store extras. Each field has &#x60;value&#x60;, &#x60;source&#x60; (the most recently updated non-empty one) and &#x60;alternatives&#x60; (other stores that differ).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val productId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | Crossly price product id (from price-products / price-deals).
try {
    val result : GetPriceHistoryFactResponse = apiInstance.getPriceHistoryFact(productId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistoryFact")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistoryFact")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **productId** | **java.util.UUID**| Crossly price product id (from price-products / price-deals). |

### Return type

**GetPriceHistoryFactResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistoryFactLookup"></a>
# **getPriceHistoryFactLookup**
> GetPriceHistoryFactLookupResponse getPriceHistoryFactLookup(gtin, mpn, brand, url)

A listing-ready draft for a barcode, brand + MPN or store product link.

Returns title (&lt;&#x3D; 80 chars), brand, description (bullets then description), https images, category path, weightGrams, dimensionsMm (mm), a condition suggestion, attributes, identifiers and &#x60;provenance&#x60; (the store each field came from). Pass exactly one of &#x60;gtin&#x60;, &#x60;mpn&#x60; (with &#x60;brand&#x60;) or &#x60;url&#x60;. 404 when Crossly has no product data for the item yet; nothing is fetched on the spot.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val gtin : kotlin.String = gtin_example // kotlin.String | UPC / EAN / GTIN barcode (8, 12, 13 or 14 digits).
val mpn : kotlin.String = mpn_example // kotlin.String | Manufacturer part number. Needs `brand`.
val brand : kotlin.String = brand_example // kotlin.String | Brand name, only together with `mpn`.
val url : kotlin.String = url_example // kotlin.String | An https product page link of a supported store.
try {
    val result : GetPriceHistoryFactLookupResponse = apiInstance.getPriceHistoryFactLookup(gtin, mpn, brand, url)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistoryFactLookup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistoryFactLookup")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gtin** | **kotlin.String**| UPC / EAN / GTIN barcode (8, 12, 13 or 14 digits). | [optional]
 **mpn** | **kotlin.String**| Manufacturer part number. Needs &#x60;brand&#x60;. | [optional]
 **brand** | **kotlin.String**| Brand name, only together with &#x60;mpn&#x60;. | [optional]
 **url** | **kotlin.String**| An https product page link of a supported store. | [optional]

### Return type

**GetPriceHistoryFactLookupResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistoryOffer"></a>
# **getPriceHistoryOffer**
> GetPriceHistoryOfferResponse getPriceHistoryOffer(productId, history)

Current offers for a product: sellers by condition and fulfilment, buy box flagged.

Groups are condition then fulfilment (fba, fbm, store, marketplace, pickup), cheapest total first; each offer carries the public seller summary (name, rating). &#x60;history&#x3D;1&#x60; adds each offer&#39;s 90-day price history. Integer cents.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val productId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | Crossly price product id (from price-products / price-deals).
val history : kotlin.Boolean = true // kotlin.Boolean | Include per-offer price history.
try {
    val result : GetPriceHistoryOfferResponse = apiInstance.getPriceHistoryOffer(productId, history)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistoryOffer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistoryOffer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **productId** | **java.util.UUID**| Crossly price product id (from price-products / price-deals). |
 **history** | **kotlin.Boolean**| Include per-offer price history. | [optional]

### Return type

**GetPriceHistoryOfferResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistorySeller"></a>
# **getPriceHistorySeller**
> GetPriceHistorySellerResponse getPriceHistorySeller(source, key)

A public marketplace seller: name, rating and how many products it offers.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val source : kotlin.String = source_example // kotlin.String | Marketplace id, e.g. amazon or walmart.
val key : kotlin.String = key_example // kotlin.String | The seller key from an offer (sellerKey).
try {
    val result : GetPriceHistorySellerResponse = apiInstance.getPriceHistorySeller(source, key)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistorySeller")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistorySeller")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **source** | **kotlin.String**| Marketplace id, e.g. amazon or walmart. |
 **key** | **kotlin.String**| The seller key from an offer (sellerKey). |

### Return type

**GetPriceHistorySellerResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceHistorySellerStorefront"></a>
# **getPriceHistorySellerStorefront**
> GetPriceHistorySellerStorefrontResponse getPriceHistorySellerStorefront(source, key, limit)

A seller storefront: latest catalog snapshot, product-count and rating history.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val source : kotlin.String = source_example // kotlin.String | Marketplace id, e.g. amazon or walmart.
val key : kotlin.String = key_example // kotlin.String | The seller key (sellerKey).
val limit : kotlin.Int = 56 // kotlin.Int | Products returned. Default 50.
try {
    val result : GetPriceHistorySellerStorefrontResponse = apiInstance.getPriceHistorySellerStorefront(source, key, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceHistorySellerStorefront")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceHistorySellerStorefront")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **source** | **kotlin.String**| Marketplace id, e.g. amazon or walmart. |
 **key** | **kotlin.String**| The seller key (sellerKey). |
 **limit** | **kotlin.Int**| Products returned. Default 50. | [optional]

### Return type

**GetPriceHistorySellerStorefrontResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceListExport"></a>
# **getPriceListExport**
> GetPriceListExportResponse getPriceListExport(listId)

Export your watchlist as CSV: current price, target, 30-day low and more per watch.

Returns &#x60;{ filename, rowCount, csv }&#x60;; &#x60;csv&#x60; is the file text. Pass &#x60;listId&#x60; to export one list only (404 when it is not yours).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val listId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetPriceListExportResponse = apiInstance.getPriceListExport(listId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceListExport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceListExport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **listId** | **java.util.UUID**|  | [optional]

### Return type

**GetPriceListExportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPriceListExportDepth"></a>
# **getPriceListExportDepth**
> GetPriceListExportDepthResponse getPriceListExportDepth(format, listId, days)

Export the depth data of your watched products as CSV or NDJSON.

Returns &#x60;{ filename, format, rowCount, truncated, content }&#x60;; &#x60;content&#x60; is the file text. CSV has one row per price type, metric, estimate and fact; NDJSON has one line per watch with the full depth reply and facts (prices in integer cents). Up to 100 watched products; &#x60;truncated&#x60; says more were left out.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val format : kotlin.String = format_example // kotlin.String | Default csv.
val listId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | Export only this list (404 when it is not yours).
val days : kotlin.Int = 56 // kotlin.Int | Window in days. Default 90.
try {
    val result : GetPriceListExportDepthResponse = apiInstance.getPriceListExportDepth(format, listId, days)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#getPriceListExportDepth")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#getPriceListExportDepth")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **kotlin.String**| Default csv. | [optional] [enum: csv, ndjson]
 **listId** | **java.util.UUID**| Export only this list (404 when it is not yours). | [optional]
 **days** | **kotlin.Int**| Window in days. Default 90. | [optional] [enum: 7, 30, 90, 180, 365, 730, 1095]

### Return type

**GetPriceListExportDepthResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPriceDeals"></a>
# **listPriceDeals**
> ListPriceDealsResponse listPriceDeals(minDropPct, minPriceCents, maxPriceCents, category, brand, store, inStockOnly, sort, window, limit, cursor)

Deals feed: products whose retail price just dropped against the prior window average.

Candidates are products a store read in the last 3 days. &#x60;window&#x60; is 24h, 7d (default) or 30d; the baseline is the average over the window before it. &#x60;sort&#x60; is dropPct (default), dropCents, lowestEver or newest. Prices are integer cents. Each row: productId, title, brand, imageUrl, currentCents, previousCents (the baseline average), dropPct, dropCents, store, url (https only), isLowestEver, isLowest90, observedAt, watched, watchId. &#x60;meta.nextCursor&#x60; pages on.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val minDropPct : java.math.BigDecimal = 8.14 // java.math.BigDecimal | Default 10.
val minPriceCents : kotlin.Int = 56 // kotlin.Int | 
val maxPriceCents : kotlin.Int = 56 // kotlin.Int | 
val category : kotlin.String = category_example // kotlin.String | Text in the title or model.
val brand : kotlin.String = brand_example // kotlin.String | 
val store : kotlin.String = store_example // kotlin.String | Platform id or host, e.g. walmart.
val inStockOnly : kotlin.Boolean = true // kotlin.Boolean | 
val sort : kotlin.String = sort_example // kotlin.String | 
val window : kotlin.String = window_example // kotlin.String | 
val limit : kotlin.Int = 56 // kotlin.Int | Default 24.
val cursor : kotlin.String = cursor_example // kotlin.String | 
try {
    val result : ListPriceDealsResponse = apiInstance.listPriceDeals(minDropPct, minPriceCents, maxPriceCents, category, brand, store, inStockOnly, sort, window, limit, cursor)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#listPriceDeals")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#listPriceDeals")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **minDropPct** | **java.math.BigDecimal**| Default 10. | [optional]
 **minPriceCents** | **kotlin.Int**|  | [optional]
 **maxPriceCents** | **kotlin.Int**|  | [optional]
 **category** | **kotlin.String**| Text in the title or model. | [optional]
 **brand** | **kotlin.String**|  | [optional]
 **store** | **kotlin.String**| Platform id or host, e.g. walmart. | [optional]
 **inStockOnly** | **kotlin.Boolean**|  | [optional]
 **sort** | **kotlin.String**|  | [optional] [enum: dropPct, dropCents, lowestEver, newest]
 **window** | **kotlin.String**|  | [optional] [enum: 24h, 7d, 30d]
 **limit** | **kotlin.Int**| Default 24. | [optional]
 **cursor** | **kotlin.String**|  | [optional]

### Return type

**ListPriceDealsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPriceHistoryBrands"></a>
# **listPriceHistoryBrands**
> ListPriceHistoryBrandsResponse listPriceHistoryBrands(q, source, sort, limit)

Search and rank brands seen on store list pages.

Brands read off category, search and storefront pages: product count, average price (integer cents) and average rating x10. Sort by product count, average price (brands with 3+ products) or name.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val q : kotlin.String = q_example // kotlin.String | Brand name contains (case-insensitive).
val source : kotlin.String = source_example // kotlin.String | Marketplace id, e.g. amazon or walmart.
val sort : kotlin.String = sort_example // kotlin.String | Default products.
val limit : kotlin.Int = 56 // kotlin.Int | Default 25.
try {
    val result : ListPriceHistoryBrandsResponse = apiInstance.listPriceHistoryBrands(q, source, sort, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#listPriceHistoryBrands")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#listPriceHistoryBrands")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**| Brand name contains (case-insensitive). | [optional]
 **source** | **kotlin.String**| Marketplace id, e.g. amazon or walmart. | [optional]
 **sort** | **kotlin.String**| Default products. | [optional] [enum: products, avg_price, name]
 **limit** | **kotlin.Int**| Default 25. | [optional]

### Return type

**ListPriceHistoryBrandsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPriceHistorySellerProducts"></a>
# **listPriceHistorySellerProducts**
> ListPriceHistorySellerProductsResponse listPriceHistorySellerProducts(source, key, limit, cursor, activeOnly)

Where a seller offers products: current price, first and last seen. Paged.

Most recently seen first; page on with &#x60;meta.nextCursor&#x60; (&#x60;meta&#x60; also carries the seller and the total). Integer cents.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val source : kotlin.String = source_example // kotlin.String | Marketplace id, e.g. amazon or walmart.
val key : kotlin.String = key_example // kotlin.String | The seller key from an offer (sellerKey).
val limit : kotlin.Int = 56 // kotlin.Int | Default 25.
val cursor : kotlin.String = cursor_example // kotlin.String | 
val activeOnly : kotlin.Boolean = true // kotlin.Boolean | Hide offers no longer seen.
try {
    val result : ListPriceHistorySellerProductsResponse = apiInstance.listPriceHistorySellerProducts(source, key, limit, cursor, activeOnly)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#listPriceHistorySellerProducts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#listPriceHistorySellerProducts")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **source** | **kotlin.String**| Marketplace id, e.g. amazon or walmart. |
 **key** | **kotlin.String**| The seller key from an offer (sellerKey). |
 **limit** | **kotlin.Int**| Default 25. | [optional]
 **cursor** | **kotlin.String**|  | [optional]
 **activeOnly** | **kotlin.Boolean**| Hide offers no longer seen. | [optional]

### Return type

**ListPriceHistorySellerProductsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPriceLists"></a>
# **listPriceLists**
> ListPriceListsResponse listPriceLists()

Your price watch lists (up to 20) with the ids of the watches in each.

A list is a named group of your watches. Removing a list never removes its watches.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
try {
    val result : ListPriceListsResponse = apiInstance.listPriceLists()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#listPriceLists")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#listPriceLists")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListPriceListsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPriceMatches"></a>
# **listPriceMatches**
> ListPriceMatchesResponse listPriceMatches(limit)

Open \&quot;is this the same item?\&quot; suggestions for products on your watchlist, awaiting your decision.

Answer one with POST /v1/price-matches/{id}. A confirmed match merges the two products&#39; histories.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val limit : kotlin.Int = 56 // kotlin.Int | Default 50.
try {
    val result : ListPriceMatchesResponse = apiInstance.listPriceMatches(limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#listPriceMatches")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#listPriceMatches")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **kotlin.Int**| Default 50. | [optional]

### Return type

**ListPriceMatchesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPriceProducts"></a>
# **listPriceProducts**
> ListPriceDealsResponse listPriceProducts(q, brand, minPrice, maxPrice, store, sort, limit, cursor)

Product finder: search the shared price catalog by title, brand, model or barcode.

Pass &#x60;q&#x60; and/or &#x60;brand&#x60;. &#x60;sort&#x60; is relevance (default), priceAsc, priceDesc, dropPct or newest. &#x60;minPrice&#x60; / &#x60;maxPrice&#x60; are cents. Each row: productId, title, brand, imageUrl, currentCents, previousCents (the baseline average), dropPct, dropCents, store, url (https only), isLowestEver, isLowest90, observedAt, watched, watchId. &#x60;meta.nextCursor&#x60; pages on.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val q : kotlin.String = q_example // kotlin.String | 
val brand : kotlin.String = brand_example // kotlin.String | 
val minPrice : kotlin.Int = 56 // kotlin.Int | 
val maxPrice : kotlin.Int = 56 // kotlin.Int | 
val store : kotlin.String = store_example // kotlin.String | 
val sort : kotlin.String = sort_example // kotlin.String | 
val limit : kotlin.Int = 56 // kotlin.Int | Default 24.
val cursor : kotlin.String = cursor_example // kotlin.String | 
try {
    val result : ListPriceDealsResponse = apiInstance.listPriceProducts(q, brand, minPrice, maxPrice, store, sort, limit, cursor)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#listPriceProducts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#listPriceProducts")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]
 **brand** | **kotlin.String**|  | [optional]
 **minPrice** | **kotlin.Int**|  | [optional]
 **maxPrice** | **kotlin.Int**|  | [optional]
 **store** | **kotlin.String**|  | [optional]
 **sort** | **kotlin.String**|  | [optional] [enum: relevance, priceAsc, priceDesc, dropPct, newest]
 **limit** | **kotlin.Int**| Default 24. | [optional]
 **cursor** | **kotlin.String**|  | [optional]

### Return type

**ListPriceDealsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPriceStoreFields"></a>
# **listPriceStoreFields**
> ListPriceStoreFieldsResponse listPriceStoreFields()

Price field catalog: what is tracked per store.

One row per store adapter: &#x60;id&#x60;, &#x60;name&#x60;, &#x60;hosts&#x60;, &#x60;marketplace&#x60; (true for a resale marketplace) and &#x60;capabilities&#x60; (&#x60;typedPrices&#x60;, &#x60;metrics&#x60;, &#x60;offers&#x60;, &#x60;facts&#x60;, &#x60;extras&#x60; key -&gt; meaning, &#x60;limits&#x60; &#x3D; what needs a click, a login or an app). &#x60;meta.generic&#x60; is the fallback every other site is read with (page metadata only).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
try {
    val result : ListPriceStoreFieldsResponse = apiInstance.listPriceStoreFields()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#listPriceStoreFields")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#listPriceStoreFields")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListPriceStoreFieldsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPriceWatchRules"></a>
# **listPriceWatchRules**
> ListPriceWatchRulesResponse listPriceWatchRules(id)

The alert rules on one of your price watches (up to 5 per watch).

A watch that is not yours is a 404. Thresholds are integer cents (&#x60;thresholdCents&#x60;) or a fraction (&#x60;thresholdPct&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListPriceWatchRulesResponse = apiInstance.listPriceWatchRules(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#listPriceWatchRules")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#listPriceWatchRules")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListPriceWatchRulesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPriceWatches"></a>
# **listPriceWatches**
> ListPriceWatchesResponse listPriceWatches(sort)

Your price watchlist (up to 200 items) with the current price, 30-day average, lows and rule count.

Money fields are integer cents. &#x60;sort&#x3D;recent&#x60; (default) is newest first; &#x60;sort&#x3D;drop&#x60; puts the biggest price drop against the 30-day average first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val sort : kotlin.String = sort_example // kotlin.String | 
try {
    val result : ListPriceWatchesResponse = apiInstance.listPriceWatches(sort)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#listPriceWatches")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#listPriceWatches")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sort** | **kotlin.String**|  | [optional] [enum: recent, drop]

### Return type

**ListPriceWatchesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updatePriceAlertRule"></a>
# **updatePriceAlertRule**
> ListPriceWatchRulesItem updatePriceAlertRule(ruleId, updatePriceAlertRuleRequest)

Change an alert rule, or switch it off with &#x60;active: false&#x60;. The whole rule is re-validated.

Thresholds are &#x60;thresholdCents&#x60; (integer cents) or &#x60;thresholdPct&#x60; (a fraction).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val ruleId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updatePriceAlertRuleRequest : UpdatePriceAlertRuleRequest =  // UpdatePriceAlertRuleRequest | 
try {
    val result : ListPriceWatchRulesItem = apiInstance.updatePriceAlertRule(ruleId, updatePriceAlertRuleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#updatePriceAlertRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#updatePriceAlertRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ruleId** | **java.util.UUID**|  |
 **updatePriceAlertRuleRequest** | **UpdatePriceAlertRuleRequest**|  |

### Return type

**ListPriceWatchRulesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePriceList"></a>
# **updatePriceList**
> OkResponse updatePriceList(id, createPriceListRequest)

Rename a watch list.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createPriceListRequest : CreatePriceListRequest =  // CreatePriceListRequest | 
try {
    val result : OkResponse = apiInstance.updatePriceList(id, createPriceListRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#updatePriceList")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#updatePriceList")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createPriceListRequest** | **CreatePriceListRequest**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePriceWatch"></a>
# **updatePriceWatch**
> OkResponse updatePriceWatch(id, updatePriceWatchRequest)

Change a watch&#39;s target price and/or note (null clears one).

&#x60;targetPriceCents&#x60; is an integer in cents. Pass at least one of &#x60;targetPriceCents&#x60; and &#x60;note&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = PriceHistoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updatePriceWatchRequest : UpdatePriceWatchRequest =  // UpdatePriceWatchRequest | 
try {
    val result : OkResponse = apiInstance.updatePriceWatch(id, updatePriceWatchRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling PriceHistoryApi#updatePriceWatch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling PriceHistoryApi#updatePriceWatch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updatePriceWatchRequest** | **UpdatePriceWatchRequest**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


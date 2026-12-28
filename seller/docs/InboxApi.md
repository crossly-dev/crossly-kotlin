# InboxApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createInboxAiSuggest**](InboxApi.md#createInboxAiSuggest) | **POST** /v1/inbox/ai-suggest | AI reply suggestion for a conversation.
[**createInboxCannedResponse**](InboxApi.md#createInboxCannedResponse) | **POST** /v1/inbox/canned-responses | Create a canned response (added to the end of the list).
[**createInboxConversationBlock**](InboxApi.md#createInboxConversationBlock) | **POST** /v1/inbox/conversations/{id}/block | Hide a conversation and, on a Crossly thread, block its buyer from messaging or buying from this seller again. &#x60;blocked: false&#x60; means a marketplace thread (eBay, Poshmark…): it is hidden, but only the marketplace can block its own member.
[**createInboxConversationBulk**](InboxApi.md#createInboxConversationBulk) | **POST** /v1/inbox/conversations/bulk | Bulk mark read / mark unread / soft-delete / assign / unassign / snooze / unsnooze conversations.
[**createInboxConversationBulkAiRespond**](InboxApi.md#createInboxConversationBulkAiRespond) | **POST** /v1/inbox/conversations/bulk-ai-respond | AI reply suggestion for multiple conversations — draft or send.
[**createInboxConversationOfferAction**](InboxApi.md#createInboxConversationOfferAction) | **POST** /v1/inbox/conversations/{id}/offer-action | Accept / counter / decline an active offer on a conversation.
[**createInboxConversationReport**](InboxApi.md#createInboxConversationReport) | **POST** /v1/inbox/conversations/{id}/report | Report a conversation&#39;s buyer (or one of their messages, &#x60;messageId&#x60;) to Crossly&#39;s trust team. Any platform&#39;s thread can be reported; on a Crossly thread the buyer is the reported member, on a marketplace thread the trust team reads the thread. Nothing is sent to the buyer.
[**createInboxMessageTriage**](InboxApi.md#createInboxMessageTriage) | **POST** /v1/inbox/messages/{id}/triage | Manually re-triage a buyer message.
[**createInboxOffer**](InboxApi.md#createInboxOffer) | **POST** /v1/inbox/{id}/offer | Accept, counter, or decline an offer on a conversation.
[**createInboxReply**](InboxApi.md#createInboxReply) | **POST** /v1/inbox/{id}/reply | Send a reply to a conversation thread.
[**createInboxSendOffer**](InboxApi.md#createInboxSendOffer) | **POST** /v1/inbox/{id}/send-offer | Make the buyer an offer inside a conversation (seller → buyer). Only where the conversation&#39;s canSendOffer is true (Grailed today). &#x60;amount&#x60; is in the listing&#39;s currency, above 0 and below the listing price (whole dollars on Grailed). The offer is in the thread at once as a message with offerAmount + offerStatus, deliveryStatus &#39;sending&#39; until the platform confirms.
[**createVideoRequestAnswer**](InboxApi.md#createVideoRequestAnswer) | **POST** /v1/video-requests/{id}/answer | Answer a video request with a clip you uploaded (POST /v1/video-requests/upload-url, then PUT the file to uploadUrl). The buyer is notified and the clip shows on the listing.
[**createVideoRequestDecline**](InboxApi.md#createVideoRequestDecline) | **POST** /v1/video-requests/{id}/decline | Decline a video request, with an optional note to the buyer.
[**createVideoRequestUploadUrl**](InboxApi.md#createVideoRequestUploadUrl) | **POST** /v1/video-requests/upload-url | A presigned upload for a video answer: PUT the file to uploadUrl with the same Content-Type and exact Content-Length, then answer with publicUrl.
[**deleteInboxCannedResponse**](InboxApi.md#deleteInboxCannedResponse) | **DELETE** /v1/inbox/canned-responses/{id} | Delete a canned response.
[**getInbox**](InboxApi.md#getInbox) | **GET** /v1/inbox/{id} | Get one conversation with its messages and the item it is about (itemTitle, itemThumbnail, itemPrice, itemCurrency, itemUrl on the platform, listingId in Crossly, crosslyListingSlug, canSendOffer). An offer made in the thread is a message with offerAmount + offerStatus.
[**getInboxAssignee**](InboxApi.md#getInboxAssignee) | **GET** /v1/inbox/assignees | Who a conversation can be assigned to: the account owner and every active teammate.
[**getInboxCannedResponse**](InboxApi.md#getInboxCannedResponse) | **GET** /v1/inbox/canned-responses | List canned responses in the seller&#39;s order.
[**getInboxConversationMessage**](InboxApi.md#getInboxConversationMessage) | **GET** /v1/inbox/conversations/{id}/messages | Paginated messages for a conversation.
[**getInboxConversationUnreadCount**](InboxApi.md#getInboxConversationUnreadCount) | **GET** /v1/inbox/conversations/unread-count | Unread conversation count (threads only; /v1/inbox/counts adds offers).
[**getInboxCount**](InboxApi.md#getInboxCount) | **GET** /v1/inbox/counts | Inbox badges: unread and needs-reply, split into conversations and offers.
[**getInboxSetting**](InboxApi.md#getInboxSetting) | **GET** /v1/inbox/settings | Inbox settings: the needs-reply SLA thresholds (warnHours, breachHours) and the auto-assign rules.
[**listInbox**](InboxApi.md#listInbox) | **GET** /v1/inbox | List conversations. &#x60;filter&#x60; narrows to the rows GET /v1/inbox/counts counts; &#x60;assignee&#x60; (me | none | a user id) and &#x60;snoozed&#x60; to the team-triage views. Each row carries assigneeUserId, snoozedUntil and firstUnansweredAt (the needs-reply clock).
[**listVideoRequests**](InboxApi.md#listVideoRequests) | **GET** /v1/video-requests | Buyers asking for a video of your items. status: open (default), answered, declined or all.
[**updateInboxCannedResponse**](InboxApi.md#updateInboxCannedResponse) | **PUT** /v1/inbox/canned-responses/{id} | Update a canned response.
[**updateInboxCannedResponseOrder**](InboxApi.md#updateInboxCannedResponseOrder) | **PUT** /v1/inbox/canned-responses/order | Reorder canned responses.
[**updateInboxConversation**](InboxApi.md#updateInboxConversation) | **PATCH** /v1/inbox/conversations/{id} | Mark read / change status / close a conversation; assign it (assigneeUserId: the owner or an active teammate, null &#x3D; unassign) or snooze it (snoozedUntil ISO, null &#x3D; bring it back).
[**updateInboxSetting**](InboxApi.md#updateInboxSetting) | **PUT** /v1/inbox/settings | Save the inbox settings: slaWarnHours / slaBreachHours (1-720, red at or after amber) and autoAssignRules (each names a platform and/or a label and an assigneeUserId on the team). Fields left out keep their value.


<a name="createInboxAiSuggest"></a>
# **createInboxAiSuggest**
> CreateInboxAiSuggestResponse createInboxAiSuggest(createInboxAiSuggestRequest)

AI reply suggestion for a conversation.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val createInboxAiSuggestRequest : CreateInboxAiSuggestRequest =  // CreateInboxAiSuggestRequest | 
try {
    val result : CreateInboxAiSuggestResponse = apiInstance.createInboxAiSuggest(createInboxAiSuggestRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxAiSuggest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxAiSuggest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInboxAiSuggestRequest** | **CreateInboxAiSuggestRequest**|  |

### Return type

**CreateInboxAiSuggestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInboxCannedResponse"></a>
# **createInboxCannedResponse**
> CreateInboxCannedResponseResponse createInboxCannedResponse(createInboxCannedResponseRequest)

Create a canned response (added to the end of the list).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val createInboxCannedResponseRequest : CreateInboxCannedResponseRequest =  // CreateInboxCannedResponseRequest | 
try {
    val result : CreateInboxCannedResponseResponse = apiInstance.createInboxCannedResponse(createInboxCannedResponseRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxCannedResponse")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxCannedResponse")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInboxCannedResponseRequest** | **CreateInboxCannedResponseRequest**|  |

### Return type

**CreateInboxCannedResponseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInboxConversationBlock"></a>
# **createInboxConversationBlock**
> CreateInboxConversationBlockResponse createInboxConversationBlock(id)

Hide a conversation and, on a Crossly thread, block its buyer from messaging or buying from this seller again. &#x60;blocked: false&#x60; means a marketplace thread (eBay, Poshmark…): it is hidden, but only the marketplace can block its own member.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateInboxConversationBlockResponse = apiInstance.createInboxConversationBlock(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxConversationBlock")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxConversationBlock")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateInboxConversationBlockResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createInboxConversationBulk"></a>
# **createInboxConversationBulk**
> CreateInboxConversationBulkResponse createInboxConversationBulk(createInboxConversationBulkRequest)

Bulk mark read / mark unread / soft-delete / assign / unassign / snooze / unsnooze conversations.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val createInboxConversationBulkRequest : CreateInboxConversationBulkRequest =  // CreateInboxConversationBulkRequest | 
try {
    val result : CreateInboxConversationBulkResponse = apiInstance.createInboxConversationBulk(createInboxConversationBulkRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxConversationBulk")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxConversationBulk")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInboxConversationBulkRequest** | **CreateInboxConversationBulkRequest**|  |

### Return type

**CreateInboxConversationBulkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInboxConversationBulkAiRespond"></a>
# **createInboxConversationBulkAiRespond**
> CreateInboxConversationBulkAiRespondResponse createInboxConversationBulkAiRespond(createInboxConversationBulkAiRespondRequest)

AI reply suggestion for multiple conversations — draft or send.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val createInboxConversationBulkAiRespondRequest : CreateInboxConversationBulkAiRespondRequest =  // CreateInboxConversationBulkAiRespondRequest | 
try {
    val result : CreateInboxConversationBulkAiRespondResponse = apiInstance.createInboxConversationBulkAiRespond(createInboxConversationBulkAiRespondRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxConversationBulkAiRespond")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxConversationBulkAiRespond")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInboxConversationBulkAiRespondRequest** | **CreateInboxConversationBulkAiRespondRequest**|  |

### Return type

**CreateInboxConversationBulkAiRespondResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInboxConversationOfferAction"></a>
# **createInboxConversationOfferAction**
> UpdateInboxConversationResponse createInboxConversationOfferAction(id, createInboxConversationOfferActionRequest)

Accept / counter / decline an active offer on a conversation.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createInboxConversationOfferActionRequest : CreateInboxConversationOfferActionRequest =  // CreateInboxConversationOfferActionRequest | 
try {
    val result : UpdateInboxConversationResponse = apiInstance.createInboxConversationOfferAction(id, createInboxConversationOfferActionRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxConversationOfferAction")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxConversationOfferAction")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createInboxConversationOfferActionRequest** | **CreateInboxConversationOfferActionRequest**|  |

### Return type

**UpdateInboxConversationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInboxConversationReport"></a>
# **createInboxConversationReport**
> CreateInboxConversationReportResponse createInboxConversationReport(id, createInboxConversationReportRequest)

Report a conversation&#39;s buyer (or one of their messages, &#x60;messageId&#x60;) to Crossly&#39;s trust team. Any platform&#39;s thread can be reported; on a Crossly thread the buyer is the reported member, on a marketplace thread the trust team reads the thread. Nothing is sent to the buyer.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createInboxConversationReportRequest : CreateInboxConversationReportRequest =  // CreateInboxConversationReportRequest | 
try {
    val result : CreateInboxConversationReportResponse = apiInstance.createInboxConversationReport(id, createInboxConversationReportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxConversationReport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxConversationReport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createInboxConversationReportRequest** | **CreateInboxConversationReportRequest**|  |

### Return type

**CreateInboxConversationReportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInboxMessageTriage"></a>
# **createInboxMessageTriage**
> CreateInboxMessageTriageResponse createInboxMessageTriage(id)

Manually re-triage a buyer message.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateInboxMessageTriageResponse = apiInstance.createInboxMessageTriage(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxMessageTriage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxMessageTriage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateInboxMessageTriageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createInboxOffer"></a>
# **createInboxOffer**
> CreateInboxOfferResponse createInboxOffer(id, createInboxOfferRequest)

Accept, counter, or decline an offer on a conversation.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createInboxOfferRequest : CreateInboxOfferRequest =  // CreateInboxOfferRequest | 
try {
    val result : CreateInboxOfferResponse = apiInstance.createInboxOffer(id, createInboxOfferRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxOffer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxOffer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createInboxOfferRequest** | **CreateInboxOfferRequest**|  |

### Return type

**CreateInboxOfferResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInboxReply"></a>
# **createInboxReply**
> CreateInboxReplyResponse createInboxReply(id, bodyRequest)

Send a reply to a conversation thread.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val bodyRequest : BodyRequest =  // BodyRequest | 
try {
    val result : CreateInboxReplyResponse = apiInstance.createInboxReply(id, bodyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxReply")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxReply")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **bodyRequest** | **BodyRequest**|  |

### Return type

**CreateInboxReplyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInboxSendOffer"></a>
# **createInboxSendOffer**
> CreateInboxSendOfferResponse createInboxSendOffer(id, createInboxSendOfferRequest)

Make the buyer an offer inside a conversation (seller → buyer). Only where the conversation&#39;s canSendOffer is true (Grailed today). &#x60;amount&#x60; is in the listing&#39;s currency, above 0 and below the listing price (whole dollars on Grailed). The offer is in the thread at once as a message with offerAmount + offerStatus, deliveryStatus &#39;sending&#39; until the platform confirms.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createInboxSendOfferRequest : CreateInboxSendOfferRequest =  // CreateInboxSendOfferRequest | 
try {
    val result : CreateInboxSendOfferResponse = apiInstance.createInboxSendOffer(id, createInboxSendOfferRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createInboxSendOffer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createInboxSendOffer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createInboxSendOfferRequest** | **CreateInboxSendOfferRequest**|  |

### Return type

**CreateInboxSendOfferResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVideoRequestAnswer"></a>
# **createVideoRequestAnswer**
> CreateVideoRequestAnswerResponse createVideoRequestAnswer(id, createVideoRequestAnswerRequest)

Answer a video request with a clip you uploaded (POST /v1/video-requests/upload-url, then PUT the file to uploadUrl). The buyer is notified and the clip shows on the listing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : kotlin.String = id_example // kotlin.String | 
val createVideoRequestAnswerRequest : CreateVideoRequestAnswerRequest =  // CreateVideoRequestAnswerRequest | 
try {
    val result : CreateVideoRequestAnswerResponse = apiInstance.createVideoRequestAnswer(id, createVideoRequestAnswerRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createVideoRequestAnswer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createVideoRequestAnswer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createVideoRequestAnswerRequest** | **CreateVideoRequestAnswerRequest**|  |

### Return type

**CreateVideoRequestAnswerResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVideoRequestDecline"></a>
# **createVideoRequestDecline**
> CreateVideoRequestAnswerResponse createVideoRequestDecline(id, createVideoRequestDeclineRequest)

Decline a video request, with an optional note to the buyer.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : kotlin.String = id_example // kotlin.String | 
val createVideoRequestDeclineRequest : CreateVideoRequestDeclineRequest =  // CreateVideoRequestDeclineRequest | 
try {
    val result : CreateVideoRequestAnswerResponse = apiInstance.createVideoRequestDecline(id, createVideoRequestDeclineRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createVideoRequestDecline")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createVideoRequestDecline")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createVideoRequestDeclineRequest** | **CreateVideoRequestDeclineRequest**|  | [optional]

### Return type

**CreateVideoRequestAnswerResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVideoRequestUploadUrl"></a>
# **createVideoRequestUploadUrl**
> CreateVideoRequestUploadUrlResponse createVideoRequestUploadUrl(createFundingInvoiceFileRequest)

A presigned upload for a video answer: PUT the file to uploadUrl with the same Content-Type and exact Content-Length, then answer with publicUrl.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val createFundingInvoiceFileRequest : CreateFundingInvoiceFileRequest =  // CreateFundingInvoiceFileRequest | 
try {
    val result : CreateVideoRequestUploadUrlResponse = apiInstance.createVideoRequestUploadUrl(createFundingInvoiceFileRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#createVideoRequestUploadUrl")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#createVideoRequestUploadUrl")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createFundingInvoiceFileRequest** | **CreateFundingInvoiceFileRequest**|  |

### Return type

**CreateVideoRequestUploadUrlResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteInboxCannedResponse"></a>
# **deleteInboxCannedResponse**
> deleteInboxCannedResponse(id)

Delete a canned response.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    apiInstance.deleteInboxCannedResponse(id)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#deleteInboxCannedResponse")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#deleteInboxCannedResponse")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

null (empty response body)

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInbox"></a>
# **getInbox**
> GetInboxResponse getInbox(id)

Get one conversation with its messages and the item it is about (itemTitle, itemThumbnail, itemPrice, itemCurrency, itemUrl on the platform, listingId in Crossly, crosslyListingSlug, canSendOffer). An offer made in the thread is a message with offerAmount + offerStatus.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetInboxResponse = apiInstance.getInbox(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#getInbox")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#getInbox")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetInboxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInboxAssignee"></a>
# **getInboxAssignee**
> GetInboxAssigneeResponse getInboxAssignee()

Who a conversation can be assigned to: the account owner and every active teammate.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
try {
    val result : GetInboxAssigneeResponse = apiInstance.getInboxAssignee()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#getInboxAssignee")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#getInboxAssignee")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetInboxAssigneeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInboxCannedResponse"></a>
# **getInboxCannedResponse**
> GetInboxCannedResponseResponse getInboxCannedResponse()

List canned responses in the seller&#39;s order.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
try {
    val result : GetInboxCannedResponseResponse = apiInstance.getInboxCannedResponse()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#getInboxCannedResponse")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#getInboxCannedResponse")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetInboxCannedResponseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInboxConversationMessage"></a>
# **getInboxConversationMessage**
> GetInboxConversationMessageResponse getInboxConversationMessage(id)

Paginated messages for a conversation.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetInboxConversationMessageResponse = apiInstance.getInboxConversationMessage(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#getInboxConversationMessage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#getInboxConversationMessage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetInboxConversationMessageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInboxConversationUnreadCount"></a>
# **getInboxConversationUnreadCount**
> CreateWeb3LaunchArtResponse getInboxConversationUnreadCount()

Unread conversation count (threads only; /v1/inbox/counts adds offers).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
try {
    val result : CreateWeb3LaunchArtResponse = apiInstance.getInboxConversationUnreadCount()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#getInboxConversationUnreadCount")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#getInboxConversationUnreadCount")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateWeb3LaunchArtResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInboxCount"></a>
# **getInboxCount**
> GetInboxCountResponse getInboxCount()

Inbox badges: unread and needs-reply, split into conversations and offers.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
try {
    val result : GetInboxCountResponse = apiInstance.getInboxCount()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#getInboxCount")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#getInboxCount")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetInboxCountResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInboxSetting"></a>
# **getInboxSetting**
> GetInboxSettingResponse getInboxSetting()

Inbox settings: the needs-reply SLA thresholds (warnHours, breachHours) and the auto-assign rules.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
try {
    val result : GetInboxSettingResponse = apiInstance.getInboxSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#getInboxSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#getInboxSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetInboxSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInbox"></a>
# **listInbox**
> ListInboxResponse listInbox(page, limit, filter, assignee, snoozed)

List conversations. &#x60;filter&#x60; narrows to the rows GET /v1/inbox/counts counts; &#x60;assignee&#x60; (me | none | a user id) and &#x60;snoozed&#x60; to the team-triage views. Each row carries assigneeUserId, snoozedUntil and firstUnansweredAt (the needs-reply clock).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
val filter : kotlin.String = filter_example // kotlin.String | unread | needs_reply (services/inbox/attention.ts). Omit for all.
val assignee : kotlin.String = assignee_example // kotlin.String | me (the caller) | none (unassigned) | a user id.
val snoozed : kotlin.Boolean = true // kotlin.Boolean | true = only threads snoozed until later. Otherwise snoozed threads are left out until they wake.
try {
    val result : ListInboxResponse = apiInstance.listInbox(page, limit, filter, assignee, snoozed)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#listInbox")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#listInbox")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **kotlin.Int**|  | [optional] [default to 1]
 **limit** | **kotlin.Int**|  | [optional] [default to 25]
 **filter** | **kotlin.String**| unread | needs_reply (services/inbox/attention.ts). Omit for all. | [optional] [enum: unread, needs_reply]
 **assignee** | **kotlin.String**| me (the caller) | none (unassigned) | a user id. | [optional]
 **snoozed** | **kotlin.Boolean**| true &#x3D; only threads snoozed until later. Otherwise snoozed threads are left out until they wake. | [optional]

### Return type

**ListInboxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listVideoRequests"></a>
# **listVideoRequests**
> ListVideoRequestsResponse listVideoRequests(status)

Buyers asking for a video of your items. status: open (default), answered, declined or all.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val status : kotlin.String = status_example // kotlin.String | 
try {
    val result : ListVideoRequestsResponse = apiInstance.listVideoRequests(status)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#listVideoRequests")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#listVideoRequests")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**|  | [optional] [enum: all, open, declined, answered]

### Return type

**ListVideoRequestsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateInboxCannedResponse"></a>
# **updateInboxCannedResponse**
> CreateInboxCannedResponseResponse updateInboxCannedResponse(id, updateInboxCannedResponseRequest)

Update a canned response.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateInboxCannedResponseRequest : UpdateInboxCannedResponseRequest =  // UpdateInboxCannedResponseRequest | 
try {
    val result : CreateInboxCannedResponseResponse = apiInstance.updateInboxCannedResponse(id, updateInboxCannedResponseRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#updateInboxCannedResponse")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#updateInboxCannedResponse")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateInboxCannedResponseRequest** | **UpdateInboxCannedResponseRequest**|  |

### Return type

**CreateInboxCannedResponseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateInboxCannedResponseOrder"></a>
# **updateInboxCannedResponseOrder**
> GetInboxCannedResponseResponse updateInboxCannedResponseOrder(updateInboxCannedResponseOrderRequest)

Reorder canned responses.

Pass EVERY canned response id in the new order (first &#x3D; top of the picker). A list with an unknown, missing or repeated id is refused with a validation error and nothing changes.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val updateInboxCannedResponseOrderRequest : UpdateInboxCannedResponseOrderRequest =  // UpdateInboxCannedResponseOrderRequest | 
try {
    val result : GetInboxCannedResponseResponse = apiInstance.updateInboxCannedResponseOrder(updateInboxCannedResponseOrderRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#updateInboxCannedResponseOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#updateInboxCannedResponseOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateInboxCannedResponseOrderRequest** | **UpdateInboxCannedResponseOrderRequest**|  |

### Return type

**GetInboxCannedResponseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateInboxConversation"></a>
# **updateInboxConversation**
> UpdateInboxConversationResponse updateInboxConversation(id, updateInboxConversationRequest)

Mark read / change status / close a conversation; assign it (assigneeUserId: the owner or an active teammate, null &#x3D; unassign) or snooze it (snoozedUntil ISO, null &#x3D; bring it back).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateInboxConversationRequest : UpdateInboxConversationRequest =  // UpdateInboxConversationRequest | 
try {
    val result : UpdateInboxConversationResponse = apiInstance.updateInboxConversation(id, updateInboxConversationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#updateInboxConversation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#updateInboxConversation")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateInboxConversationRequest** | **UpdateInboxConversationRequest**|  |

### Return type

**UpdateInboxConversationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateInboxSetting"></a>
# **updateInboxSetting**
> GetInboxSettingResponse updateInboxSetting(updateInboxSettingRequest)

Save the inbox settings: slaWarnHours / slaBreachHours (1-720, red at or after amber) and autoAssignRules (each names a platform and/or a label and an assigneeUserId on the team). Fields left out keep their value.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InboxApi()
val updateInboxSettingRequest : UpdateInboxSettingRequest =  // UpdateInboxSettingRequest | 
try {
    val result : GetInboxSettingResponse = apiInstance.updateInboxSetting(updateInboxSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InboxApi#updateInboxSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InboxApi#updateInboxSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateInboxSettingRequest** | **UpdateInboxSettingRequest**|  |

### Return type

**GetInboxSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


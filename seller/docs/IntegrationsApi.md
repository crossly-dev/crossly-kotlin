# IntegrationsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createCrmIntegration**](IntegrationsApi.md#createCrmIntegration) | **POST** /v1/crm/integrations | Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.
[**createCrmIntegrationTest**](IntegrationsApi.md#createCrmIntegrationTest) | **POST** /v1/crm/integrations/{id}/test | Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.
[**createDesignToolImport**](IntegrationsApi.md#createDesignToolImport) | **POST** /v1/design-tools/import | Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.
[**createEmailProvider**](IntegrationsApi.md#createEmailProvider) | **POST** /v1/email-providers | Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.
[**createEmailProviderTest**](IntegrationsApi.md#createEmailProviderTest) | **POST** /v1/email-providers/{id}/test | Send a real test email through the sender; the result is one sanitized line.
[**createEmailProviderWebhookUrl**](IntegrationsApi.md#createEmailProviderWebhookUrl) | **POST** /v1/email-providers/{id}/webhook-url | Make a new event webhook URL for the sender (the old one stops working). It is returned once.
[**createIntegrationLinearIssue**](IntegrationsApi.md#createIntegrationLinearIssue) | **POST** /v1/integrations/linear/issues | Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection&#39;s team (or &#x60;teamId&#x60;). The body links back to the record in Crossly.
[**createIntegrationNotionConnectUrl**](IntegrationsApi.md#createIntegrationNotionConnectUrl) | **POST** /v1/integrations/notion/connect-url | The Notion consent URL to open in a browser. Share one page in Notion&#39;s picker; Crossly makes its databases there.
[**createIntegrationNotionSync**](IntegrationsApi.md#createIntegrationNotionSync) | **POST** /v1/integrations/notion/sync | Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).
[**createIntegrationQuickbookAccountDefault**](IntegrationsApi.md#createIntegrationQuickbookAccountDefault) | **POST** /v1/integrations/quickbooks/accounts/defaults | Create the default accounts and items the company is missing (Marketplace Sales, Marketplace Fees, …) and map them.
[**createIntegrationQuickbookConnectUrl**](IntegrationsApi.md#createIntegrationQuickbookConnectUrl) | **POST** /v1/integrations/quickbooks/connect-url | Intuit&#39;s consent URL to open in a browser. Connecting lands on the QuickBooks settings page.
[**createIntegrationQuickbookDocRepost**](IntegrationsApi.md#createIntegrationQuickbookDocRepost) | **POST** /v1/integrations/quickbooks/docs/{id}/repost | Post a failed document, or one deleted or voided in QuickBooks, again (queued with the next sync).
[**createIntegrationQuickbookStart**](IntegrationsApi.md#createIntegrationQuickbookStart) | **POST** /v1/integrations/quickbooks/start | Start syncing with the current settings: posts every sale since the start date, then keeps posting daily.
[**createIntegrationQuickbookSync**](IntegrationsApi.md#createIntegrationQuickbookSync) | **POST** /v1/integrations/quickbooks/sync | Sync now: queue a sync (new sales and refunds assigned and posted, failed documents retried).
[**createIntegrationSlackTest**](IntegrationsApi.md#createIntegrationSlackTest) | **POST** /v1/integrations/slack/{id}/test | Post a test message to the chosen channel.
[**createIntegrationSupabaseConnectUrl**](IntegrationsApi.md#createIntegrationSupabaseConnectUrl) | **POST** /v1/integrations/supabase/connect-url | The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.
[**createIntegrationSupabaseSync**](IntegrationsApi.md#createIntegrationSupabaseSync) | **POST** /v1/integrations/supabase/sync | Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).
[**createNotificationIntegration**](IntegrationsApi.md#createNotificationIntegration) | **POST** /v1/notification-integrations | Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.
[**createNotificationIntegrationTest**](IntegrationsApi.md#createNotificationIntegrationTest) | **POST** /v1/notification-integrations/{id}/test | Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.
[**createNotifyAction**](IntegrationsApi.md#createNotifyAction) | **POST** /v1/notify/actions | Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).
[**createPrintMailCredential**](IntegrationsApi.md#createPrintMailCredential) | **POST** /v1/print-mail/credentials | Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.
[**createPrintMailCredentialTest**](IntegrationsApi.md#createPrintMailCredentialTest) | **POST** /v1/print-mail/credentials/test | Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.
[**createPrintMailCredentialTestById**](IntegrationsApi.md#createPrintMailCredentialTestById) | **POST** /v1/print-mail/credentials/{id}/test | Re-check a saved Lob or PostGrid key; the result is one sanitized line.
[**deleteCrmIntegration**](IntegrationsApi.md#deleteCrmIntegration) | **DELETE** /v1/crm/integrations/{id} | Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.
[**deleteDesignTool**](IntegrationsApi.md#deleteDesignTool) | **DELETE** /v1/design-tools/{tool} | Disconnect Figma or Canva for the store.
[**deleteDiscord**](IntegrationsApi.md#deleteDiscord) | **DELETE** /v1/discord | Disconnect your Discord account: alerts and store commands stop.
[**deleteDiscordFeed**](IntegrationsApi.md#deleteDiscordFeed) | **DELETE** /v1/discord/feeds/{id} | Turn off a store feed you set up in a Discord channel.
[**deleteEmailProvider**](IntegrationsApi.md#deleteEmailProvider) | **DELETE** /v1/email-providers/{id} | Disconnect an email sender. The next newest becomes the default.
[**deleteIntegrationLinear**](IntegrationsApi.md#deleteIntegrationLinear) | **DELETE** /v1/integrations/linear | Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.
[**deleteIntegrationNotion**](IntegrationsApi.md#deleteIntegrationNotion) | **DELETE** /v1/integrations/notion | Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.
[**deleteIntegrationQuickbook**](IntegrationsApi.md#deleteIntegrationQuickbook) | **DELETE** /v1/integrations/quickbooks | Disconnect QuickBooks for this store: Crossly revokes and forgets its tokens and stops posting. Posted documents stay in QuickBooks.
[**deleteIntegrationSentry**](IntegrationsApi.md#deleteIntegrationSentry) | **DELETE** /v1/integrations/sentry | Disconnect the store&#39;s Sentry integration (its tokens are deleted).
[**deleteIntegrationSentryLink**](IntegrationsApi.md#deleteIntegrationSentryLink) | **DELETE** /v1/integrations/sentry/links/{id} | Unlink one Sentry issue from its Crossly record.
[**deleteIntegrationSlack**](IntegrationsApi.md#deleteIntegrationSlack) | **DELETE** /v1/integrations/slack/{id} | Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.
[**deleteIntegrationSupabase**](IntegrationsApi.md#deleteIntegrationSupabase) | **DELETE** /v1/integrations/supabase | Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.
[**deleteNotificationIntegration**](IntegrationsApi.md#deleteNotificationIntegration) | **DELETE** /v1/notification-integrations/{id} | Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.
[**deletePrintMailCredential**](IntegrationsApi.md#deletePrintMailCredential) | **DELETE** /v1/print-mail/credentials/{id} | Remove a print and mail account.
[**getDesignTool**](IntegrationsApi.md#getDesignTool) | **GET** /v1/design-tools/{tool} | Whether Figma or Canva is connected for the store, and as whom. Never the token.
[**getDiscord**](IntegrationsApi.md#getDiscord) | **GET** /v1/discord | Your Crossly Discord app link: Discord account, whether DMs reach you, install links, alert settings and channel feeds.
[**getIntegration**](IntegrationsApi.md#getIntegration) | **GET** /v1/integrations | Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.
[**getIntegrationLinear**](IntegrationsApi.md#getIntegrationLinear) | **GET** /v1/integrations/linear | The store&#39;s Linear connection: workspace, team, project, labels, event toggles and status (never a token). &#x60;configured&#x60; is false when this deployment has no Linear app.
[**getIntegrationNotion**](IntegrationsApi.md#getIntegrationNotion) | **GET** /v1/integrations/notion | The store&#39;s Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.
[**getIntegrationQuickbook**](IntegrationsApi.md#getIntegrationQuickbook) | **GET** /v1/integrations/quickbooks | The store&#39;s QuickBooks Online connection: company, settings, last sync, failed and out-of-sync documents, the last error.
[**getIntegrationSentry**](IntegrationsApi.md#getIntegrationSentry) | **GET** /v1/integrations/sentry | The store&#39;s Sentry integration: configured, install link, linked org and status.
[**getIntegrationSlack**](IntegrationsApi.md#getIntegrationSlack) | **GET** /v1/integrations/slack | The store&#39;s Slack workspaces: channel, event toggles and status (never a token). &#x60;configured&#x60; is false when this deployment has no Slack app.
[**getIntegrationSlackChannel**](IntegrationsApi.md#getIntegrationSlackChannel) | **GET** /v1/integrations/slack/{id}/channels | Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).
[**getIntegrationSupabase**](IntegrationsApi.md#getIntegrationSupabase) | **GET** /v1/integrations/supabase | Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.
[**getPrintMailEstimate**](IntegrationsApi.md#getPrintMailEstimate) | **GET** /v1/print-mail/estimate | Estimate a printed lookbook send: pieces × the seller&#39;s own per-piece price, per format the account&#39;s provider prints.
[**listCrmIntegrationLogs**](IntegrationsApi.md#listCrmIntegrationLogs) | **GET** /v1/crm/integrations/{id}/logs | A CRM connection&#39;s delivery log, newest first, paged; filter by status.
[**listCrmIntegrations**](IntegrationsApi.md#listCrmIntegrations) | **GET** /v1/crm/integrations | The store&#39;s CRM connections: provider, name, sync settings, health. Secrets are redacted.
[**listIntegrationLinearIssues**](IntegrationsApi.md#listIntegrationLinearIssues) | **GET** /v1/integrations/linear/issues | Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by &#x60;recordType&#x60; + &#x60;recordId&#x60;, or &#x60;state&#x60;.
[**listIntegrationLinearTeamLabels**](IntegrationsApi.md#listIntegrationLinearTeamLabels) | **GET** /v1/integrations/linear/teams/{teamId}/labels | A Linear team&#39;s labels and the workspace&#39;s labels, for &#x60;labelIds&#x60;.
[**listIntegrationLinearTeamProjects**](IntegrationsApi.md#listIntegrationLinearTeamProjects) | **GET** /v1/integrations/linear/teams/{teamId}/projects | A Linear team&#39;s projects, for &#x60;projectId&#x60;.
[**listIntegrationLinearTeams**](IntegrationsApi.md#listIntegrationLinearTeams) | **GET** /v1/integrations/linear/teams | Teams in the connected Linear workspace, for &#x60;teamId&#x60;.
[**listIntegrationNotionPages**](IntegrationsApi.md#listIntegrationNotionPages) | **GET** /v1/integrations/notion/pages | The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.
[**listIntegrationQuickbookAccounts**](IntegrationsApi.md#listIntegrationQuickbookAccounts) | **GET** /v1/integrations/quickbooks/accounts | The QuickBooks company&#39;s active accounts (id, name, type), for the account mapping.
[**listIntegrationQuickbookDocs**](IntegrationsApi.md#listIntegrationQuickbookDocs) | **GET** /v1/integrations/quickbooks/docs | Sync history: the QuickBooks documents Crossly posted or will post, newest first, with status and error. Page with &#x60;cursor&#x60;.
[**listIntegrationQuickbookTaxCodes**](IntegrationsApi.md#listIntegrationQuickbookTaxCodes) | **GET** /v1/integrations/quickbooks/tax-codes | The QuickBooks company&#39;s tax codes (companies outside the US pick the exempt one every line carries).
[**listIntegrationSentryActions**](IntegrationsApi.md#listIntegrationSentryActions) | **GET** /v1/integrations/sentry/actions | The Sentry Alert Action log: each alert event Crossly acted on and what it did.
[**listIntegrationSentryLinks**](IntegrationsApi.md#listIntegrationSentryLinks) | **GET** /v1/integrations/sentry/links | Sentry issues linked to the store&#39;s listings, orders and workflow runs.
[**listIntegrationSupabaseProjects**](IntegrationsApi.md#listIntegrationSupabaseProjects) | **GET** /v1/integrations/supabase/projects | The connected Supabase account&#39;s projects (ref, name, region, status), to pick one.
[**listNotificationIntegrations**](IntegrationsApi.md#listNotificationIntegrations) | **GET** /v1/notification-integrations | Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.
[**listPrintMailCredentials**](IntegrationsApi.md#listPrintMailCredentials) | **GET** /v1/print-mail/credentials | The store&#39;s Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.
[**updateCrmIntegration**](IntegrationsApi.md#updateCrmIntegration) | **PATCH** /v1/crm/integrations/{id} | Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.
[**updateDesignTool**](IntegrationsApi.md#updateDesignTool) | **PUT** /v1/design-tools/{tool} | Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).
[**updateDiscordAlert**](IntegrationsApi.md#updateDiscordAlert) | **PATCH** /v1/discord/alerts | Which alerts reach you in Discord, and instant or one daily summary at an hour of your timezone.
[**updateEmailProvider**](IntegrationsApi.md#updateEmailProvider) | **PATCH** /v1/email-providers/{id} | Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.
[**updateIntegrationLinear**](IntegrationsApi.md#updateIntegrationLinear) | **PATCH** /v1/integrations/linear | Set the team issues are filed in (&#x60;teamId&#x60;, null stops automatic issues), the project and labels, and which store events file an issue (&#x60;events&#x60;).
[**updateIntegrationNotionPage**](IntegrationsApi.md#updateIntegrationNotionPage) | **PUT** /v1/integrations/notion/page | Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.
[**updateIntegrationNotionSetting**](IntegrationsApi.md#updateIntegrationNotionSetting) | **PATCH** /v1/integrations/notion/settings | Turn the optional Crossly Listings database on or off.
[**updateIntegrationQuickbookSetting**](IntegrationsApi.md#updateIntegrationQuickbookSetting) | **PATCH** /v1/integrations/quickbooks/settings | Change the sync settings: summary or per-order mode, start date, time zone, clearing account mode, COGS posting, the account mapping (role → QuickBooks account id) and the tax code.
[**updateIntegrationSlack**](IntegrationsApi.md#updateIntegrationSlack) | **PATCH** /v1/integrations/slack/{id} | Set the channel Crossly posts to (&#x60;channelId&#x60;, null to stop) and which events it posts (&#x60;notify&#x60;).
[**updateIntegrationSupabaseProject**](IntegrationsApi.md#updateIntegrationSupabaseProject) | **PUT** /v1/integrations/supabase/project | Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.
[**updateNotificationIntegration**](IntegrationsApi.md#updateNotificationIntegration) | **PATCH** /v1/notification-integrations/{id} | Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.
[**updatePrintMailCredential**](IntegrationsApi.md#updatePrintMailCredential) | **PATCH** /v1/print-mail/credentials/{id} | Change a print and mail account: label, return address, per-piece prices (cents per format).


<a name="createCrmIntegration"></a>
# **createCrmIntegration**
> CreateCrmIntegrationResponse createCrmIntegration(createCrmIntegrationRequest)

Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val createCrmIntegrationRequest : CreateCrmIntegrationRequest =  // CreateCrmIntegrationRequest | 
try {
    val result : CreateCrmIntegrationResponse = apiInstance.createCrmIntegration(createCrmIntegrationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createCrmIntegration")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createCrmIntegration")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCrmIntegrationRequest** | **CreateCrmIntegrationRequest**|  | [optional]

### Return type

**CreateCrmIntegrationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createCrmIntegrationTest"></a>
# **createCrmIntegrationTest**
> CreateCrmIntegrationTestResponse createCrmIntegrationTest(id)

Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateCrmIntegrationTestResponse = apiInstance.createCrmIntegrationTest(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createCrmIntegrationTest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createCrmIntegrationTest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateCrmIntegrationTestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createDesignToolImport"></a>
# **createDesignToolImport**
> CreateDesignToolImportResponse createDesignToolImport(createDesignToolImportRequest)

Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val createDesignToolImportRequest : CreateDesignToolImportRequest =  // CreateDesignToolImportRequest | 
try {
    val result : CreateDesignToolImportResponse = apiInstance.createDesignToolImport(createDesignToolImportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createDesignToolImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createDesignToolImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createDesignToolImportRequest** | **CreateDesignToolImportRequest**|  | [optional]

### Return type

**CreateDesignToolImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createEmailProvider"></a>
# **createEmailProvider**
> CreateEmailProviderResponse createEmailProvider(createEmailProviderRequest)

Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val createEmailProviderRequest : CreateEmailProviderRequest =  // CreateEmailProviderRequest | 
try {
    val result : CreateEmailProviderResponse = apiInstance.createEmailProvider(createEmailProviderRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createEmailProvider")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createEmailProvider")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createEmailProviderRequest** | **CreateEmailProviderRequest**|  | [optional]

### Return type

**CreateEmailProviderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createEmailProviderTest"></a>
# **createEmailProviderTest**
> CreateEmailProviderTestResponse createEmailProviderTest(id, createEmailProviderTestRequest)

Send a real test email through the sender; the result is one sanitized line.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createEmailProviderTestRequest : CreateEmailProviderTestRequest =  // CreateEmailProviderTestRequest | 
try {
    val result : CreateEmailProviderTestResponse = apiInstance.createEmailProviderTest(id, createEmailProviderTestRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createEmailProviderTest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createEmailProviderTest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createEmailProviderTestRequest** | **CreateEmailProviderTestRequest**|  | [optional]

### Return type

**CreateEmailProviderTestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createEmailProviderWebhookUrl"></a>
# **createEmailProviderWebhookUrl**
> CreateEmailProviderWebhookUrlResponse createEmailProviderWebhookUrl(id)

Make a new event webhook URL for the sender (the old one stops working). It is returned once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateEmailProviderWebhookUrlResponse = apiInstance.createEmailProviderWebhookUrl(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createEmailProviderWebhookUrl")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createEmailProviderWebhookUrl")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateEmailProviderWebhookUrlResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createIntegrationLinearIssue"></a>
# **createIntegrationLinearIssue**
> CreateIntegrationLinearIssueResponse createIntegrationLinearIssue(createIntegrationLinearIssueRequest)

Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection&#39;s team (or &#x60;teamId&#x60;). The body links back to the record in Crossly.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val createIntegrationLinearIssueRequest : CreateIntegrationLinearIssueRequest =  // CreateIntegrationLinearIssueRequest | 
try {
    val result : CreateIntegrationLinearIssueResponse = apiInstance.createIntegrationLinearIssue(createIntegrationLinearIssueRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationLinearIssue")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationLinearIssue")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createIntegrationLinearIssueRequest** | **CreateIntegrationLinearIssueRequest**|  | [optional]

### Return type

**CreateIntegrationLinearIssueResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createIntegrationNotionConnectUrl"></a>
# **createIntegrationNotionConnectUrl**
> IntegrationResponse createIntegrationNotionConnectUrl()

The Notion consent URL to open in a browser. Share one page in Notion&#39;s picker; Crossly makes its databases there.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : IntegrationResponse = apiInstance.createIntegrationNotionConnectUrl()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationNotionConnectUrl")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationNotionConnectUrl")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**IntegrationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createIntegrationNotionSync"></a>
# **createIntegrationNotionSync**
> IntegrationResponse2 createIntegrationNotionSync()

Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : IntegrationResponse2 = apiInstance.createIntegrationNotionSync()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationNotionSync")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationNotionSync")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**IntegrationResponse2**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createIntegrationQuickbookAccountDefault"></a>
# **createIntegrationQuickbookAccountDefault**
> CreateIntegrationQuickbookStartResponse createIntegrationQuickbookAccountDefault()

Create the default accounts and items the company is missing (Marketplace Sales, Marketplace Fees, …) and map them.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : CreateIntegrationQuickbookStartResponse = apiInstance.createIntegrationQuickbookAccountDefault()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationQuickbookAccountDefault")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationQuickbookAccountDefault")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateIntegrationQuickbookStartResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createIntegrationQuickbookConnectUrl"></a>
# **createIntegrationQuickbookConnectUrl**
> IntegrationResponse createIntegrationQuickbookConnectUrl()

Intuit&#39;s consent URL to open in a browser. Connecting lands on the QuickBooks settings page.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : IntegrationResponse = apiInstance.createIntegrationQuickbookConnectUrl()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationQuickbookConnectUrl")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationQuickbookConnectUrl")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**IntegrationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createIntegrationQuickbookDocRepost"></a>
# **createIntegrationQuickbookDocRepost**
> CreateIntegrationQuickbookDocRepostResponse createIntegrationQuickbookDocRepost(id)

Post a failed document, or one deleted or voided in QuickBooks, again (queued with the next sync).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateIntegrationQuickbookDocRepostResponse = apiInstance.createIntegrationQuickbookDocRepost(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationQuickbookDocRepost")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationQuickbookDocRepost")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateIntegrationQuickbookDocRepostResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createIntegrationQuickbookStart"></a>
# **createIntegrationQuickbookStart**
> CreateIntegrationQuickbookStartResponse createIntegrationQuickbookStart()

Start syncing with the current settings: posts every sale since the start date, then keeps posting daily.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : CreateIntegrationQuickbookStartResponse = apiInstance.createIntegrationQuickbookStart()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationQuickbookStart")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationQuickbookStart")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateIntegrationQuickbookStartResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createIntegrationQuickbookSync"></a>
# **createIntegrationQuickbookSync**
> IntegrationResponse2 createIntegrationQuickbookSync()

Sync now: queue a sync (new sales and refunds assigned and posted, failed documents retried).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : IntegrationResponse2 = apiInstance.createIntegrationQuickbookSync()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationQuickbookSync")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationQuickbookSync")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**IntegrationResponse2**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createIntegrationSlackTest"></a>
# **createIntegrationSlackTest**
> CreateIntegrationSlackTestResponse createIntegrationSlackTest(id)

Post a test message to the chosen channel.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateIntegrationSlackTestResponse = apiInstance.createIntegrationSlackTest(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationSlackTest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationSlackTest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateIntegrationSlackTestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createIntegrationSupabaseConnectUrl"></a>
# **createIntegrationSupabaseConnectUrl**
> IntegrationResponse createIntegrationSupabaseConnectUrl()

The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : IntegrationResponse = apiInstance.createIntegrationSupabaseConnectUrl()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationSupabaseConnectUrl")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationSupabaseConnectUrl")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**IntegrationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createIntegrationSupabaseSync"></a>
# **createIntegrationSupabaseSync**
> IntegrationResponse2 createIntegrationSupabaseSync()

Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : IntegrationResponse2 = apiInstance.createIntegrationSupabaseSync()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createIntegrationSupabaseSync")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createIntegrationSupabaseSync")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**IntegrationResponse2**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createNotificationIntegration"></a>
# **createNotificationIntegration**
> CreateNotificationIntegrationResponse createNotificationIntegration(createNotificationIntegrationRequest)

Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val createNotificationIntegrationRequest : CreateNotificationIntegrationRequest =  // CreateNotificationIntegrationRequest | 
try {
    val result : CreateNotificationIntegrationResponse = apiInstance.createNotificationIntegration(createNotificationIntegrationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createNotificationIntegration")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createNotificationIntegration")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createNotificationIntegrationRequest** | **CreateNotificationIntegrationRequest**|  |

### Return type

**CreateNotificationIntegrationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createNotificationIntegrationTest"></a>
# **createNotificationIntegrationTest**
> CreateNotificationIntegrationTestResponse createNotificationIntegrationTest(id)

Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateNotificationIntegrationTestResponse = apiInstance.createNotificationIntegrationTest(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createNotificationIntegrationTest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createNotificationIntegrationTest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateNotificationIntegrationTestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createNotifyAction"></a>
# **createNotifyAction**
> CreateNotifyActionResponse createNotifyAction(tokenObject)

Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val tokenObject : TokenObject =  // TokenObject | 
try {
    val result : CreateNotifyActionResponse = apiInstance.createNotifyAction(tokenObject)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createNotifyAction")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createNotifyAction")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tokenObject** | **TokenObject**|  |

### Return type

**CreateNotifyActionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPrintMailCredential"></a>
# **createPrintMailCredential**
> CreatePrintMailCredentialResponse createPrintMailCredential(createPrintMailCredentialRequest)

Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val createPrintMailCredentialRequest : CreatePrintMailCredentialRequest =  // CreatePrintMailCredentialRequest | 
try {
    val result : CreatePrintMailCredentialResponse = apiInstance.createPrintMailCredential(createPrintMailCredentialRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createPrintMailCredential")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createPrintMailCredential")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPrintMailCredentialRequest** | **CreatePrintMailCredentialRequest**|  | [optional]

### Return type

**CreatePrintMailCredentialResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPrintMailCredentialTest"></a>
# **createPrintMailCredentialTest**
> CreatePrintMailCredentialTestResponse createPrintMailCredentialTest(createPrintMailCredentialTestRequest)

Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val createPrintMailCredentialTestRequest : CreatePrintMailCredentialTestRequest =  // CreatePrintMailCredentialTestRequest | 
try {
    val result : CreatePrintMailCredentialTestResponse = apiInstance.createPrintMailCredentialTest(createPrintMailCredentialTestRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createPrintMailCredentialTest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createPrintMailCredentialTest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPrintMailCredentialTestRequest** | **CreatePrintMailCredentialTestRequest**|  | [optional]

### Return type

**CreatePrintMailCredentialTestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPrintMailCredentialTestById"></a>
# **createPrintMailCredentialTestById**
> CreatePrintMailCredentialTestByIdResponse createPrintMailCredentialTestById(id)

Re-check a saved Lob or PostGrid key; the result is one sanitized line.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreatePrintMailCredentialTestByIdResponse = apiInstance.createPrintMailCredentialTestById(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#createPrintMailCredentialTestById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#createPrintMailCredentialTestById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreatePrintMailCredentialTestByIdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteCrmIntegration"></a>
# **deleteCrmIntegration**
> DeleteLiveClipResponse deleteCrmIntegration(id)

Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteCrmIntegration(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteCrmIntegration")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteCrmIntegration")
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

<a name="deleteDesignTool"></a>
# **deleteDesignTool**
> DeleteLiveClipResponse deleteDesignTool(tool)

Disconnect Figma or Canva for the store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val tool : kotlin.String = tool_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteDesignTool(tool)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteDesignTool")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteDesignTool")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tool** | **kotlin.String**|  |

### Return type

**DeleteLiveClipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteDiscord"></a>
# **deleteDiscord**
> DeleteDiscordResponse deleteDiscord()

Disconnect your Discord account: alerts and store commands stop.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : DeleteDiscordResponse = apiInstance.deleteDiscord()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteDiscord")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteDiscord")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**DeleteDiscordResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteDiscordFeed"></a>
# **deleteDiscordFeed**
> DeleteLiveClipResponse deleteDiscordFeed(id)

Turn off a store feed you set up in a Discord channel.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteDiscordFeed(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteDiscordFeed")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteDiscordFeed")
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

<a name="deleteEmailProvider"></a>
# **deleteEmailProvider**
> DeleteLiveClipResponse deleteEmailProvider(id)

Disconnect an email sender. The next newest becomes the default.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteEmailProvider(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteEmailProvider")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteEmailProvider")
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

<a name="deleteIntegrationLinear"></a>
# **deleteIntegrationLinear**
> DeleteIntegrationLinearResponse deleteIntegrationLinear()

Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : DeleteIntegrationLinearResponse = apiInstance.deleteIntegrationLinear()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteIntegrationLinear")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteIntegrationLinear")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**DeleteIntegrationLinearResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteIntegrationNotion"></a>
# **deleteIntegrationNotion**
> IntegrationResponse3 deleteIntegrationNotion()

Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : IntegrationResponse3 = apiInstance.deleteIntegrationNotion()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteIntegrationNotion")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteIntegrationNotion")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**IntegrationResponse3**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteIntegrationQuickbook"></a>
# **deleteIntegrationQuickbook**
> IntegrationResponse3 deleteIntegrationQuickbook()

Disconnect QuickBooks for this store: Crossly revokes and forgets its tokens and stops posting. Posted documents stay in QuickBooks.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : IntegrationResponse3 = apiInstance.deleteIntegrationQuickbook()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteIntegrationQuickbook")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteIntegrationQuickbook")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**IntegrationResponse3**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteIntegrationSentry"></a>
# **deleteIntegrationSentry**
> DeleteIntegrationSentryResponse deleteIntegrationSentry()

Disconnect the store&#39;s Sentry integration (its tokens are deleted).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : DeleteIntegrationSentryResponse = apiInstance.deleteIntegrationSentry()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteIntegrationSentry")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteIntegrationSentry")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**DeleteIntegrationSentryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteIntegrationSentryLink"></a>
# **deleteIntegrationSentryLink**
> SuccessResponse deleteIntegrationSentryLink(id)

Unlink one Sentry issue from its Crossly record.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : SuccessResponse = apiInstance.deleteIntegrationSentryLink(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteIntegrationSentryLink")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteIntegrationSentryLink")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**SuccessResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteIntegrationSlack"></a>
# **deleteIntegrationSlack**
> OkResponse deleteIntegrationSlack(id)

Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : OkResponse = apiInstance.deleteIntegrationSlack(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteIntegrationSlack")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteIntegrationSlack")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteIntegrationSupabase"></a>
# **deleteIntegrationSupabase**
> IntegrationResponse3 deleteIntegrationSupabase()

Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : IntegrationResponse3 = apiInstance.deleteIntegrationSupabase()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteIntegrationSupabase")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteIntegrationSupabase")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**IntegrationResponse3**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteNotificationIntegration"></a>
# **deleteNotificationIntegration**
> OkResponse deleteNotificationIntegration(id)

Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteNotificationIntegration(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deleteNotificationIntegration")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deleteNotificationIntegration")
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

<a name="deletePrintMailCredential"></a>
# **deletePrintMailCredential**
> DeleteLiveClipResponse deletePrintMailCredential(id)

Remove a print and mail account.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deletePrintMailCredential(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#deletePrintMailCredential")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#deletePrintMailCredential")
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

<a name="getDesignTool"></a>
# **getDesignTool**
> GetDesignToolResponse getDesignTool(tool)

Whether Figma or Canva is connected for the store, and as whom. Never the token.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val tool : kotlin.String = tool_example // kotlin.String | 
try {
    val result : GetDesignToolResponse = apiInstance.getDesignTool(tool)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getDesignTool")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getDesignTool")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tool** | **kotlin.String**|  |

### Return type

**GetDesignToolResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getDiscord"></a>
# **getDiscord**
> GetDiscordResponse getDiscord()

Your Crossly Discord app link: Discord account, whether DMs reach you, install links, alert settings and channel feeds.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : GetDiscordResponse = apiInstance.getDiscord()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getDiscord")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getDiscord")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetDiscordResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getIntegration"></a>
# **getIntegration**
> GetIntegrationResponse getIntegration()

Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : GetIntegrationResponse = apiInstance.getIntegration()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getIntegration")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getIntegration")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetIntegrationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getIntegrationLinear"></a>
# **getIntegrationLinear**
> GetIntegrationLinearResponse getIntegrationLinear()

The store&#39;s Linear connection: workspace, team, project, labels, event toggles and status (never a token). &#x60;configured&#x60; is false when this deployment has no Linear app.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : GetIntegrationLinearResponse = apiInstance.getIntegrationLinear()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getIntegrationLinear")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getIntegrationLinear")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetIntegrationLinearResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getIntegrationNotion"></a>
# **getIntegrationNotion**
> IntegrationNotionResponse getIntegrationNotion()

The store&#39;s Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : IntegrationNotionResponse = apiInstance.getIntegrationNotion()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getIntegrationNotion")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getIntegrationNotion")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**IntegrationNotionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getIntegrationQuickbook"></a>
# **getIntegrationQuickbook**
> GetIntegrationQuickbookResponse getIntegrationQuickbook()

The store&#39;s QuickBooks Online connection: company, settings, last sync, failed and out-of-sync documents, the last error.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : GetIntegrationQuickbookResponse = apiInstance.getIntegrationQuickbook()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getIntegrationQuickbook")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getIntegrationQuickbook")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetIntegrationQuickbookResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getIntegrationSentry"></a>
# **getIntegrationSentry**
> GetIntegrationSentryResponse getIntegrationSentry()

The store&#39;s Sentry integration: configured, install link, linked org and status.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : GetIntegrationSentryResponse = apiInstance.getIntegrationSentry()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getIntegrationSentry")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getIntegrationSentry")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetIntegrationSentryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getIntegrationSlack"></a>
# **getIntegrationSlack**
> GetIntegrationSlackResponse getIntegrationSlack()

The store&#39;s Slack workspaces: channel, event toggles and status (never a token). &#x60;configured&#x60; is false when this deployment has no Slack app.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : GetIntegrationSlackResponse = apiInstance.getIntegrationSlack()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getIntegrationSlack")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getIntegrationSlack")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetIntegrationSlackResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getIntegrationSlackChannel"></a>
# **getIntegrationSlackChannel**
> GetIntegrationSlackChannelResponse getIntegrationSlackChannel(id)

Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetIntegrationSlackChannelResponse = apiInstance.getIntegrationSlackChannel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getIntegrationSlackChannel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getIntegrationSlackChannel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetIntegrationSlackChannelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getIntegrationSupabase"></a>
# **getIntegrationSupabase**
> GetIntegrationSupabaseResponse getIntegrationSupabase()

Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : GetIntegrationSupabaseResponse = apiInstance.getIntegrationSupabase()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getIntegrationSupabase")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getIntegrationSupabase")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetIntegrationSupabaseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPrintMailEstimate"></a>
# **getPrintMailEstimate**
> GetPrintMailEstimateResponse getPrintMailEstimate(lookbookId, count, credentialId, format)

Estimate a printed lookbook send: pieces × the seller&#39;s own per-piece price, per format the account&#39;s provider prints.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val lookbookId : kotlin.String = lookbookId_example // kotlin.String | 
val count : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val credentialId : kotlin.String = credentialId_example // kotlin.String | 
val format : kotlin.String = format_example // kotlin.String | 
try {
    val result : GetPrintMailEstimateResponse = apiInstance.getPrintMailEstimate(lookbookId, count, credentialId, format)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#getPrintMailEstimate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#getPrintMailEstimate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **lookbookId** | **kotlin.String**|  |
 **count** | **java.math.BigDecimal**|  |
 **credentialId** | **kotlin.String**|  | [optional]
 **format** | **kotlin.String**|  | [optional] [enum: postcard_4x6, postcard_6x9, postcard_6x11, booklet_8x5]

### Return type

**GetPrintMailEstimateResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listCrmIntegrationLogs"></a>
# **listCrmIntegrationLogs**
> ListCrmIntegrationLogsResponse listCrmIntegrationLogs(id, page, pageSize, status)

A CRM connection&#39;s delivery log, newest first, paged; filter by status.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val status : kotlin.String = status_example // kotlin.String | 
try {
    val result : ListCrmIntegrationLogsResponse = apiInstance.listCrmIntegrationLogs(id, page, pageSize, status)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listCrmIntegrationLogs")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listCrmIntegrationLogs")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]
 **status** | **kotlin.String**|  | [optional] [enum: pending, sent, failed, retrying]

### Return type

**ListCrmIntegrationLogsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listCrmIntegrations"></a>
# **listCrmIntegrations**
> ListCrmIntegrationsResponse listCrmIntegrations()

The store&#39;s CRM connections: provider, name, sync settings, health. Secrets are redacted.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : ListCrmIntegrationsResponse = apiInstance.listCrmIntegrations()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listCrmIntegrations")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listCrmIntegrations")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListCrmIntegrationsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationLinearIssues"></a>
# **listIntegrationLinearIssues**
> ListIntegrationLinearIssuesResponse listIntegrationLinearIssues(recordType, recordId, state, limit)

Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by &#x60;recordType&#x60; + &#x60;recordId&#x60;, or &#x60;state&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val recordType : kotlin.String = recordType_example // kotlin.String | 
val recordId : kotlin.String = recordId_example // kotlin.String | 
val state : kotlin.String = state_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListIntegrationLinearIssuesResponse = apiInstance.listIntegrationLinearIssues(recordType, recordId, state, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationLinearIssues")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationLinearIssues")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **recordType** | **kotlin.String**|  | [optional] [enum: connection, listing, workflow, order, inventory_item]
 **recordId** | **kotlin.String**|  | [optional]
 **state** | **kotlin.String**|  | [optional] [enum: open, resolved]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListIntegrationLinearIssuesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationLinearTeamLabels"></a>
# **listIntegrationLinearTeamLabels**
> ListIntegrationLinearTeamLabelsResponse listIntegrationLinearTeamLabels(teamId)

A Linear team&#39;s labels and the workspace&#39;s labels, for &#x60;labelIds&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val teamId : kotlin.String = teamId_example // kotlin.String | 
try {
    val result : ListIntegrationLinearTeamLabelsResponse = apiInstance.listIntegrationLinearTeamLabels(teamId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationLinearTeamLabels")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationLinearTeamLabels")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **teamId** | **kotlin.String**|  |

### Return type

**ListIntegrationLinearTeamLabelsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationLinearTeamProjects"></a>
# **listIntegrationLinearTeamProjects**
> ListIntegrationQuickbookTaxCodesResponse listIntegrationLinearTeamProjects(teamId)

A Linear team&#39;s projects, for &#x60;projectId&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val teamId : kotlin.String = teamId_example // kotlin.String | 
try {
    val result : ListIntegrationQuickbookTaxCodesResponse = apiInstance.listIntegrationLinearTeamProjects(teamId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationLinearTeamProjects")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationLinearTeamProjects")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **teamId** | **kotlin.String**|  |

### Return type

**ListIntegrationQuickbookTaxCodesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationLinearTeams"></a>
# **listIntegrationLinearTeams**
> ListIntegrationLinearTeamsResponse listIntegrationLinearTeams()

Teams in the connected Linear workspace, for &#x60;teamId&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : ListIntegrationLinearTeamsResponse = apiInstance.listIntegrationLinearTeams()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationLinearTeams")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationLinearTeams")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListIntegrationLinearTeamsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationNotionPages"></a>
# **listIntegrationNotionPages**
> ListIntegrationNotionPagesResponse listIntegrationNotionPages()

The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : ListIntegrationNotionPagesResponse = apiInstance.listIntegrationNotionPages()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationNotionPages")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationNotionPages")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListIntegrationNotionPagesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationQuickbookAccounts"></a>
# **listIntegrationQuickbookAccounts**
> ListIntegrationQuickbookAccountsResponse listIntegrationQuickbookAccounts()

The QuickBooks company&#39;s active accounts (id, name, type), for the account mapping.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : ListIntegrationQuickbookAccountsResponse = apiInstance.listIntegrationQuickbookAccounts()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationQuickbookAccounts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationQuickbookAccounts")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListIntegrationQuickbookAccountsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationQuickbookDocs"></a>
# **listIntegrationQuickbookDocs**
> ListIntegrationQuickbookDocsResponse listIntegrationQuickbookDocs(status, limit, cursor)

Sync history: the QuickBooks documents Crossly posted or will post, newest first, with status and error. Page with &#x60;cursor&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val status : kotlin.String = status_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val cursor : kotlin.String = cursor_example // kotlin.String | 
try {
    val result : ListIntegrationQuickbookDocsResponse = apiInstance.listIntegrationQuickbookDocs(status, limit, cursor)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationQuickbookDocs")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationQuickbookDocs")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**|  | [optional] [enum: pending, failed, posted, deleted_in_qbo]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **cursor** | **kotlin.String**|  | [optional]

### Return type

**ListIntegrationQuickbookDocsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationQuickbookTaxCodes"></a>
# **listIntegrationQuickbookTaxCodes**
> ListIntegrationQuickbookTaxCodesResponse listIntegrationQuickbookTaxCodes()

The QuickBooks company&#39;s tax codes (companies outside the US pick the exempt one every line carries).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : ListIntegrationQuickbookTaxCodesResponse = apiInstance.listIntegrationQuickbookTaxCodes()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationQuickbookTaxCodes")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationQuickbookTaxCodes")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListIntegrationQuickbookTaxCodesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationSentryActions"></a>
# **listIntegrationSentryActions**
> ListIntegrationSentryActionsResponse listIntegrationSentryActions()

The Sentry Alert Action log: each alert event Crossly acted on and what it did.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : ListIntegrationSentryActionsResponse = apiInstance.listIntegrationSentryActions()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationSentryActions")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationSentryActions")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListIntegrationSentryActionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationSentryLinks"></a>
# **listIntegrationSentryLinks**
> ListIntegrationSentryLinksResponse listIntegrationSentryLinks(recordType, recordId, limit)

Sentry issues linked to the store&#39;s listings, orders and workflow runs.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val recordType : kotlin.String = recordType_example // kotlin.String | 
val recordId : kotlin.String = recordId_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListIntegrationSentryLinksResponse = apiInstance.listIntegrationSentryLinks(recordType, recordId, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationSentryLinks")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationSentryLinks")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **recordType** | **kotlin.String**|  | [optional] [enum: listing, workflow_run, order]
 **recordId** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListIntegrationSentryLinksResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listIntegrationSupabaseProjects"></a>
# **listIntegrationSupabaseProjects**
> ListIntegrationSupabaseProjectsResponse listIntegrationSupabaseProjects()

The connected Supabase account&#39;s projects (ref, name, region, status), to pick one.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : ListIntegrationSupabaseProjectsResponse = apiInstance.listIntegrationSupabaseProjects()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listIntegrationSupabaseProjects")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listIntegrationSupabaseProjects")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListIntegrationSupabaseProjectsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listNotificationIntegrations"></a>
# **listNotificationIntegrations**
> ListNotificationIntegrationsResponse listNotificationIntegrations()

Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : ListNotificationIntegrationsResponse = apiInstance.listNotificationIntegrations()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listNotificationIntegrations")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listNotificationIntegrations")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListNotificationIntegrationsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPrintMailCredentials"></a>
# **listPrintMailCredentials**
> ListPrintMailCredentialsResponse listPrintMailCredentials()

The store&#39;s Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
try {
    val result : ListPrintMailCredentialsResponse = apiInstance.listPrintMailCredentials()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#listPrintMailCredentials")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#listPrintMailCredentials")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListPrintMailCredentialsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateCrmIntegration"></a>
# **updateCrmIntegration**
> CreateCrmIntegrationResponse updateCrmIntegration(id, updateCrmIntegrationRequest)

Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateCrmIntegrationRequest : UpdateCrmIntegrationRequest =  // UpdateCrmIntegrationRequest | 
try {
    val result : CreateCrmIntegrationResponse = apiInstance.updateCrmIntegration(id, updateCrmIntegrationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateCrmIntegration")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateCrmIntegration")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateCrmIntegrationRequest** | **UpdateCrmIntegrationRequest**|  | [optional]

### Return type

**CreateCrmIntegrationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateDesignTool"></a>
# **updateDesignTool**
> UpdateDesignToolResponse updateDesignTool(tool, tokenObject)

Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val tool : kotlin.String = tool_example // kotlin.String | 
val tokenObject : TokenObject =  // TokenObject | 
try {
    val result : UpdateDesignToolResponse = apiInstance.updateDesignTool(tool, tokenObject)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateDesignTool")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateDesignTool")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tool** | **kotlin.String**|  |
 **tokenObject** | **TokenObject**|  | [optional]

### Return type

**UpdateDesignToolResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateDiscordAlert"></a>
# **updateDiscordAlert**
> UpdateDiscordAlertResponse updateDiscordAlert(updateDiscordAlertRequest)

Which alerts reach you in Discord, and instant or one daily summary at an hour of your timezone.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val updateDiscordAlertRequest : UpdateDiscordAlertRequest =  // UpdateDiscordAlertRequest | 
try {
    val result : UpdateDiscordAlertResponse = apiInstance.updateDiscordAlert(updateDiscordAlertRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateDiscordAlert")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateDiscordAlert")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateDiscordAlertRequest** | **UpdateDiscordAlertRequest**|  | [optional]

### Return type

**UpdateDiscordAlertResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateEmailProvider"></a>
# **updateEmailProvider**
> UpdateEmailProviderResponse updateEmailProvider(id, updateEmailProviderRequest)

Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateEmailProviderRequest : UpdateEmailProviderRequest =  // UpdateEmailProviderRequest | 
try {
    val result : UpdateEmailProviderResponse = apiInstance.updateEmailProvider(id, updateEmailProviderRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateEmailProvider")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateEmailProvider")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateEmailProviderRequest** | **UpdateEmailProviderRequest**|  | [optional]

### Return type

**UpdateEmailProviderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateIntegrationLinear"></a>
# **updateIntegrationLinear**
> UpdateIntegrationLinearResponse updateIntegrationLinear(updateIntegrationLinearRequest)

Set the team issues are filed in (&#x60;teamId&#x60;, null stops automatic issues), the project and labels, and which store events file an issue (&#x60;events&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val updateIntegrationLinearRequest : UpdateIntegrationLinearRequest =  // UpdateIntegrationLinearRequest | 
try {
    val result : UpdateIntegrationLinearResponse = apiInstance.updateIntegrationLinear(updateIntegrationLinearRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateIntegrationLinear")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateIntegrationLinear")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateIntegrationLinearRequest** | **UpdateIntegrationLinearRequest**|  | [optional]

### Return type

**UpdateIntegrationLinearResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateIntegrationNotionPage"></a>
# **updateIntegrationNotionPage**
> IntegrationNotionResponse updateIntegrationNotionPage(updateIntegrationNotionPageRequest)

Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val updateIntegrationNotionPageRequest : UpdateIntegrationNotionPageRequest =  // UpdateIntegrationNotionPageRequest | 
try {
    val result : IntegrationNotionResponse = apiInstance.updateIntegrationNotionPage(updateIntegrationNotionPageRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateIntegrationNotionPage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateIntegrationNotionPage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateIntegrationNotionPageRequest** | **UpdateIntegrationNotionPageRequest**|  | [optional]

### Return type

**IntegrationNotionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateIntegrationNotionSetting"></a>
# **updateIntegrationNotionSetting**
> IntegrationNotionResponse updateIntegrationNotionSetting(updateIntegrationNotionSettingRequest)

Turn the optional Crossly Listings database on or off.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val updateIntegrationNotionSettingRequest : UpdateIntegrationNotionSettingRequest =  // UpdateIntegrationNotionSettingRequest | 
try {
    val result : IntegrationNotionResponse = apiInstance.updateIntegrationNotionSetting(updateIntegrationNotionSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateIntegrationNotionSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateIntegrationNotionSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateIntegrationNotionSettingRequest** | **UpdateIntegrationNotionSettingRequest**|  | [optional]

### Return type

**IntegrationNotionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateIntegrationQuickbookSetting"></a>
# **updateIntegrationQuickbookSetting**
> GetIntegrationQuickbookResponse updateIntegrationQuickbookSetting(updateIntegrationQuickbookSettingRequest)

Change the sync settings: summary or per-order mode, start date, time zone, clearing account mode, COGS posting, the account mapping (role → QuickBooks account id) and the tax code.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val updateIntegrationQuickbookSettingRequest : UpdateIntegrationQuickbookSettingRequest =  // UpdateIntegrationQuickbookSettingRequest | 
try {
    val result : GetIntegrationQuickbookResponse = apiInstance.updateIntegrationQuickbookSetting(updateIntegrationQuickbookSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateIntegrationQuickbookSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateIntegrationQuickbookSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateIntegrationQuickbookSettingRequest** | **UpdateIntegrationQuickbookSettingRequest**|  | [optional]

### Return type

**GetIntegrationQuickbookResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateIntegrationSlack"></a>
# **updateIntegrationSlack**
> UpdateIntegrationSlackResponse updateIntegrationSlack(id, updateIntegrationSlackRequest)

Set the channel Crossly posts to (&#x60;channelId&#x60;, null to stop) and which events it posts (&#x60;notify&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateIntegrationSlackRequest : UpdateIntegrationSlackRequest =  // UpdateIntegrationSlackRequest | 
try {
    val result : UpdateIntegrationSlackResponse = apiInstance.updateIntegrationSlack(id, updateIntegrationSlackRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateIntegrationSlack")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateIntegrationSlack")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateIntegrationSlackRequest** | **UpdateIntegrationSlackRequest**|  | [optional]

### Return type

**UpdateIntegrationSlackResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateIntegrationSupabaseProject"></a>
# **updateIntegrationSupabaseProject**
> GetIntegrationSupabaseResponse updateIntegrationSupabaseProject(updateIntegrationSupabaseProjectRequest)

Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val updateIntegrationSupabaseProjectRequest : UpdateIntegrationSupabaseProjectRequest =  // UpdateIntegrationSupabaseProjectRequest | 
try {
    val result : GetIntegrationSupabaseResponse = apiInstance.updateIntegrationSupabaseProject(updateIntegrationSupabaseProjectRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateIntegrationSupabaseProject")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateIntegrationSupabaseProject")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateIntegrationSupabaseProjectRequest** | **UpdateIntegrationSupabaseProjectRequest**|  | [optional]

### Return type

**GetIntegrationSupabaseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateNotificationIntegration"></a>
# **updateNotificationIntegration**
> OkResponse updateNotificationIntegration(id, updateNotificationIntegrationRequest)

Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateNotificationIntegrationRequest : UpdateNotificationIntegrationRequest =  // UpdateNotificationIntegrationRequest | 
try {
    val result : OkResponse = apiInstance.updateNotificationIntegration(id, updateNotificationIntegrationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updateNotificationIntegration")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updateNotificationIntegration")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateNotificationIntegrationRequest** | **UpdateNotificationIntegrationRequest**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePrintMailCredential"></a>
# **updatePrintMailCredential**
> CreatePrintMailCredentialResponse updatePrintMailCredential(id, updatePrintMailCredentialRequest)

Change a print and mail account: label, return address, per-piece prices (cents per format).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = IntegrationsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updatePrintMailCredentialRequest : UpdatePrintMailCredentialRequest =  // UpdatePrintMailCredentialRequest | 
try {
    val result : CreatePrintMailCredentialResponse = apiInstance.updatePrintMailCredential(id, updatePrintMailCredentialRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling IntegrationsApi#updatePrintMailCredential")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling IntegrationsApi#updatePrintMailCredential")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updatePrintMailCredentialRequest** | **UpdatePrintMailCredentialRequest**|  | [optional]

### Return type

**CreatePrintMailCredentialResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


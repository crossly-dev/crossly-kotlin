# StorefrontApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createStorefrontConsignmentConsignor**](StorefrontApi.md#createStorefrontConsignmentConsignor) | **POST** /v1/storefront/consignment/consignors | Add a consignor and their first agreement (the store’s default terms unless &#x60;agreement&#x60; is sent). A Stripe Connect payout method needs their &#x60;stripeAccountId&#x60;.
[**createStorefrontConsignmentConsignorAgreement**](StorefrontApi.md#createStorefrontConsignmentConsignorAgreement) | **POST** /v1/storefront/consignment/consignors/{id}/agreements | A new agreement for a consignor (new terms, or their signature: &#x60;signed&#x60; + &#x60;signatureName&#x60;). Items taken in from now on use it; items already in keep the split they came in on.
[**createStorefrontConsignmentConsignorItem**](StorefrontApi.md#createStorefrontConsignmentConsignorItem) | **POST** /v1/storefront/consignment/consignors/{id}/items | Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).
[**createStorefrontConsignmentConsignorPayout**](StorefrontApi.md#createStorefrontConsignmentConsignorPayout) | **POST** /v1/storefront/consignment/consignors/{id}/payouts | Mark money paid to a consignor (&#x60;amountCents&#x60;, at most what is owed). &#x60;method&#x60; manual (default) or stripe_connect_transfer with the &#x60;stripeTransferId&#x60; you made.
[**createStorefrontConsignmentIntakeAccept**](StorefrontApi.md#createStorefrontConsignmentIntakeAccept) | **POST** /v1/storefront/consignment/intakes/{id}/accept | Accept a lot into inventory: one item per &#x60;items&#x60; entry (else &#x60;itemCount&#x60; items from the description), for &#x60;consignorId&#x60; or a new consignor from the sender. Items with photos get a Magic List AI draft (&#x60;magicDraft&#x60;, default true); nothing is published.
[**createStorefrontConsignmentIntakeDecline**](StorefrontApi.md#createStorefrontConsignmentIntakeDecline) | **POST** /v1/storefront/consignment/intakes/{id}/decline | Decline a lot, with an optional &#x60;reason&#x60;.
[**createStorefrontConsignmentItemResolve**](StorefrontApi.md#createStorefrontConsignmentItemResolve) | **POST** /v1/storefront/consignment/items/{id}/resolve | Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).
[**createStorefrontHighlight**](StorefrontApi.md#createStorefrontHighlight) | **POST** /v1/storefront/highlights | Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.
[**createStorefrontHighlightItem**](StorefrontApi.md#createStorefrontHighlightItem) | **POST** /v1/storefront/highlights/{id}/items | Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.
[**createStorefrontProfileSuggestShelve**](StorefrontApi.md#createStorefrontProfileSuggestShelve) | **POST** /v1/storefront/profile/suggest-shelves | Profile shelves proposed from your top tags and categories (not saved).
[**createStorefrontReviewImport**](StorefrontApi.md#createStorefrontReviewImport) | **POST** /v1/storefront/reviews/import | Copy new feedback from eBay and Etsy now (or just &#x60;platform&#x60;). Each result says how many were added and updated, or why it did not run (not connected, already running).
[**createStorefrontReviewReply**](StorefrontApi.md#createStorefrontReviewReply) | **POST** /v1/storefront/reviews/{id}/reply | Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.
[**createStorefrontReviewSuggestReply**](StorefrontApi.md#createStorefrontReviewSuggestReply) | **POST** /v1/storefront/reviews/{id}/suggest-reply | Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.
[**createStorefrontSection**](StorefrontApi.md#createStorefrontSection) | **POST** /v1/storefront/sections | Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.
[**createStorefrontSitePost**](StorefrontApi.md#createStorefrontSitePost) | **POST** /v1/storefront/site/posts | Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.
[**createStorefrontSitePostPublish**](StorefrontApi.md#createStorefrontSitePostPublish) | **POST** /v1/storefront/site/posts/{id}/publish | Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.
[**createStorefrontSitePostUnpublish**](StorefrontApi.md#createStorefrontSitePostUnpublish) | **POST** /v1/storefront/site/posts/{id}/unpublish | Take a Journal post down (its draft is kept).
[**createStorefrontSitePreview**](StorefrontApi.md#createStorefrontSitePreview) | **POST** /v1/storefront/site/preview | Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).
[**createStorefrontSitePublish**](StorefrontApi.md#createStorefrontSitePublish) | **POST** /v1/storefront/site/publish | Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).
[**createStorefrontSiteResolve**](StorefrontApi.md#createStorefrontSiteResolve) | **POST** /v1/storefront/site/resolve | The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.
[**createStorefrontSiteStarter**](StorefrontApi.md#createStorefrontSiteStarter) | **POST** /v1/storefront/site/starter | Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.
[**createStorefrontSiteSuggest**](StorefrontApi.md#createStorefrontSiteSuggest) | **POST** /v1/storefront/site/suggest | Auto-build: website sections proposed from your top tags and categories (not saved).
[**createStorefrontSiteVersionRestore**](StorefrontApi.md#createStorefrontSiteVersionRestore) | **POST** /v1/storefront/site/versions/{id}/restore | Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.
[**createStorefrontTradeSitePublish**](StorefrontApi.md#createStorefrontTradeSitePublish) | **POST** /v1/storefront/trade-site/publish | Publish the trade site draft (a version is kept).
[**createStorefrontTradeSiteResolve**](StorefrontApi.md#createStorefrontTradeSiteResolve) | **POST** /v1/storefront/trade-site/resolve | The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.
[**createStorefrontTradeSiteStarter**](StorefrontApi.md#createStorefrontTradeSiteStarter) | **POST** /v1/storefront/trade-site/starter | Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.
[**createStorefrontTradeSiteSuggest**](StorefrontApi.md#createStorefrontTradeSiteSuggest) | **POST** /v1/storefront/trade-site/suggest | Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.
[**deleteStorefrontHighlight**](StorefrontApi.md#deleteStorefrontHighlight) | **DELETE** /v1/storefront/highlights/{id} | Delete a highlight and its saved stories. The original stories are unaffected.
[**deleteStorefrontHighlightItem**](StorefrontApi.md#deleteStorefrontHighlightItem) | **DELETE** /v1/storefront/highlights/{id}/items/{itemId} | Remove one saved story from a highlight.
[**deleteStorefrontSection**](StorefrontApi.md#deleteStorefrontSection) | **DELETE** /v1/storefront/sections/{id} | Remove a section. Listings on a removed shelf stay live.
[**deleteStorefrontSitePost**](StorefrontApi.md#deleteStorefrontSitePost) | **DELETE** /v1/storefront/site/posts/{id} | Delete a Journal post.
[**getStorefront**](StorefrontApi.md#getStorefront) | **GET** /v1/storefront | Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.
[**getStorefrontConsignmentConsignor**](StorefrontApi.md#getStorefrontConsignmentConsignor) | **GET** /v1/storefront/consignment/consignors/{id} | One consignor: their agreements (newest &#x3D; current), items (active, sold, ended, with share and due date) and payouts.
[**getStorefrontConsignmentConsignorStatement**](StorefrontApi.md#getStorefrontConsignmentConsignorStatement) | **GET** /v1/storefront/consignment/consignors/{id}/statement | A consignor’s statement for &#x60;month&#x60; (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.
[**getStorefrontConsignmentNeedsYou**](StorefrontApi.md#getStorefrontConsignmentNeedsYou) | **GET** /v1/storefront/consignment/needs-you | What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).
[**getStorefrontConsignmentSetting**](StorefrontApi.md#getStorefrontConsignmentSetting) | **GET** /v1/storefront/consignment/settings | Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).
[**getStorefrontMerch**](StorefrontApi.md#getStorefrontMerch) | **GET** /v1/storefront/merch | Your store&#39;s live listings by tag, category, condition and brand, with the price range: what product sources can select.
[**getStorefrontProfile**](StorefrontApi.md#getStorefrontProfile) | **GET** /v1/storefront/profile | Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.
[**getStorefrontReviewSummary**](StorefrontApi.md#getStorefrontReviewSummary) | **GET** /v1/storefront/reviews/summary | The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.
[**getStorefrontShipping**](StorefrontApi.md#getStorefrontShipping) | **GET** /v1/storefront/shipping | Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).
[**getStorefrontSite**](StorefrontApi.md#getStorefrontSite) | **GET** /v1/storefront/site | Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.
[**getStorefrontSitePost**](StorefrontApi.md#getStorefrontSitePost) | **GET** /v1/storefront/site/posts/{id} | One Journal post: its draft, what is live, status and dates.
[**getStorefrontTradeSite**](StorefrontApi.md#getStorefrontTradeSite) | **GET** /v1/storefront/trade-site | Your store&#39;s trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).
[**listStorefrontConsignmentConsignors**](StorefrontApi.md#listStorefrontConsignmentConsignors) | **GET** /v1/storefront/consignment/consignors | Your consignors with items, sold and owed (cents). Filters: &#x60;q&#x60; (name, email, phone), &#x60;status&#x60; (active | archived | all), &#x60;owed&#x60; (owed | all), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**listStorefrontConsignmentIntakes**](StorefrontApi.md#listStorefrontConsignmentIntakes) | **GET** /v1/storefront/consignment/intakes | Lots sent through your public Consign with us page. &#x60;status&#x60; pending (default) | accepted | declined | all, &#x60;page&#x60;, &#x60;pageSize&#x60;.
[**listStorefrontHighlights**](StorefrontApi.md#listStorefrontHighlights) | **GET** /v1/storefront/highlights | Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.
[**listStorefrontReviews**](StorefrontApi.md#listStorefrontReviews) | **GET** /v1/storefront/reviews | Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: &#x60;q&#x60; (text or item), &#x60;source&#x60; (crossly | ebay | etsy | all), &#x60;rating&#x60; (1-5 | all), &#x60;reply&#x60; (needs | replied | all), &#x60;visibility&#x60; (shown | hidden | featured | all), &#x60;sort&#x60; (newest | oldest | lowest | highest), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**listStorefrontSections**](StorefrontApi.md#listStorefrontSections) | **GET** /v1/storefront/sections | Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.
[**listStorefrontSitePosts**](StorefrontApi.md#listStorefrontSitePosts) | **GET** /v1/storefront/site/posts | Your website&#39;s Journal posts (drafts and published), newest change first.
[**listStorefrontSiteVersions**](StorefrontApi.md#listStorefrontSiteVersions) | **GET** /v1/storefront/site/versions | Saved versions of the website, newest first (publish, restore and template points; up to 30).
[**listStorefrontStoryArchive**](StorefrontApi.md#listStorefrontStoryArchive) | **GET** /v1/storefront/stories/archive | Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before &#x3D; meta.nextCursor of the previous page.
[**updateStorefront**](StorefrontApi.md#updateStorefront) | **PUT** /v1/storefront | Update your storefront design. Omitted fields are unchanged, null clears. published&#x3D;false keeps the design as a draft and buyers see the standard storefront.
[**updateStorefrontConsignmentConsignor**](StorefrontApi.md#updateStorefrontConsignmentConsignor) | **PATCH** /v1/storefront/consignment/consignors/{id} | Change a consignor’s contact, payout method, notes or default split, or archive them (&#x60;archived: true&#x60;).
[**updateStorefrontConsignmentSetting**](StorefrontApi.md#updateStorefrontConsignmentSetting) | **PATCH** /v1/storefront/consignment/settings | Change the consignment settings: &#x60;accepting&#x60;, &#x60;showOnProfile&#x60;, &#x60;intro&#x60;, &#x60;terms&#x60; { splitBps, minPriceCents, durationDays, unsoldAction }.
[**updateStorefrontHighlight**](StorefrontApi.md#updateStorefrontHighlight) | **PATCH** /v1/storefront/highlights/{id} | Rename a highlight or change its cover (coverUrl null &#x3D; use the first story).
[**updateStorefrontHighlightItemOrder**](StorefrontApi.md#updateStorefrontHighlightItemOrder) | **PUT** /v1/storefront/highlights/{id}/items/order | Set the order of a highlight’s saved stories: every item id, first to last.
[**updateStorefrontHighlightOrder**](StorefrontApi.md#updateStorefrontHighlightOrder) | **PUT** /v1/storefront/highlights/order | Set the highlight order in one call: every highlight id, first to last.
[**updateStorefrontProfile**](StorefrontApi.md#updateStorefrontProfile) | **PUT** /v1/storefront/profile | Replace your shop profile (a complete ShopProfile). Saved straight away.
[**updateStorefrontReview**](StorefrontApi.md#updateStorefrontReview) | **PATCH** /v1/storefront/reviews/{id} | Take a review off your showcase (&#x60;hidden&#x60;) or pin it to its front (&#x60;featured&#x60;). Hiding never removes a review from your public list or your rating.
[**updateStorefrontSection**](StorefrontApi.md#updateStorefrontSection) | **PATCH** /v1/storefront/sections/{id} | Rename, show/hide, refill (listings shelves) or reconfigure a section.
[**updateStorefrontSectionReorder**](StorefrontApi.md#updateStorefrontSectionReorder) | **PUT** /v1/storefront/sections/reorder | Set the section order in one atomic call: every section id, top to bottom.
[**updateStorefrontShipping**](StorefrontApi.md#updateStorefrontShipping) | **PUT** /v1/storefront/shipping | Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).
[**updateStorefrontSiteDraft**](StorefrontApi.md#updateStorefrontSiteDraft) | **PUT** /v1/storefront/site/draft | Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.
[**updateStorefrontSiteEnabled**](StorefrontApi.md#updateStorefrontSiteEnabled) | **PUT** /v1/storefront/site/enabled | Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.
[**updateStorefrontSitePost**](StorefrontApi.md#updateStorefrontSitePost) | **PUT** /v1/storefront/site/posts/{id} | Save a Journal post&#39;s draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.
[**updateStorefrontTradeSiteDraft**](StorefrontApi.md#updateStorefrontTradeSiteDraft) | **PUT** /v1/storefront/trade-site/draft | Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.
[**updateStorefrontTradeSiteEnabled**](StorefrontApi.md#updateStorefrontTradeSiteEnabled) | **PUT** /v1/storefront/trade-site/enabled | Switch the trade site on (needs a publish first) or off.
[**updateStorefrontTradeSiteGating**](StorefrontApi.md#updateStorefrontTradeSiteGating) | **PUT** /v1/storefront/trade-site/gating | Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).


<a name="createStorefrontConsignmentConsignor"></a>
# **createStorefrontConsignmentConsignor**
> CreateStorefrontConsignmentConsignorResponse createStorefrontConsignmentConsignor(createStorefrontConsignmentConsignorRequest)

Add a consignor and their first agreement (the store’s default terms unless &#x60;agreement&#x60; is sent). A Stripe Connect payout method needs their &#x60;stripeAccountId&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val createStorefrontConsignmentConsignorRequest : CreateStorefrontConsignmentConsignorRequest =  // CreateStorefrontConsignmentConsignorRequest | 
try {
    val result : CreateStorefrontConsignmentConsignorResponse = apiInstance.createStorefrontConsignmentConsignor(createStorefrontConsignmentConsignorRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontConsignmentConsignor")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontConsignmentConsignor")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontConsignmentConsignorRequest** | **CreateStorefrontConsignmentConsignorRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentConsignorResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontConsignmentConsignorAgreement"></a>
# **createStorefrontConsignmentConsignorAgreement**
> CreateStorefrontConsignmentConsignorAgreementResponse createStorefrontConsignmentConsignorAgreement(id, createStorefrontConsignmentConsignorAgreementRequest)

A new agreement for a consignor (new terms, or their signature: &#x60;signed&#x60; + &#x60;signatureName&#x60;). Items taken in from now on use it; items already in keep the split they came in on.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val createStorefrontConsignmentConsignorAgreementRequest : CreateStorefrontConsignmentConsignorAgreementRequest =  // CreateStorefrontConsignmentConsignorAgreementRequest | 
try {
    val result : CreateStorefrontConsignmentConsignorAgreementResponse = apiInstance.createStorefrontConsignmentConsignorAgreement(id, createStorefrontConsignmentConsignorAgreementRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontConsignmentConsignorAgreement")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontConsignmentConsignorAgreement")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createStorefrontConsignmentConsignorAgreementRequest** | **CreateStorefrontConsignmentConsignorAgreementRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentConsignorAgreementResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontConsignmentConsignorItem"></a>
# **createStorefrontConsignmentConsignorItem**
> DeleteLiveClipResponse createStorefrontConsignmentConsignorItem(id, listVaultMarketSupplyDeclaredValuesItem)

Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val listVaultMarketSupplyDeclaredValuesItem : ListVaultMarketSupplyDeclaredValuesItem =  // ListVaultMarketSupplyDeclaredValuesItem | 
try {
    val result : DeleteLiveClipResponse = apiInstance.createStorefrontConsignmentConsignorItem(id, listVaultMarketSupplyDeclaredValuesItem)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontConsignmentConsignorItem")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontConsignmentConsignorItem")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **listVaultMarketSupplyDeclaredValuesItem** | **ListVaultMarketSupplyDeclaredValuesItem**|  | [optional]

### Return type

**DeleteLiveClipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontConsignmentConsignorPayout"></a>
# **createStorefrontConsignmentConsignorPayout**
> CreateStorefrontConsignmentConsignorPayoutResponse createStorefrontConsignmentConsignorPayout(id, createStorefrontConsignmentConsignorPayoutRequest)

Mark money paid to a consignor (&#x60;amountCents&#x60;, at most what is owed). &#x60;method&#x60; manual (default) or stripe_connect_transfer with the &#x60;stripeTransferId&#x60; you made.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val createStorefrontConsignmentConsignorPayoutRequest : CreateStorefrontConsignmentConsignorPayoutRequest =  // CreateStorefrontConsignmentConsignorPayoutRequest | 
try {
    val result : CreateStorefrontConsignmentConsignorPayoutResponse = apiInstance.createStorefrontConsignmentConsignorPayout(id, createStorefrontConsignmentConsignorPayoutRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontConsignmentConsignorPayout")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontConsignmentConsignorPayout")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createStorefrontConsignmentConsignorPayoutRequest** | **CreateStorefrontConsignmentConsignorPayoutRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentConsignorPayoutResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontConsignmentIntakeAccept"></a>
# **createStorefrontConsignmentIntakeAccept**
> CreateStorefrontConsignmentIntakeAcceptResponse createStorefrontConsignmentIntakeAccept(id, createStorefrontConsignmentIntakeAcceptRequest)

Accept a lot into inventory: one item per &#x60;items&#x60; entry (else &#x60;itemCount&#x60; items from the description), for &#x60;consignorId&#x60; or a new consignor from the sender. Items with photos get a Magic List AI draft (&#x60;magicDraft&#x60;, default true); nothing is published.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val createStorefrontConsignmentIntakeAcceptRequest : CreateStorefrontConsignmentIntakeAcceptRequest =  // CreateStorefrontConsignmentIntakeAcceptRequest | 
try {
    val result : CreateStorefrontConsignmentIntakeAcceptResponse = apiInstance.createStorefrontConsignmentIntakeAccept(id, createStorefrontConsignmentIntakeAcceptRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontConsignmentIntakeAccept")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontConsignmentIntakeAccept")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createStorefrontConsignmentIntakeAcceptRequest** | **CreateStorefrontConsignmentIntakeAcceptRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentIntakeAcceptResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontConsignmentIntakeDecline"></a>
# **createStorefrontConsignmentIntakeDecline**
> CreateStorefrontConsignmentIntakeDeclineResponse createStorefrontConsignmentIntakeDecline(id, createStorefrontConsignmentIntakeDeclineRequest)

Decline a lot, with an optional &#x60;reason&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val createStorefrontConsignmentIntakeDeclineRequest : CreateStorefrontConsignmentIntakeDeclineRequest =  // CreateStorefrontConsignmentIntakeDeclineRequest | 
try {
    val result : CreateStorefrontConsignmentIntakeDeclineResponse = apiInstance.createStorefrontConsignmentIntakeDecline(id, createStorefrontConsignmentIntakeDeclineRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontConsignmentIntakeDecline")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontConsignmentIntakeDecline")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createStorefrontConsignmentIntakeDeclineRequest** | **CreateStorefrontConsignmentIntakeDeclineRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentIntakeDeclineResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontConsignmentItemResolve"></a>
# **createStorefrontConsignmentItemResolve**
> CreateStorefrontConsignmentItemResolveResponse createStorefrontConsignmentItemResolve(id, createStorefrontConsignmentItemResolveRequest)

Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val createStorefrontConsignmentItemResolveRequest : CreateStorefrontConsignmentItemResolveRequest =  // CreateStorefrontConsignmentItemResolveRequest | 
try {
    val result : CreateStorefrontConsignmentItemResolveResponse = apiInstance.createStorefrontConsignmentItemResolve(id, createStorefrontConsignmentItemResolveRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontConsignmentItemResolve")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontConsignmentItemResolve")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createStorefrontConsignmentItemResolveRequest** | **CreateStorefrontConsignmentItemResolveRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentItemResolveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontHighlight"></a>
# **createStorefrontHighlight**
> CreateStorefrontHighlightResponse createStorefrontHighlight(createStorefrontHighlightRequest)

Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val createStorefrontHighlightRequest : CreateStorefrontHighlightRequest =  // CreateStorefrontHighlightRequest | 
try {
    val result : CreateStorefrontHighlightResponse = apiInstance.createStorefrontHighlight(createStorefrontHighlightRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontHighlight")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontHighlight")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontHighlightRequest** | **CreateStorefrontHighlightRequest**|  | [optional]

### Return type

**CreateStorefrontHighlightResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontHighlightItem"></a>
# **createStorefrontHighlightItem**
> StorefrontHighlightResponse createStorefrontHighlightItem(id, createStorefrontHighlightItemRequest)

Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val createStorefrontHighlightItemRequest : CreateStorefrontHighlightItemRequest =  // CreateStorefrontHighlightItemRequest | 
try {
    val result : StorefrontHighlightResponse = apiInstance.createStorefrontHighlightItem(id, createStorefrontHighlightItemRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontHighlightItem")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontHighlightItem")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createStorefrontHighlightItemRequest** | **CreateStorefrontHighlightItemRequest**|  | [optional]

### Return type

**StorefrontHighlightResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontProfileSuggestShelve"></a>
# **createStorefrontProfileSuggestShelve**
> CreateStorefrontProfileSuggestShelveResponse createStorefrontProfileSuggestShelve()

Profile shelves proposed from your top tags and categories (not saved).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : CreateStorefrontProfileSuggestShelveResponse = apiInstance.createStorefrontProfileSuggestShelve()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontProfileSuggestShelve")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontProfileSuggestShelve")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateStorefrontProfileSuggestShelveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStorefrontReviewImport"></a>
# **createStorefrontReviewImport**
> CreateStorefrontReviewImportResponse createStorefrontReviewImport(createStorefrontReviewImportRequest)

Copy new feedback from eBay and Etsy now (or just &#x60;platform&#x60;). Each result says how many were added and updated, or why it did not run (not connected, already running).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val createStorefrontReviewImportRequest : CreateStorefrontReviewImportRequest =  // CreateStorefrontReviewImportRequest | 
try {
    val result : CreateStorefrontReviewImportResponse = apiInstance.createStorefrontReviewImport(createStorefrontReviewImportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontReviewImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontReviewImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontReviewImportRequest** | **CreateStorefrontReviewImportRequest**|  | [optional]

### Return type

**CreateStorefrontReviewImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontReviewReply"></a>
# **createStorefrontReviewReply**
> UpdateStorefrontReviewResponse createStorefrontReviewReply(id, bodyRequest)

Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val bodyRequest : BodyRequest =  // BodyRequest | 
try {
    val result : UpdateStorefrontReviewResponse = apiInstance.createStorefrontReviewReply(id, bodyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontReviewReply")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontReviewReply")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **bodyRequest** | **BodyRequest**|  | [optional]

### Return type

**UpdateStorefrontReviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontReviewSuggestReply"></a>
# **createStorefrontReviewSuggestReply**
> CreateStorefrontReviewSuggestReplyResponse createStorefrontReviewSuggestReply(id, createStorefrontReviewSuggestReplyRequest)

Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val createStorefrontReviewSuggestReplyRequest : CreateStorefrontReviewSuggestReplyRequest =  // CreateStorefrontReviewSuggestReplyRequest | 
try {
    val result : CreateStorefrontReviewSuggestReplyResponse = apiInstance.createStorefrontReviewSuggestReply(id, createStorefrontReviewSuggestReplyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontReviewSuggestReply")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontReviewSuggestReply")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createStorefrontReviewSuggestReplyRequest** | **CreateStorefrontReviewSuggestReplyRequest**|  | [optional]

### Return type

**CreateStorefrontReviewSuggestReplyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontSection"></a>
# **createStorefrontSection**
> StorefrontSectionResponse createStorefrontSection(createStorefrontSectionRequest)

Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val createStorefrontSectionRequest : CreateStorefrontSectionRequest =  // CreateStorefrontSectionRequest | 
try {
    val result : StorefrontSectionResponse = apiInstance.createStorefrontSection(createStorefrontSectionRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontSection")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontSection")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontSectionRequest** | **CreateStorefrontSectionRequest**|  | [optional]

### Return type

**StorefrontSectionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontSitePost"></a>
# **createStorefrontSitePost**
> StorefrontSitePostResponse createStorefrontSitePost(createStorefrontSitePostRequest)

Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val createStorefrontSitePostRequest : CreateStorefrontSitePostRequest =  // CreateStorefrontSitePostRequest | 
try {
    val result : StorefrontSitePostResponse = apiInstance.createStorefrontSitePost(createStorefrontSitePostRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontSitePost")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontSitePost")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontSitePostRequest** | **CreateStorefrontSitePostRequest**|  | [optional]

### Return type

**StorefrontSitePostResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontSitePostPublish"></a>
# **createStorefrontSitePostPublish**
> StorefrontSitePostResponse createStorefrontSitePostPublish(id)

Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : StorefrontSitePostResponse = apiInstance.createStorefrontSitePostPublish(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontSitePostPublish")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontSitePostPublish")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**StorefrontSitePostResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStorefrontSitePostUnpublish"></a>
# **createStorefrontSitePostUnpublish**
> StorefrontSitePostResponse createStorefrontSitePostUnpublish(id)

Take a Journal post down (its draft is kept).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : StorefrontSitePostResponse = apiInstance.createStorefrontSitePostUnpublish(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontSitePostUnpublish")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontSitePostUnpublish")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**StorefrontSitePostResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStorefrontSitePreview"></a>
# **createStorefrontSitePreview**
> CreateStorefrontSitePreviewResponse createStorefrontSitePreview()

Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : CreateStorefrontSitePreviewResponse = apiInstance.createStorefrontSitePreview()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontSitePreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontSitePreview")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateStorefrontSitePreviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStorefrontSitePublish"></a>
# **createStorefrontSitePublish**
> StorefrontResponse2 createStorefrontSitePublish()

Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : StorefrontResponse2 = apiInstance.createStorefrontSitePublish()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontSitePublish")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontSitePublish")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**StorefrontResponse2**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStorefrontSiteResolve"></a>
# **createStorefrontSiteResolve**
> CreateStorefrontSiteResolveResponse createStorefrontSiteResolve()

The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : CreateStorefrontSiteResolveResponse = apiInstance.createStorefrontSiteResolve()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontSiteResolve")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontSiteResolve")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateStorefrontSiteResolveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStorefrontSiteStarter"></a>
# **createStorefrontSiteStarter**
> StorefrontResponse2 createStorefrontSiteStarter()

Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : StorefrontResponse2 = apiInstance.createStorefrontSiteStarter()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontSiteStarter")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontSiteStarter")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**StorefrontResponse2**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStorefrontSiteSuggest"></a>
# **createStorefrontSiteSuggest**
> CreateStorefrontSiteSuggestResponse createStorefrontSiteSuggest()

Auto-build: website sections proposed from your top tags and categories (not saved).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : CreateStorefrontSiteSuggestResponse = apiInstance.createStorefrontSiteSuggest()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontSiteSuggest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontSiteSuggest")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateStorefrontSiteSuggestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStorefrontSiteVersionRestore"></a>
# **createStorefrontSiteVersionRestore**
> StorefrontResponse3 createStorefrontSiteVersionRestore(id)

Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : StorefrontResponse3 = apiInstance.createStorefrontSiteVersionRestore(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontSiteVersionRestore")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontSiteVersionRestore")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**StorefrontResponse3**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createStorefrontTradeSitePublish"></a>
# **createStorefrontTradeSitePublish**
> StorefrontResponse2 createStorefrontTradeSitePublish(createStorefrontTradeSitePublishRequest)

Publish the trade site draft (a version is kept).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val createStorefrontTradeSitePublishRequest : CreateStorefrontTradeSitePublishRequest =  // CreateStorefrontTradeSitePublishRequest | 
try {
    val result : StorefrontResponse2 = apiInstance.createStorefrontTradeSitePublish(createStorefrontTradeSitePublishRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontTradeSitePublish")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontTradeSitePublish")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontTradeSitePublishRequest** | **CreateStorefrontTradeSitePublishRequest**|  | [optional]

### Return type

**StorefrontResponse2**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontTradeSiteResolve"></a>
# **createStorefrontTradeSiteResolve**
> CreateStorefrontSiteResolveResponse createStorefrontTradeSiteResolve(createStorefrontTradeSiteResolveRequest)

The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val createStorefrontTradeSiteResolveRequest : CreateStorefrontTradeSiteResolveRequest =  // CreateStorefrontTradeSiteResolveRequest | 
try {
    val result : CreateStorefrontSiteResolveResponse = apiInstance.createStorefrontTradeSiteResolve(createStorefrontTradeSiteResolveRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontTradeSiteResolve")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontTradeSiteResolve")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontTradeSiteResolveRequest** | **CreateStorefrontTradeSiteResolveRequest**|  | [optional]

### Return type

**CreateStorefrontSiteResolveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontTradeSiteStarter"></a>
# **createStorefrontTradeSiteStarter**
> StorefrontResponse2 createStorefrontTradeSiteStarter(createStorefrontTradeSiteStarterRequest)

Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val createStorefrontTradeSiteStarterRequest : CreateStorefrontTradeSiteStarterRequest =  // CreateStorefrontTradeSiteStarterRequest | 
try {
    val result : StorefrontResponse2 = apiInstance.createStorefrontTradeSiteStarter(createStorefrontTradeSiteStarterRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontTradeSiteStarter")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontTradeSiteStarter")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontTradeSiteStarterRequest** | **CreateStorefrontTradeSiteStarterRequest**|  | [optional]

### Return type

**StorefrontResponse2**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStorefrontTradeSiteSuggest"></a>
# **createStorefrontTradeSiteSuggest**
> CreateStorefrontSiteSuggestResponse createStorefrontTradeSiteSuggest()

Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : CreateStorefrontSiteSuggestResponse = apiInstance.createStorefrontTradeSiteSuggest()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#createStorefrontTradeSiteSuggest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#createStorefrontTradeSiteSuggest")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateStorefrontSiteSuggestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteStorefrontHighlight"></a>
# **deleteStorefrontHighlight**
> DeleteStoryResponse deleteStorefrontHighlight(id)

Delete a highlight and its saved stories. The original stories are unaffected.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteStoryResponse = apiInstance.deleteStorefrontHighlight(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#deleteStorefrontHighlight")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#deleteStorefrontHighlight")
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

<a name="deleteStorefrontHighlightItem"></a>
# **deleteStorefrontHighlightItem**
> StorefrontHighlightResponse deleteStorefrontHighlightItem(id, itemId)

Remove one saved story from a highlight.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val itemId : kotlin.String = itemId_example // kotlin.String | 
try {
    val result : StorefrontHighlightResponse = apiInstance.deleteStorefrontHighlightItem(id, itemId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#deleteStorefrontHighlightItem")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#deleteStorefrontHighlightItem")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **itemId** | **kotlin.String**|  |

### Return type

**StorefrontHighlightResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteStorefrontSection"></a>
# **deleteStorefrontSection**
> DeleteLiveClipResponse deleteStorefrontSection(id)

Remove a section. Listings on a removed shelf stay live.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteStorefrontSection(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#deleteStorefrontSection")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#deleteStorefrontSection")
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

<a name="deleteStorefrontSitePost"></a>
# **deleteStorefrontSitePost**
> DeleteLiveClipResponse deleteStorefrontSitePost(id)

Delete a Journal post.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteStorefrontSitePost(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#deleteStorefrontSitePost")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#deleteStorefrontSitePost")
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

<a name="getStorefront"></a>
# **getStorefront**
> GetStorefrontResponse getStorefront()

Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : GetStorefrontResponse = apiInstance.getStorefront()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefront")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefront")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetStorefrontResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontConsignmentConsignor"></a>
# **getStorefrontConsignmentConsignor**
> GetStorefrontConsignmentConsignorResponse getStorefrontConsignmentConsignor(id)

One consignor: their agreements (newest &#x3D; current), items (active, sold, ended, with share and due date) and payouts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetStorefrontConsignmentConsignorResponse = apiInstance.getStorefrontConsignmentConsignor(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontConsignmentConsignor")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontConsignmentConsignor")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetStorefrontConsignmentConsignorResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontConsignmentConsignorStatement"></a>
# **getStorefrontConsignmentConsignorStatement**
> GetStorefrontConsignmentConsignorStatementResponse getStorefrontConsignmentConsignorStatement(id, month)

A consignor’s statement for &#x60;month&#x60; (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val month : kotlin.String = month_example // kotlin.String | 
try {
    val result : GetStorefrontConsignmentConsignorStatementResponse = apiInstance.getStorefrontConsignmentConsignorStatement(id, month)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontConsignmentConsignorStatement")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontConsignmentConsignorStatement")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **month** | **kotlin.String**|  |

### Return type

**GetStorefrontConsignmentConsignorStatementResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontConsignmentNeedsYou"></a>
# **getStorefrontConsignmentNeedsYou**
> GetStorefrontConsignmentNeedsYouResponse getStorefrontConsignmentNeedsYou(limit)

What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : GetStorefrontConsignmentNeedsYouResponse = apiInstance.getStorefrontConsignmentNeedsYou(limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontConsignmentNeedsYou")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontConsignmentNeedsYou")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**GetStorefrontConsignmentNeedsYouResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontConsignmentSetting"></a>
# **getStorefrontConsignmentSetting**
> GetStorefrontConsignmentSettingResponse getStorefrontConsignmentSetting()

Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : GetStorefrontConsignmentSettingResponse = apiInstance.getStorefrontConsignmentSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontConsignmentSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontConsignmentSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetStorefrontConsignmentSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontMerch"></a>
# **getStorefrontMerch**
> GetStorefrontMerchResponse getStorefrontMerch()

Your store&#39;s live listings by tag, category, condition and brand, with the price range: what product sources can select.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : GetStorefrontMerchResponse = apiInstance.getStorefrontMerch()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontMerch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontMerch")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetStorefrontMerchResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontProfile"></a>
# **getStorefrontProfile**
> GetStorefrontProfileResponse getStorefrontProfile()

Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : GetStorefrontProfileResponse = apiInstance.getStorefrontProfile()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontProfile")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontProfile")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetStorefrontProfileResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontReviewSummary"></a>
# **getStorefrontReviewSummary**
> GetStorefrontReviewSummaryResponse getStorefrontReviewSummary()

The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : GetStorefrontReviewSummaryResponse = apiInstance.getStorefrontReviewSummary()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontReviewSummary")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontReviewSummary")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetStorefrontReviewSummaryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontShipping"></a>
# **getStorefrontShipping**
> GetStorefrontShippingResponse getStorefrontShipping()

Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : GetStorefrontShippingResponse = apiInstance.getStorefrontShipping()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontShipping")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontShipping")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetStorefrontShippingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontSite"></a>
# **getStorefrontSite**
> StorefrontResponse3 getStorefrontSite()

Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : StorefrontResponse3 = apiInstance.getStorefrontSite()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontSite")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontSite")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**StorefrontResponse3**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontSitePost"></a>
# **getStorefrontSitePost**
> StorefrontSitePostResponse getStorefrontSitePost(id)

One Journal post: its draft, what is live, status and dates.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : StorefrontSitePostResponse = apiInstance.getStorefrontSitePost(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontSitePost")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontSitePost")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**StorefrontSitePostResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStorefrontTradeSite"></a>
# **getStorefrontTradeSite**
> StorefrontResponse3 getStorefrontTradeSite()

Your store&#39;s trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : StorefrontResponse3 = apiInstance.getStorefrontTradeSite()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#getStorefrontTradeSite")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#getStorefrontTradeSite")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**StorefrontResponse3**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStorefrontConsignmentConsignors"></a>
# **listStorefrontConsignmentConsignors**
> ListStorefrontConsignmentConsignorsResponse listStorefrontConsignmentConsignors(q, status, owed, page, pageSize)

Your consignors with items, sold and owed (cents). Filters: &#x60;q&#x60; (name, email, phone), &#x60;status&#x60; (active | archived | all), &#x60;owed&#x60; (owed | all), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val q : kotlin.String = q_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
val owed : kotlin.String = owed_example // kotlin.String | owed = something is owed to them right now.
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListStorefrontConsignmentConsignorsResponse = apiInstance.listStorefrontConsignmentConsignors(q, status, owed, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#listStorefrontConsignmentConsignors")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#listStorefrontConsignmentConsignors")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional] [enum: active, all, archived]
 **owed** | **kotlin.String**| owed &#x3D; something is owed to them right now. | [optional] [enum: all, owed]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListStorefrontConsignmentConsignorsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStorefrontConsignmentIntakes"></a>
# **listStorefrontConsignmentIntakes**
> ListStorefrontConsignmentIntakesResponse listStorefrontConsignmentIntakes(status, page, pageSize)

Lots sent through your public Consign with us page. &#x60;status&#x60; pending (default) | accepted | declined | all, &#x60;page&#x60;, &#x60;pageSize&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val status : kotlin.String = status_example // kotlin.String | 
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListStorefrontConsignmentIntakesResponse = apiInstance.listStorefrontConsignmentIntakes(status, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#listStorefrontConsignmentIntakes")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#listStorefrontConsignmentIntakes")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**|  | [optional] [enum: all, pending, accepted, declined]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListStorefrontConsignmentIntakesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStorefrontHighlights"></a>
# **listStorefrontHighlights**
> ListStorefrontHighlightsResponse listStorefrontHighlights()

Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : ListStorefrontHighlightsResponse = apiInstance.listStorefrontHighlights()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#listStorefrontHighlights")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#listStorefrontHighlights")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListStorefrontHighlightsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStorefrontReviews"></a>
# **listStorefrontReviews**
> ListStorefrontReviewsResponse listStorefrontReviews(q, source, rating, reply, visibility, sort, page, pageSize)

Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: &#x60;q&#x60; (text or item), &#x60;source&#x60; (crossly | ebay | etsy | all), &#x60;rating&#x60; (1-5 | all), &#x60;reply&#x60; (needs | replied | all), &#x60;visibility&#x60; (shown | hidden | featured | all), &#x60;sort&#x60; (newest | oldest | lowest | highest), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val q : kotlin.String = q_example // kotlin.String | 
val source : kotlin.String = source_example // kotlin.String | REVIEW_SOURCES, or all.
val rating : kotlin.String = rating_example // kotlin.String | 
val reply : kotlin.String = reply_example // kotlin.String | needs = no reply yet; replied = has one.
val visibility : kotlin.String = visibility_example // kotlin.String | shown = on the showcase; hidden = taken off it; featured = pinned.
val sort : kotlin.String = sort_example // kotlin.String | 
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListStorefrontReviewsResponse = apiInstance.listStorefrontReviews(q, source, rating, reply, visibility, sort, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#listStorefrontReviews")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#listStorefrontReviews")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]
 **source** | **kotlin.String**| REVIEW_SOURCES, or all. | [optional] [enum: all, ebay, etsy, crossly]
 **rating** | **kotlin.String**|  | [optional] [enum: all, 1, 2, 3, 4, 5]
 **reply** | **kotlin.String**| needs &#x3D; no reply yet; replied &#x3D; has one. | [optional] [enum: all, replied, needs]
 **visibility** | **kotlin.String**| shown &#x3D; on the showcase; hidden &#x3D; taken off it; featured &#x3D; pinned. | [optional] [enum: all, featured, hidden, shown]
 **sort** | **kotlin.String**|  | [optional] [enum: newest, oldest, lowest, highest]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListStorefrontReviewsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStorefrontSections"></a>
# **listStorefrontSections**
> StorefrontResponse4 listStorefrontSections()

Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : StorefrontResponse4 = apiInstance.listStorefrontSections()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#listStorefrontSections")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#listStorefrontSections")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**StorefrontResponse4**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStorefrontSitePosts"></a>
# **listStorefrontSitePosts**
> ListStorefrontSitePostsResponse listStorefrontSitePosts()

Your website&#39;s Journal posts (drafts and published), newest change first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : ListStorefrontSitePostsResponse = apiInstance.listStorefrontSitePosts()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#listStorefrontSitePosts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#listStorefrontSitePosts")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListStorefrontSitePostsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStorefrontSiteVersions"></a>
# **listStorefrontSiteVersions**
> ListStorefrontSiteVersionsResponse listStorefrontSiteVersions()

Saved versions of the website, newest first (publish, restore and template points; up to 30).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : ListStorefrontSiteVersionsResponse = apiInstance.listStorefrontSiteVersions()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#listStorefrontSiteVersions")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#listStorefrontSiteVersions")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListStorefrontSiteVersionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStorefrontStoryArchive"></a>
# **listStorefrontStoryArchive**
> ListStorefrontStoryArchiveResponse listStorefrontStoryArchive(before, limit)

Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before &#x3D; meta.nextCursor of the previous page.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val before : kotlin.String = before_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListStorefrontStoryArchiveResponse = apiInstance.listStorefrontStoryArchive(before, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#listStorefrontStoryArchive")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#listStorefrontStoryArchive")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **before** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListStorefrontStoryArchiveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateStorefront"></a>
# **updateStorefront**
> GetStorefrontResponse updateStorefront(updateStorefrontRequest)

Update your storefront design. Omitted fields are unchanged, null clears. published&#x3D;false keeps the design as a draft and buyers see the standard storefront.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val updateStorefrontRequest : UpdateStorefrontRequest =  // UpdateStorefrontRequest | 
try {
    val result : GetStorefrontResponse = apiInstance.updateStorefront(updateStorefrontRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefront")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefront")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateStorefrontRequest** | **UpdateStorefrontRequest**|  | [optional]

### Return type

**GetStorefrontResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontConsignmentConsignor"></a>
# **updateStorefrontConsignmentConsignor**
> CreateStorefrontConsignmentConsignorResponse updateStorefrontConsignmentConsignor(id, updateStorefrontConsignmentConsignorRequest)

Change a consignor’s contact, payout method, notes or default split, or archive them (&#x60;archived: true&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateStorefrontConsignmentConsignorRequest : UpdateStorefrontConsignmentConsignorRequest =  // UpdateStorefrontConsignmentConsignorRequest | 
try {
    val result : CreateStorefrontConsignmentConsignorResponse = apiInstance.updateStorefrontConsignmentConsignor(id, updateStorefrontConsignmentConsignorRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontConsignmentConsignor")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontConsignmentConsignor")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateStorefrontConsignmentConsignorRequest** | **UpdateStorefrontConsignmentConsignorRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentConsignorResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontConsignmentSetting"></a>
# **updateStorefrontConsignmentSetting**
> GetStorefrontConsignmentSettingResponse updateStorefrontConsignmentSetting(updateStorefrontConsignmentSettingRequest)

Change the consignment settings: &#x60;accepting&#x60;, &#x60;showOnProfile&#x60;, &#x60;intro&#x60;, &#x60;terms&#x60; { splitBps, minPriceCents, durationDays, unsoldAction }.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val updateStorefrontConsignmentSettingRequest : UpdateStorefrontConsignmentSettingRequest =  // UpdateStorefrontConsignmentSettingRequest | 
try {
    val result : GetStorefrontConsignmentSettingResponse = apiInstance.updateStorefrontConsignmentSetting(updateStorefrontConsignmentSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontConsignmentSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontConsignmentSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateStorefrontConsignmentSettingRequest** | **UpdateStorefrontConsignmentSettingRequest**|  | [optional]

### Return type

**GetStorefrontConsignmentSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontHighlight"></a>
# **updateStorefrontHighlight**
> StorefrontHighlightResponse updateStorefrontHighlight(id, updateStorefrontHighlightRequest)

Rename a highlight or change its cover (coverUrl null &#x3D; use the first story).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateStorefrontHighlightRequest : UpdateStorefrontHighlightRequest =  // UpdateStorefrontHighlightRequest | 
try {
    val result : StorefrontHighlightResponse = apiInstance.updateStorefrontHighlight(id, updateStorefrontHighlightRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontHighlight")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontHighlight")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateStorefrontHighlightRequest** | **UpdateStorefrontHighlightRequest**|  | [optional]

### Return type

**StorefrontHighlightResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontHighlightItemOrder"></a>
# **updateStorefrontHighlightItemOrder**
> StorefrontHighlightResponse updateStorefrontHighlightItemOrder(id, createSaleBulkDeleteRequest)

Set the order of a highlight’s saved stories: every item id, first to last.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val createSaleBulkDeleteRequest : CreateSaleBulkDeleteRequest =  // CreateSaleBulkDeleteRequest | 
try {
    val result : StorefrontHighlightResponse = apiInstance.updateStorefrontHighlightItemOrder(id, createSaleBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontHighlightItemOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontHighlightItemOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  | [optional]

### Return type

**StorefrontHighlightResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontHighlightOrder"></a>
# **updateStorefrontHighlightOrder**
> ListStorefrontHighlightsResponse updateStorefrontHighlightOrder(createSaleBulkDeleteRequest)

Set the highlight order in one call: every highlight id, first to last.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val createSaleBulkDeleteRequest : CreateSaleBulkDeleteRequest =  // CreateSaleBulkDeleteRequest | 
try {
    val result : ListStorefrontHighlightsResponse = apiInstance.updateStorefrontHighlightOrder(createSaleBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontHighlightOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontHighlightOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  | [optional]

### Return type

**ListStorefrontHighlightsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontProfile"></a>
# **updateStorefrontProfile**
> UpdateStorefrontProfileResponse updateStorefrontProfile()

Replace your shop profile (a complete ShopProfile). Saved straight away.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : UpdateStorefrontProfileResponse = apiInstance.updateStorefrontProfile()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontProfile")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontProfile")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**UpdateStorefrontProfileResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateStorefrontReview"></a>
# **updateStorefrontReview**
> UpdateStorefrontReviewResponse updateStorefrontReview(id, updateStorefrontReviewRequest)

Take a review off your showcase (&#x60;hidden&#x60;) or pin it to its front (&#x60;featured&#x60;). Hiding never removes a review from your public list or your rating.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateStorefrontReviewRequest : UpdateStorefrontReviewRequest =  // UpdateStorefrontReviewRequest | 
try {
    val result : UpdateStorefrontReviewResponse = apiInstance.updateStorefrontReview(id, updateStorefrontReviewRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontReview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontReview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateStorefrontReviewRequest** | **UpdateStorefrontReviewRequest**|  | [optional]

### Return type

**UpdateStorefrontReviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontSection"></a>
# **updateStorefrontSection**
> StorefrontSectionResponse updateStorefrontSection(id, updateStorefrontSectionRequest)

Rename, show/hide, refill (listings shelves) or reconfigure a section.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateStorefrontSectionRequest : UpdateStorefrontSectionRequest =  // UpdateStorefrontSectionRequest | 
try {
    val result : StorefrontSectionResponse = apiInstance.updateStorefrontSection(id, updateStorefrontSectionRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontSection")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontSection")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateStorefrontSectionRequest** | **UpdateStorefrontSectionRequest**|  | [optional]

### Return type

**StorefrontSectionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontSectionReorder"></a>
# **updateStorefrontSectionReorder**
> StorefrontResponse4 updateStorefrontSectionReorder(createSaleBulkDeleteRequest)

Set the section order in one atomic call: every section id, top to bottom.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val createSaleBulkDeleteRequest : CreateSaleBulkDeleteRequest =  // CreateSaleBulkDeleteRequest | 
try {
    val result : StorefrontResponse4 = apiInstance.updateStorefrontSectionReorder(createSaleBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontSectionReorder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontSectionReorder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  |

### Return type

**StorefrontResponse4**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontShipping"></a>
# **updateStorefrontShipping**
> GetStorefrontShippingResponse updateStorefrontShipping(updateStorefrontShippingRequest)

Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val updateStorefrontShippingRequest : UpdateStorefrontShippingRequest =  // UpdateStorefrontShippingRequest | 
try {
    val result : GetStorefrontShippingResponse = apiInstance.updateStorefrontShipping(updateStorefrontShippingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontShipping")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontShipping")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateStorefrontShippingRequest** | **UpdateStorefrontShippingRequest**|  |

### Return type

**GetStorefrontShippingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontSiteDraft"></a>
# **updateStorefrontSiteDraft**
> StorefrontResponse2 updateStorefrontSiteDraft()

Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : StorefrontResponse2 = apiInstance.updateStorefrontSiteDraft()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontSiteDraft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontSiteDraft")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**StorefrontResponse2**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateStorefrontSiteEnabled"></a>
# **updateStorefrontSiteEnabled**
> StorefrontResponse3 updateStorefrontSiteEnabled()

Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
try {
    val result : StorefrontResponse3 = apiInstance.updateStorefrontSiteEnabled()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontSiteEnabled")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontSiteEnabled")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**StorefrontResponse3**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateStorefrontSitePost"></a>
# **updateStorefrontSitePost**
> StorefrontSitePostResponse updateStorefrontSitePost(id, createStorefrontSitePostRequest)

Save a Journal post&#39;s draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val id : kotlin.String = id_example // kotlin.String | 
val createStorefrontSitePostRequest : CreateStorefrontSitePostRequest =  // CreateStorefrontSitePostRequest | 
try {
    val result : StorefrontSitePostResponse = apiInstance.updateStorefrontSitePost(id, createStorefrontSitePostRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontSitePost")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontSitePost")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createStorefrontSitePostRequest** | **CreateStorefrontSitePostRequest**|  | [optional]

### Return type

**StorefrontSitePostResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontTradeSiteDraft"></a>
# **updateStorefrontTradeSiteDraft**
> StorefrontResponse2 updateStorefrontTradeSiteDraft(updateStorefrontTradeSiteDraftRequest)

Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val updateStorefrontTradeSiteDraftRequest : UpdateStorefrontTradeSiteDraftRequest =  // UpdateStorefrontTradeSiteDraftRequest | 
try {
    val result : StorefrontResponse2 = apiInstance.updateStorefrontTradeSiteDraft(updateStorefrontTradeSiteDraftRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontTradeSiteDraft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontTradeSiteDraft")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateStorefrontTradeSiteDraftRequest** | **UpdateStorefrontTradeSiteDraftRequest**|  | [optional]

### Return type

**StorefrontResponse2**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontTradeSiteEnabled"></a>
# **updateStorefrontTradeSiteEnabled**
> StorefrontResponse3 updateStorefrontTradeSiteEnabled(enabledRequest)

Switch the trade site on (needs a publish first) or off.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val enabledRequest : EnabledRequest =  // EnabledRequest | 
try {
    val result : StorefrontResponse3 = apiInstance.updateStorefrontTradeSiteEnabled(enabledRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontTradeSiteEnabled")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontTradeSiteEnabled")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **enabledRequest** | **EnabledRequest**|  | [optional]

### Return type

**StorefrontResponse3**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStorefrontTradeSiteGating"></a>
# **updateStorefrontTradeSiteGating**
> StorefrontResponse3 updateStorefrontTradeSiteGating(updateStorefrontTradeSiteGatingRequest)

Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = StorefrontApi()
val updateStorefrontTradeSiteGatingRequest : UpdateStorefrontTradeSiteGatingRequest =  // UpdateStorefrontTradeSiteGatingRequest | 
try {
    val result : StorefrontResponse3 = apiInstance.updateStorefrontTradeSiteGating(updateStorefrontTradeSiteGatingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling StorefrontApi#updateStorefrontTradeSiteGating")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling StorefrontApi#updateStorefrontTradeSiteGating")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateStorefrontTradeSiteGatingRequest** | **UpdateStorefrontTradeSiteGatingRequest**|  | [optional]

### Return type

**StorefrontResponse3**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


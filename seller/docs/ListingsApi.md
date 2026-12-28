# ListingsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAiDetectionDispute**](ListingsApi.md#createAiDetectionDispute) | **POST** /v1/ai-detections/{id}/dispute | Dispute an AI-image detection on your photo (sends it to Crossly review).
[**createEvent**](ListingsApi.md#createEvent) | **POST** /v1/events | Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.
[**createEventPublish**](ListingsApi.md#createEventPublish) | **POST** /v1/events/{id}/publish | Publish an event: its page goes live, and with notifyFollowers your followers are told once.
[**createListing**](ListingsApi.md#createListing) | **POST** /v1/listings | Create a listing and fan out crosspost jobs across platforms.
[**createListingBulk**](ListingsApi.md#createListingBulk) | **POST** /v1/listings/bulk | Create up to 50 listings in one call, with a result per item.
[**createListingBulkAttachShow**](ListingsApi.md#createListingBulkAttachShow) | **POST** /v1/listings/bulk-attach-show | Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).
[**createListingBulkAutomation**](ListingsApi.md#createListingBulkAutomation) | **POST** /v1/listings/bulk-automation | Run a one-click bulk automation (offers, share, relist, price drop) on a selection.
[**createListingBulkAutomationPreview**](ListingsApi.md#createListingBulkAutomationPreview) | **POST** /v1/listings/bulk-automation/preview | Preview a one-click bulk automation: which listings are eligible and why the others are skipped.
[**createListingBulkCheckStatus**](ListingsApi.md#createListingBulkCheckStatus) | **POST** /v1/listings/bulk-check-status | Check listing status on platforms
[**createListingBulkCrosspost**](ListingsApi.md#createListingBulkCrosspost) | **POST** /v1/listings/bulk-crosspost | Bulk crosspost (no delist phase)
[**createListingBulkCrosspostPreflight**](ListingsApi.md#createListingBulkCrosspostPreflight) | **POST** /v1/listings/bulk-crosspost/preflight | Preflight a bulk crosspost: which marketplaces can take the selection
[**createListingBulkDelete**](ListingsApi.md#createListingBulkDelete) | **POST** /v1/listings/bulk-delete | Bulk archive + delist
[**createListingBulkDelist**](ListingsApi.md#createListingBulkDelist) | **POST** /v1/listings/bulk-delist | Bulk delist from platforms
[**createListingBulkDelistPreview**](ListingsApi.md#createListingBulkDelistPreview) | **POST** /v1/listings/bulk-delist-preview | Preview which marketplaces a delist would touch
[**createListingBulkDuplicate**](ListingsApi.md#createListingBulkDuplicate) | **POST** /v1/listings/bulk-duplicate | One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.
[**createListingBulkHardDelete**](ListingsApi.md#createListingBulkHardDelete) | **POST** /v1/listings/bulk-hard-delete | Permanently delete listings (live ones need allowLive)
[**createListingBulkRelist**](ListingsApi.md#createListingBulkRelist) | **POST** /v1/listings/bulk-relist | Bulk relist across platforms
[**createListingBulkUpdate**](ListingsApi.md#createListingBulkUpdate) | **POST** /v1/listings/bulk-update | Bulk update listing fields
[**createListingBulkUpdatePreview**](ListingsApi.md#createListingBulkUpdatePreview) | **POST** /v1/listings/bulk-update/preview | Preview a bulk listing field update
[**createListingById**](ListingsApi.md#createListingById) | **POST** /v1/listings/by-ids | Fetch hydrated listings by ID
[**createListingChangeSetRevert**](ListingsApi.md#createListingChangeSetRevert) | **POST** /v1/listings/change-sets/{id}/revert | Undo a change set.
[**createListingCheckDuplicate**](ListingsApi.md#createListingCheckDuplicate) | **POST** /v1/listings/check-duplicates | Check whether the seller already owns something matching this title/photo, and what to do about it.
[**createListingCombine**](ListingsApi.md#createListingCombine) | **POST** /v1/listings/combine | Combine duplicate listings into one: sums their stock, delists and archives the rest.
[**createListingCsvExport**](ListingsApi.md#createListingCsvExport) | **POST** /v1/listings/csv/export | Export listings as CSV: the listings list query as &#x60;filter&#x60;, or &#x60;listingIds&#x60;, with &#x60;columns&#x60; [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).
[**createListingCsvImportCommit**](ListingsApi.md#createListingCsvImportCommit) | **POST** /v1/listings/csv/import/commit | Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.
[**createListingCsvImportValidate**](ListingsApi.md#createListingCsvImportValidate) | **POST** /v1/listings/csv/import/validate | Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.
[**createListingDelistOutcomeRetry**](ListingsApi.md#createListingDelistOutcomeRetry) | **POST** /v1/listings/delist-outcomes/{id}/retry | Retry a sale&#39;s failed delist on one marketplace.
[**createListingDiscrepancyResolve**](ListingsApi.md#createListingDiscrepancyResolve) | **POST** /v1/listings/{id}/discrepancies/{discrepancyId}/resolve | Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.
[**createListingDuplicate**](ListingsApi.md#createListingDuplicate) | **POST** /v1/listings/{id}/duplicate | Copy a listing into 1-50 new drafts titled like the original (no \&quot;[COPY]\&quot; suffix; &#x60;duplicatedFromId&#x60; links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).
[**createListingImportByUrl**](ListingsApi.md#createListingImportByUrl) | **POST** /v1/listings/{id}/import-by-url | Attach a real platform listing to this listing by pasting its live URL.
[**createListingIssueDismiss**](ListingsApi.md#createListingIssueDismiss) | **POST** /v1/listings/issues/{key}/dismiss | Dismiss a listing issue for 7 or 30 days, or for good.
[**createListingIssueEbayVariation**](ListingsApi.md#createListingIssueEbayVariation) | **POST** /v1/listings/issues/{key}/ebay-variations | Resolve an ebay_multi_variation issue: split into variations, or pick the one variation.
[**createListingIssueFix**](ListingsApi.md#createListingIssueFix) | **POST** /v1/listings/issues/{key}/fix | Run a listing issue&#39;s one-click fix.
[**createListingMagicFill**](ListingsApi.md#createListingMagicFill) | **POST** /v1/listings/{id}/magic-fill | Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.
[**createListingMarketplaceFit**](ListingsApi.md#createListingMarketplaceFit) | **POST** /v1/listings/marketplace-fit | Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.
[**createListingMerge**](ListingsApi.md#createListingMerge) | **POST** /v1/listings/merge | Merge the same item listed on different marketplaces into one listing; all stay live.
[**createListingPhotoCleanup**](ListingsApi.md#createListingPhotoCleanup) | **POST** /v1/listings/photos/cleanup | Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan&#39;s monthly photo edits (failed photos are free). Returns a jobId to poll.
[**createListingPhotoVariantRevert**](ListingsApi.md#createListingPhotoVariantRevert) | **POST** /v1/listings/photos/variants/{variantId}/revert | Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).
[**createListingProposal**](ListingsApi.md#createListingProposal) | **POST** /v1/listings/proposals | Propose listing changes for review.
[**createListingProposalApply**](ListingsApi.md#createListingProposalApply) | **POST** /v1/listings/proposals/{id}/apply | Approve proposed changes.
[**createListingProposalRegenerate**](ListingsApi.md#createListingProposalRegenerate) | **POST** /v1/listings/proposals/{id}/regenerate | Rewrite proposed changes with a new instruction.
[**createListingProposalReject**](ListingsApi.md#createListingProposalReject) | **POST** /v1/listings/proposals/{id}/reject | Reject proposed changes.
[**createListingPublishTaskDiscard**](ListingsApi.md#createListingPublishTaskDiscard) | **POST** /v1/listings/publish-tasks/{id}/discard | Discard a failed publish task.
[**createListingPublishTaskRetry**](ListingsApi.md#createListingPublishTaskRetry) | **POST** /v1/listings/publish-tasks/retry | Retry failed publish tasks.
[**createListingRevisionRestore**](ListingsApi.md#createListingRevisionRestore) | **POST** /v1/listings/{id}/revisions/{revisionId}/restore | Restore a listing to an earlier version.
[**createListingSchedule**](ListingsApi.md#createListingSchedule) | **POST** /v1/listings/schedule | Schedule a publish, delist or relist of listings for a time, or on a drip over days.
[**createListingSearchParse**](ListingsApi.md#createListingSearchParse) | **POST** /v1/listings/search/parse | Turn a request in words (\&quot;sold Nike over $50 this month\&quot;) into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in &#x60;dropped&#x60;.
[**createListingTagBulk**](ListingsApi.md#createListingTagBulk) | **POST** /v1/listings/tags/bulk | Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). &#x60;dryRun&#x60; reports what would change.
[**createListingTagRename**](ListingsApi.md#createListingTagRename) | **POST** /v1/listings/tags/rename | Rename a tag on every listing; merges into &#x60;to&#x60; when it already exists.
[**createListingUnschedule**](ListingsApi.md#createListingUnschedule) | **POST** /v1/listings/{id}/unschedule | Take a listing off the scheduled queue.
[**createListingWordCheck**](ListingsApi.md#createListingWordCheck) | **POST** /v1/listings/word-check | Check a listing&#39;s words against the store&#39;s word alerts.
[**createListingWordRule**](ListingsApi.md#createListingWordRule) | **POST** /v1/listing-word-rules | Add a word alert to the store.
[**createLiveDestination**](ListingsApi.md#createLiveDestination) | **POST** /v1/live/destinations | Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.
[**createLiveDestinationTest**](ListingsApi.md#createLiveDestinationTest) | **POST** /v1/live/destinations/{id}/test | Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.
[**createLiveStream**](ListingsApi.md#createLiveStream) | **POST** /v1/live-streams | Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); &#x60;fromVault&#x60; names those that ship from your Crossly vault.
[**createLiveStreamClip**](ListingsApi.md#createLiveStreamClip) | **POST** /v1/live-streams/{id}/clips | Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.
[**createLiveStreamConnection**](ListingsApi.md#createLiveStreamConnection) | **POST** /v1/live-streams/{id}/connection | The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured&#x3D;false (with a reason) when the deployment has no streaming provider.
[**createLiveStreamConnectionRotate**](ListingsApi.md#createLiveStreamConnectionRotate) | **POST** /v1/live-streams/{id}/connection/rotate | Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.
[**createLiveStreamEnd**](ListingsApi.md#createLiveStreamEnd) | **POST** /v1/live-streams/{id}/end | End the show. Idempotent.
[**createLiveStreamNextLineup**](ListingsApi.md#createLiveStreamNextLineup) | **POST** /v1/live-streams/next/lineup | Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.
[**createLiveStreamPinLaunch**](ListingsApi.md#createLiveStreamPinLaunch) | **POST** /v1/live-streams/{id}/pin-launch | Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns &#x60;{ ok }&#x60;.
[**createLiveStreamStart**](ListingsApi.md#createLiveStreamStart) | **POST** /v1/live-streams/{id}/start | Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.
[**createPassport**](ListingsApi.md#createPassport) | **POST** /v1/passports | Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).
[**createPassportDraft**](ListingsApi.md#createPassportDraft) | **POST** /v1/passports/drafts | Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.
[**createPassportDraftActivate**](ListingsApi.md#createPassportDraftActivate) | **POST** /v1/passports/drafts/{id}/activate | Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.
[**createPassportDraftCaptureLink**](ListingsApi.md#createPassportDraftCaptureLink) | **POST** /v1/passports/drafts/{id}/capture-link | A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.
[**createPassportPrint**](ListingsApi.md#createPassportPrint) | **POST** /v1/passports/print | Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.
[**createPassportRevoke**](ListingsApi.md#createPassportRevoke) | **POST** /v1/passports/{id}/revoke | Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.
[**createPassportTag**](ListingsApi.md#createPassportTag) | **POST** /v1/passports/{id}/tag | Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.
[**createRentalBulkRentable**](ListingsApi.md#createRentalBulkRentable) | **POST** /v1/rentals/bulk-rentable | Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).
[**createShopLimitRequest**](ListingsApi.md#createShopLimitRequest) | **POST** /v1/shop-limits/requests | Ask for a higher Crossly Shop selling limit.
[**createStory**](ListingsApi.md#createStory) | **POST** /v1/stories | Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.
[**createVariationGroup**](ListingsApi.md#createVariationGroup) | **POST** /v1/variation-groups | Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\&quot;buy any 3\&quot;).
[**createVariationGroupGenerate**](ListingsApi.md#createVariationGroupGenerate) | **POST** /v1/variation-groups/generate | Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.
[**createVariationGroupGenerateMatrix**](ListingsApi.md#createVariationGroupGenerateMatrix) | **POST** /v1/variation-groups/generate-matrix | Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.
[**createVariationGroupPublish**](ListingsApi.md#createVariationGroupPublish) | **POST** /v1/variation-groups/{id}/publish | Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.
[**createVideoStudioFinalize**](ListingsApi.md#createVideoStudioFinalize) | **POST** /v1/video-studio/finalize | Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing&#39;s video.
[**createVideoStudioUploadUrl**](ListingsApi.md#createVideoStudioUploadUrl) | **POST** /v1/video-studio/upload-url | Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.
[**deleteEvent**](ListingsApi.md#deleteEvent) | **DELETE** /v1/events/{id} | Delete a draft, or cancel a published event (its page then says it was called off).
[**deleteListing**](ListingsApi.md#deleteListing) | **DELETE** /v1/listings/{id} | Delist a listing (optionally narrowed to specific platforms via ?platforms&#x3D;).
[**deleteListingTag**](ListingsApi.md#deleteListingTag) | **DELETE** /v1/listings/tags/{tag} | Remove a tag (any case) from every listing.
[**deleteListingWordRule**](ListingsApi.md#deleteListingWordRule) | **DELETE** /v1/listing-word-rules/{id} | Remove a word alert.
[**deleteLiveClip**](ListingsApi.md#deleteLiveClip) | **DELETE** /v1/live-clips/{clipId} | Take a clip down.
[**deleteLiveDestination**](ListingsApi.md#deleteLiveDestination) | **DELETE** /v1/live/destinations/{id} | Remove a simulcast destination. Refused while a live show is sending to it.
[**deleteLiveStreamPinLaunch**](ListingsApi.md#deleteLiveStreamPinLaunch) | **DELETE** /v1/live-streams/{id}/pin-launch | Unpin the launch from your live show. Returns &#x60;{ ok }&#x60;.
[**deleteRentalOffer**](ListingsApi.md#deleteRentalOffer) | **DELETE** /v1/rentals/offers/{platformListingId} | Stop offering a listing for rent (existing bookings stand).
[**deleteStory**](ListingsApi.md#deleteStory) | **DELETE** /v1/stories/{id} | Take one story slide down before it expires.
[**deleteVariationGroup**](ListingsApi.md#deleteVariationGroup) | **DELETE** /v1/variation-groups/{id} | Dissolve a group. Its options stay as ordinary listings.
[**getEvent**](ListingsApi.md#getEvent) | **GET** /v1/events/{id} | One of your events.
[**getEventAnalytic**](ListingsApi.md#getEventAnalytic) | **GET** /v1/events/{id}/analytics | Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).
[**getListing**](ListingsApi.md#getListing) | **GET** /v1/listings/{id} | Get one listing with its platform rows.
[**getListingChangeSet**](ListingsApi.md#getListingChangeSet) | **GET** /v1/listings/change-sets/{id} | Get a change set with its revisions.
[**getListingCsvColumn**](ListingsApi.md#getListingCsvColumn) | **GET** /v1/listings/csv/columns | The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.
[**getListingDefault**](ListingsApi.md#getListingDefault) | **GET** /v1/listing-defaults | Get the store&#39;s listing defaults.
[**getListingFacet**](ListingsApi.md#getListingFacet) | **GET** /v1/listings/facets | Distinct brands + categories across listings + inventory.
[**getListingIssueEbayVariation**](ListingsApi.md#getListingIssueEbayVariation) | **GET** /v1/listings/issues/{key}/ebay-variations | An ebay_multi_variation issue&#39;s eBay variations, read live from eBay.
[**getListingPhotoCleanup**](ListingsApi.md#getListingPhotoCleanup) | **GET** /v1/listings/photos/cleanup/{jobId} | A photo cleanup&#39;s progress and every photo it replaced (sourceUrl → url, with the variant id to revert).
[**getListingProposal**](ListingsApi.md#getListingProposal) | **GET** /v1/listings/proposals/{id} | Get a proposal with its items.
[**getListingReadiness**](ListingsApi.md#getListingReadiness) | **GET** /v1/listings/{id}/readiness | Check whether a listing has everything each marketplace requires before publishing.
[**getListingSkuExist**](ListingsApi.md#getListingSkuExist) | **GET** /v1/listings/sku-exists | Check whether a SKU is already used by one of this user&#39;s items.
[**getListingWordRule**](ListingsApi.md#getListingWordRule) | **GET** /v1/listing-word-rules | List the store&#39;s word alerts.
[**getLiveDestination**](ListingsApi.md#getLiveDestination) | **GET** /v1/live/destinations | The store&#39;s simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported&#x3D;false when this deployment&#39;s video provider cannot re-broadcast.
[**getLiveSetting**](ListingsApi.md#getLiveSetting) | **GET** /v1/live-settings | The store&#39;s live-show defaults: the control room&#39;s preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool&#39;s starting entry rule (follow | comment + keyword | tip) and winner count.
[**getLiveShowUpcoming**](ListingsApi.md#getLiveShowUpcoming) | **GET** /v1/live/shows/upcoming | Your shows that can still take listings (scheduled or live), soonest first. include&#x3D;whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).
[**getLiveStreamAnalytic**](ListingsApi.md#getLiveStreamAnalytic) | **GET** /v1/live-streams/{id}/analytics | A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.
[**getLiveStreamDestination**](ListingsApi.md#getLiveStreamDestination) | **GET** /v1/live-streams/{id}/destinations | Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly&#39;s chat and checkout.
[**getLiveStreamPromote**](ListingsApi.md#getLiveStreamPromote) | **GET** /v1/live-streams/{id}/promote | A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).
[**getLiveStreamPromoteSetting**](ListingsApi.md#getLiveStreamPromoteSetting) | **GET** /v1/live-streams/promote-settings | Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).
[**getLiveStreamRecap**](ListingsApi.md#getLiveStreamRecap) | **GET** /v1/live-streams/{id}/recap | The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.
[**getPassport**](ListingsApi.md#getPassport) | **GET** /v1/passports/{id} | One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.
[**getPassportDraft**](ListingsApi.md#getPassportDraft) | **GET** /v1/passports/drafts/{id} | A passport draft and its passports (photos, serial, tag and label state of each).
[**getPassportPrint**](ListingsApi.md#getPassportPrint) | **GET** /v1/passports/print/{jobId} | Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.
[**getPricingSetting**](ListingsApi.md#getPricingSetting) | **GET** /v1/pricing/settings | Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.
[**getPricingSoldComp**](ListingsApi.md#getPricingSoldComp) | **GET** /v1/pricing/sold-comps | What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.
[**getRentalPolicy**](ListingsApi.md#getRentalPolicy) | **GET** /v1/rentals/policy | The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.
[**getRentalSetting**](ListingsApi.md#getRentalSetting) | **GET** /v1/rentals/settings | The store’s rental defaults (every item inherits them) and its payout timing.
[**getShopLimit**](ListingsApi.md#getShopLimit) | **GET** /v1/shop-limits | Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.
[**getStockxCatalog**](ListingsApi.md#getStockxCatalog) | **GET** /v1/stockx/catalog | Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.
[**getStockxCatalogVariantMarketData**](ListingsApi.md#getStockxCatalogVariantMarketData) | **GET** /v1/stockx/catalog/{productId}/variants/{variantId}/market-data | Lowest ask, highest bid and suggested prices for one StockX size.
[**getStoryAnalytic**](ListingsApi.md#getStoryAnalytic) | **GET** /v1/stories/{id}/analytics | One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.
[**listCalendar**](ListingsApi.md#listCalendar) | **GET** /v1/calendar | Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.
[**listEventAttendees**](ListingsApi.md#listEventAttendees) | **GET** /v1/events/{id}/attendees | Who RSVPd: display name, avatar, going or interested, and when. No contact details.
[**listEvents**](ListingsApi.md#listEvents) | **GET** /v1/events | Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.
[**listListingAiDetections**](ListingsApi.md#listListingAiDetections) | **GET** /v1/listings/{id}/ai-detections | Crossly&#39;s AI-image detections for a listing&#39;s photos.
[**listListingChangeSets**](ListingsApi.md#listListingChangeSets) | **GET** /v1/listings/change-sets | List change sets (edits that can be undone).
[**listListingDelistOutcomes**](ListingsApi.md#listListingDelistOutcomes) | **GET** /v1/listings/delist-outcomes | List delist outcomes: per sale, what happened on every other marketplace.
[**listListingDiscrepancies**](ListingsApi.md#listListingDiscrepancies) | **GET** /v1/listings/{id}/discrepancies | List detected marketplace-drift discrepancies for a listing.
[**listListingIds**](ListingsApi.md#listListingIds) | **GET** /v1/listings/ids | Filter listings → return matching id list (no pagination).
[**listListingIssues**](ListingsApi.md#listListingIssues) | **GET** /v1/listings/issues | List listing issues: what needs attention across the inventory, each with a one-click fix.
[**listListingProposals**](ListingsApi.md#listListingProposals) | **GET** /v1/listings/proposals | List proposed listing changes.
[**listListingPublishTasks**](ListingsApi.md#listListingPublishTasks) | **GET** /v1/listings/publish-tasks | List publish tasks (the Publishing queue).
[**listListingRevisions**](ListingsApi.md#listListingRevisions) | **GET** /v1/listings/{id}/revisions | List a listing&#39;s revisions.
[**listListingScheduled**](ListingsApi.md#listListingScheduled) | **GET** /v1/listings/scheduled | List the scheduled queue: every publish, delist and relist booked in a window, soonest first.
[**listListingTagSuggest**](ListingsApi.md#listListingTagSuggest) | **GET** /v1/listings/tags/suggest | Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); &#x60;known&#x60; &#x3D; you already use the tag.
[**listListingTags**](ListingsApi.md#listListingTags) | **GET** /v1/listings/tags | Your listing tags with how many listings carry each, most used first (case-insensitive; &#x60;q&#x60; filters).
[**listListings**](ListingsApi.md#listListings) | **GET** /v1/listings | List active platform listings.
[**listLiveStreamClips**](ListingsApi.md#listLiveStreamClips) | **GET** /v1/live-streams/{id}/clips | The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.
[**listLiveStreams**](ListingsApi.md#listLiveStreams) | **GET** /v1/live-streams | Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.
[**listPassportEvents**](ListingsApi.md#listPassportEvents) | **GET** /v1/passports/{id}/events | A passport’s event history, newest first (never a buyer or a price).
[**listPassportPrintTargets**](ListingsApi.md#listPassportPrintTargets) | **GET** /v1/passports/print-targets | Your printer agents (online, printers, default) and the passport label templates each can print.
[**listPassports**](ListingsApi.md#listPassports) | **GET** /v1/passports | Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.
[**listRentalOffers**](ListingsApi.md#listRentalOffers) | **GET** /v1/rentals/offers | What you offer for rent. Each offer carries &#x60;policy&#x60;: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with &#x60;returnPolicyOverride&#x60; when the offer writes its own return text.
[**listStockxCatalogVariants**](ListingsApi.md#listStockxCatalogVariants) | **GET** /v1/stockx/catalog/{productId}/variants | List the sizes (variants) of a StockX catalog product.
[**listStories**](ListingsApi.md#listStories) | **GET** /v1/stories | Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.
[**listStoryAuto**](ListingsApi.md#listStoryAuto) | **GET** /v1/stories/auto | Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.
[**updateEvent**](ListingsApi.md#updateEvent) | **PATCH** /v1/events/{id} | Edit an event. Omitted fields are unchanged; null clears.
[**updateHotspot**](ListingsApi.md#updateHotspot) | **PUT** /v1/hotspots | Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.
[**updateListing**](ListingsApi.md#updateListing) | **PATCH** /v1/listings/{id} | Edit a listing and fan out update jobs to existing platform listings.
[**updateListingAssignee**](ListingsApi.md#updateListingAssignee) | **PATCH** /v1/listings/assignee | Assign many listings to a teammate, round robin across several, or unassign them (null).
[**updateListingAssigneeById**](ListingsApi.md#updateListingAssigneeById) | **PATCH** /v1/listings/{id}/assignee | Assign one listing to a teammate, or unassign it (null).
[**updateListingCsvPreset**](ListingsApi.md#updateListingCsvPreset) | **PUT** /v1/listings/csv/presets | Replace the store&#39;s saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).
[**updateListingCustom**](ListingsApi.md#updateListingCustom) | **PUT** /v1/listings/{id}/customs | Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.
[**updateListingDefault**](ListingsApi.md#updateListingDefault) | **PUT** /v1/listing-defaults | Update the store&#39;s listing defaults.
[**updateListingPlatformListing**](ListingsApi.md#updateListingPlatformListing) | **PATCH** /v1/listings/{id}/platform-listings/{plId} | Set one marketplace copy&#39;s price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy&#39;s own currency.
[**updateListingWordRule**](ListingsApi.md#updateListingWordRule) | **PATCH** /v1/listing-word-rules/{id} | Change a word alert.
[**updateLiveDestination**](ListingsApi.md#updateLiveDestination) | **PATCH** /v1/live/destinations/{id} | Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).
[**updateLiveSetting**](ListingsApi.md#updateLiveSetting) | **PUT** /v1/live-settings | Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.
[**updateLiveStream**](ListingsApi.md#updateLiveStream) | **PATCH** /v1/live-streams/{id} | Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).
[**updateLiveStreamDestination**](ListingsApi.md#updateLiveStreamDestination) | **PUT** /v1/live-streams/{id}/destinations | Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.
[**updateLiveStreamLineup**](ListingsApi.md#updateLiveStreamLineup) | **PUT** /v1/live-streams/{id}/lineup | Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. &#x60;fromVault&#x60; names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted &#x3D; every item keeps its source): when one sells the vault ships it, you never pack it.
[**updateLiveStreamPromote**](ListingsApi.md#updateLiveStreamPromote) | **PUT** /v1/live-streams/{id}/promote | Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.
[**updateLiveStreamPromoteSetting**](ListingsApi.md#updateLiveStreamPromoteSetting) | **PUT** /v1/live-streams/promote-settings | Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.
[**updatePassport**](ListingsApi.md#updatePassport) | **PATCH** /v1/passports/{id} | Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).
[**updatePassportDraft**](ListingsApi.md#updatePassportDraft) | **PATCH** /v1/passports/drafts/{id} | Move a draft to a step, pick its label template, add items or remove draft passports.
[**updatePricingSetting**](ListingsApi.md#updatePricingSetting) | **PUT** /v1/pricing/settings | Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.
[**updateRentalOffer**](ListingsApi.md#updateRentalOffer) | **PUT** /v1/rentals/offers/{platformListingId} | Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.
[**updateRentalSetting**](ListingsApi.md#updateRentalSetting) | **PUT** /v1/rentals/settings | Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).
[**updateStoryAuto**](ListingsApi.md#updateStoryAuto) | **PUT** /v1/stories/auto/{kind} | Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.
[**updateVariationGroup**](ListingsApi.md#updateVariationGroup) | **PATCH** /v1/variation-groups/{id} | Retitle a group, rename its axis, or change a group&#39;s purchase rule (written into every member&#39;s description).


<a name="createAiDetectionDispute"></a>
# **createAiDetectionDispute**
> CreateAiDetectionDisputeResponse createAiDetectionDispute(id)

Dispute an AI-image detection on your photo (sends it to Crossly review).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateAiDetectionDisputeResponse = apiInstance.createAiDetectionDispute(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createAiDetectionDispute")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createAiDetectionDispute")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateAiDetectionDisputeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createEvent"></a>
# **createEvent**
> EventResponse createEvent(createEventRequest)

Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createEventRequest : CreateEventRequest =  // CreateEventRequest | 
try {
    val result : EventResponse = apiInstance.createEvent(createEventRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createEvent")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createEvent")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createEventRequest** | **CreateEventRequest**|  |

### Return type

**EventResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createEventPublish"></a>
# **createEventPublish**
> EventResponse createEventPublish(id)

Publish an event: its page goes live, and with notifyFollowers your followers are told once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : EventResponse = apiInstance.createEventPublish(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createEventPublish")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createEventPublish")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**EventResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListing"></a>
# **createListing**
> CreateListingResponse createListing(createListingRequest)

Create a listing and fan out crosspost jobs across platforms.

Listing fields go in &#x60;data&#x60;. Channel apps can also send &#x60;categoryId&#x60; (GET /v1/categories/search), &#x60;itemSpecifics&#x60; (validated against GET /v1/categories/:id/aspects; &#x60;warnings&#x60; lists soft problems), &#x60;condition&#x60;, &#x60;brand&#x60;, per-marketplace &#x60;overrides&#x60; and &#x60;policies&#x60; (preset ids from GET /v1/policies), folded in the way the web form does: an override replaces the master value on that marketplace, anything derived only fills blanks. Omit &#x60;platforms&#x60; (or send []) to save a draft and dispatch nothing: the only create a &#x60;listings:draft&#x60; token may make (it also may not schedule or set status active; 403 insufficient_scope otherwise). &#x60;clientReferenceId&#x60; is your own id for the item: a repeat returns the listing already made, and it comes back on listings, orders, sales and webhooks.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingRequest : CreateListingRequest =  // CreateListingRequest | 
try {
    val result : CreateListingResponse = apiInstance.createListing(createListingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingRequest** | **CreateListingRequest**|  |

### Return type

**CreateListingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulk"></a>
# **createListingBulk**
> CreateListingBulkResponse createListingBulk(createListingBulkRequest)

Create up to 50 listings in one call, with a result per item.

Each item is a POST /v1/listings body plus a required &#x60;clientReferenceId&#x60; (your id for it). Items run in order and independently: &#x60;data[i].status&#x60; is &#x60;created&#x60;, &#x60;existing&#x60; (that reference was already used — the listing is returned, nothing is created) or &#x60;error&#x60; with the code the single route would give. &#x60;error&#x60; means no listing exists for the item. A listing that was saved but could not be sent to a platform (e.g. no weight) is &#x60;created&#x60;, with that platform in &#x60;skipped&#x60; (reason, code, details). &#x60;meta&#x60; counts each. Retrying a batch only creates what is missing. With a &#x60;listings:draft&#x60; token every item must have no &#x60;platforms&#x60; (a draft); an item that would publish is that item’s 403 insufficient_scope.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkRequest : CreateListingBulkRequest =  // CreateListingBulkRequest | 
try {
    val result : CreateListingBulkResponse = apiInstance.createListingBulk(createListingBulkRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulk")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulk")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkRequest** | **CreateListingBulkRequest**|  |

### Return type

**CreateListingBulkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkAttachShow"></a>
# **createListingBulkAttachShow**
> CreateListingBulkAttachShowResponse createListingBulkAttachShow()

Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : CreateListingBulkAttachShowResponse = apiInstance.createListingBulkAttachShow()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkAttachShow")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkAttachShow")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateListingBulkAttachShowResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListingBulkAutomation"></a>
# **createListingBulkAutomation**
> CreateListingBulkAutomationResponse createListingBulkAutomation()

Run a one-click bulk automation (offers, share, relist, price drop) on a selection.

Body &#x60;{ verb, listingIds, params, filters? }&#x60;. &#x60;verb&#x60;: &#x60;offer_likers&#x60; (params &#x60;{ percent | amountCents, base?: \&quot;current\&quot; | \&quot;original\&quot;, shippingDiscount?, message?, platforms? }&#x60;: a private offer to likers, and to eBay watchers; each marketplace&#39;s minimum discount, cooldown and per-listing count apply, and no offer goes below the seller&#39;s offer floor or break-even), &#x60;share&#x60; (&#x60;{ platforms? }&#x60;), &#x60;relist&#x60; (&#x60;{ platforms?, minAgeDays? }&#x60;) or &#x60;price_drop&#x60; (&#x60;{ percent | amountCents, floorCents?, platforms? }&#x60;). Up to 500 listings. Each listing comes back with &#x60;eligible&#x60;, the &#x60;platforms&#x60; it runs on and why any copy was &#x60;skipped&#x60;; &#x60;skippedWhy&#x60; counts the reasons. Starts one workflow run per kind of step (listed in &#x60;runs&#x60;, visible in the seller&#39;s Automation run history); the automation guardrails and plan limits apply to every step.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : CreateListingBulkAutomationResponse = apiInstance.createListingBulkAutomation()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkAutomation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkAutomation")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateListingBulkAutomationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListingBulkAutomationPreview"></a>
# **createListingBulkAutomationPreview**
> CreateAiExtractReceiptResponse createListingBulkAutomationPreview()

Preview a one-click bulk automation: which listings are eligible and why the others are skipped.

Body &#x60;{ verb, listingIds, params, filters? }&#x60;. &#x60;verb&#x60;: &#x60;offer_likers&#x60; (params &#x60;{ percent | amountCents, base?: \&quot;current\&quot; | \&quot;original\&quot;, shippingDiscount?, message?, platforms? }&#x60;: a private offer to likers, and to eBay watchers; each marketplace&#39;s minimum discount, cooldown and per-listing count apply, and no offer goes below the seller&#39;s offer floor or break-even), &#x60;share&#x60; (&#x60;{ platforms? }&#x60;), &#x60;relist&#x60; (&#x60;{ platforms?, minAgeDays? }&#x60;) or &#x60;price_drop&#x60; (&#x60;{ percent | amountCents, floorCents?, platforms? }&#x60;). Up to 500 listings. Each listing comes back with &#x60;eligible&#x60;, the &#x60;platforms&#x60; it runs on and why any copy was &#x60;skipped&#x60;; &#x60;skippedWhy&#x60; counts the reasons. Changes nothing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : CreateAiExtractReceiptResponse = apiInstance.createListingBulkAutomationPreview()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkAutomationPreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkAutomationPreview")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateAiExtractReceiptResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListingBulkCheckStatus"></a>
# **createListingBulkCheckStatus**
> CreateListingBulkDeleteResponse createListingBulkCheckStatus(createListingBulkDeleteRequest)

Check listing status on platforms

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkDeleteRequest : CreateListingBulkDeleteRequest =  // CreateListingBulkDeleteRequest | 
try {
    val result : CreateListingBulkDeleteResponse = apiInstance.createListingBulkCheckStatus(createListingBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkCheckStatus")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkCheckStatus")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest**|  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkCrosspost"></a>
# **createListingBulkCrosspost**
> CreateListingBulkCrosspostResponse createListingBulkCrosspost(createListingBulkCrosspostRequest)

Bulk crosspost (no delist phase)

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkCrosspostRequest : CreateListingBulkCrosspostRequest =  // CreateListingBulkCrosspostRequest | 
try {
    val result : CreateListingBulkCrosspostResponse = apiInstance.createListingBulkCrosspost(createListingBulkCrosspostRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkCrosspost")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkCrosspost")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkCrosspostRequest** | **CreateListingBulkCrosspostRequest**|  |

### Return type

**CreateListingBulkCrosspostResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkCrosspostPreflight"></a>
# **createListingBulkCrosspostPreflight**
> CreateListingBulkCrosspostPreflightResponse createListingBulkCrosspostPreflight(createListingBulkCrosspostPreflightRequest)

Preflight a bulk crosspost: which marketplaces can take the selection

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkCrosspostPreflightRequest : CreateListingBulkCrosspostPreflightRequest =  // CreateListingBulkCrosspostPreflightRequest | 
try {
    val result : CreateListingBulkCrosspostPreflightResponse = apiInstance.createListingBulkCrosspostPreflight(createListingBulkCrosspostPreflightRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkCrosspostPreflight")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkCrosspostPreflight")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkCrosspostPreflightRequest** | **CreateListingBulkCrosspostPreflightRequest**|  |

### Return type

**CreateListingBulkCrosspostPreflightResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkDelete"></a>
# **createListingBulkDelete**
> CreateListingBulkDeleteResponse createListingBulkDelete(createListingBulkDeleteRequest)

Bulk archive + delist

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkDeleteRequest : CreateListingBulkDeleteRequest =  // CreateListingBulkDeleteRequest | 
try {
    val result : CreateListingBulkDeleteResponse = apiInstance.createListingBulkDelete(createListingBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkDelete")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkDelete")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest**|  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkDelist"></a>
# **createListingBulkDelist**
> CreateListingBulkDeleteResponse createListingBulkDelist(createListingBulkDeleteRequest)

Bulk delist from platforms

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkDeleteRequest : CreateListingBulkDeleteRequest =  // CreateListingBulkDeleteRequest | 
try {
    val result : CreateListingBulkDeleteResponse = apiInstance.createListingBulkDelist(createListingBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkDelist")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkDelist")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest**|  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkDelistPreview"></a>
# **createListingBulkDelistPreview**
> CreateListingBulkDelistPreviewResponse createListingBulkDelistPreview(createListingBulkDeleteRequest)

Preview which marketplaces a delist would touch

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkDeleteRequest : CreateListingBulkDeleteRequest =  // CreateListingBulkDeleteRequest | 
try {
    val result : CreateListingBulkDelistPreviewResponse = apiInstance.createListingBulkDelistPreview(createListingBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkDelistPreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkDelistPreview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest**|  |

### Return type

**CreateListingBulkDelistPreviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkDuplicate"></a>
# **createListingBulkDuplicate**
> CreateListingBulkDuplicateResponse createListingBulkDuplicate(createListingBulkDuplicateRequest)

One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkDuplicateRequest : CreateListingBulkDuplicateRequest =  // CreateListingBulkDuplicateRequest | 
try {
    val result : CreateListingBulkDuplicateResponse = apiInstance.createListingBulkDuplicate(createListingBulkDuplicateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkDuplicate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkDuplicate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDuplicateRequest** | **CreateListingBulkDuplicateRequest**|  |

### Return type

**CreateListingBulkDuplicateResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkHardDelete"></a>
# **createListingBulkHardDelete**
> CreateListingBulkHardDeleteResponse createListingBulkHardDelete(createListingBulkDeleteRequest)

Permanently delete listings (live ones need allowLive)

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkDeleteRequest : CreateListingBulkDeleteRequest =  // CreateListingBulkDeleteRequest | 
try {
    val result : CreateListingBulkHardDeleteResponse = apiInstance.createListingBulkHardDelete(createListingBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkHardDelete")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkHardDelete")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest**|  |

### Return type

**CreateListingBulkHardDeleteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkRelist"></a>
# **createListingBulkRelist**
> CreateListingBulkDeleteResponse createListingBulkRelist(createListingBulkRelistRequest)

Bulk relist across platforms

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkRelistRequest : CreateListingBulkRelistRequest =  // CreateListingBulkRelistRequest | 
try {
    val result : CreateListingBulkDeleteResponse = apiInstance.createListingBulkRelist(createListingBulkRelistRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkRelist")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkRelist")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkRelistRequest** | **CreateListingBulkRelistRequest**|  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkUpdate"></a>
# **createListingBulkUpdate**
> CreateListingBulkUpdateResponse createListingBulkUpdate(createListingBulkUpdateRequest)

Bulk update listing fields

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkUpdateRequest : CreateListingBulkUpdateRequest =  // CreateListingBulkUpdateRequest | 
try {
    val result : CreateListingBulkUpdateResponse = apiInstance.createListingBulkUpdate(createListingBulkUpdateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkUpdate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkUpdate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkUpdateRequest** | **CreateListingBulkUpdateRequest**|  |

### Return type

**CreateListingBulkUpdateResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingBulkUpdatePreview"></a>
# **createListingBulkUpdatePreview**
> CreateListingBulkUpdatePreviewResponse createListingBulkUpdatePreview(createListingBulkUpdatePreviewRequest)

Preview a bulk listing field update

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingBulkUpdatePreviewRequest : CreateListingBulkUpdatePreviewRequest =  // CreateListingBulkUpdatePreviewRequest | 
try {
    val result : CreateListingBulkUpdatePreviewResponse = apiInstance.createListingBulkUpdatePreview(createListingBulkUpdatePreviewRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingBulkUpdatePreview")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingBulkUpdatePreview")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkUpdatePreviewRequest** | **CreateListingBulkUpdatePreviewRequest**|  |

### Return type

**CreateListingBulkUpdatePreviewResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingById"></a>
# **createListingById**
> CreateListingByIdResponse createListingById(createListingByIdRequest)

Fetch hydrated listings by ID

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingByIdRequest : CreateListingByIdRequest =  // CreateListingByIdRequest | 
try {
    val result : CreateListingByIdResponse = apiInstance.createListingById(createListingByIdRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingByIdRequest** | **CreateListingByIdRequest**|  |

### Return type

**CreateListingByIdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingChangeSetRevert"></a>
# **createListingChangeSetRevert**
> CreateListingChangeSetRevertResponse createListingChangeSetRevert(id)

Undo a change set.

Puts every listing of the change set back to its old values and pushes them to the marketplaces. Returns &#x60;changeSetId&#x60; (the undo, itself undoable), &#x60;reverted&#x60;, &#x60;skipped&#x60; ([{ listingId, field }]) and &#x60;bulkJobId&#x60;. 409 &#x60;change_set_already_reverted&#x60; when it was undone already; 400 &#x60;change_set_nothing_to_revert&#x60; when every field was edited again since, &#x60;change_set_revert_too_large&#x60; over 100 listings for fields other than title / description / price.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateListingChangeSetRevertResponse = apiInstance.createListingChangeSetRevert(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingChangeSetRevert")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingChangeSetRevert")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateListingChangeSetRevertResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListingCheckDuplicate"></a>
# **createListingCheckDuplicate**
> CreateListingCheckDuplicateResponse createListingCheckDuplicate(createListingCheckDuplicateRequest)

Check whether the seller already owns something matching this title/photo, and what to do about it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingCheckDuplicateRequest : CreateListingCheckDuplicateRequest =  // CreateListingCheckDuplicateRequest | 
try {
    val result : CreateListingCheckDuplicateResponse = apiInstance.createListingCheckDuplicate(createListingCheckDuplicateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingCheckDuplicate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingCheckDuplicate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingCheckDuplicateRequest** | **CreateListingCheckDuplicateRequest**|  | [optional]

### Return type

**CreateListingCheckDuplicateResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingCombine"></a>
# **createListingCombine**
> CreateListingCombineResponse createListingCombine(createListingMergeRequest)

Combine duplicate listings into one: sums their stock, delists and archives the rest.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingMergeRequest : CreateListingMergeRequest =  // CreateListingMergeRequest | 
try {
    val result : CreateListingCombineResponse = apiInstance.createListingCombine(createListingMergeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingCombine")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingCombine")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingMergeRequest** | **CreateListingMergeRequest**|  |

### Return type

**CreateListingCombineResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingCsvExport"></a>
# **createListingCsvExport**
> kotlin.String createListingCsvExport()

Export listings as CSV: the listings list query as &#x60;filter&#x60;, or &#x60;listingIds&#x60;, with &#x60;columns&#x60; [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : kotlin.String = apiInstance.createListingCsvExport()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingCsvExport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingCsvExport")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**kotlin.String**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListingCsvImportCommit"></a>
# **createListingCsvImportCommit**
> CreateListingCsvImportCommitResponse createListingCsvImportCommit(createListingCsvImportCommitRequest)

Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingCsvImportCommitRequest : CreateListingCsvImportCommitRequest =  // CreateListingCsvImportCommitRequest | 
try {
    val result : CreateListingCsvImportCommitResponse = apiInstance.createListingCsvImportCommit(createListingCsvImportCommitRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingCsvImportCommit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingCsvImportCommit")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingCsvImportCommitRequest** | **CreateListingCsvImportCommitRequest**|  |

### Return type

**CreateListingCsvImportCommitResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingCsvImportValidate"></a>
# **createListingCsvImportValidate**
> CreateListingCsvImportValidateResponse createListingCsvImportValidate(createListingCsvImportCommitRequest)

Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingCsvImportCommitRequest : CreateListingCsvImportCommitRequest =  // CreateListingCsvImportCommitRequest | 
try {
    val result : CreateListingCsvImportValidateResponse = apiInstance.createListingCsvImportValidate(createListingCsvImportCommitRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingCsvImportValidate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingCsvImportValidate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingCsvImportCommitRequest** | **CreateListingCsvImportCommitRequest**|  |

### Return type

**CreateListingCsvImportValidateResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingDelistOutcomeRetry"></a>
# **createListingDelistOutcomeRetry**
> CreateListingDelistOutcomeRetryResponse createListingDelistOutcomeRetry(id, createListingDelistOutcomeRetryRequest)

Retry a sale&#39;s failed delist on one marketplace.

Returns { saleId, platform, code, message }: &#x60;pending&#x60; when the delist was sent again, &#x60;already_delisted&#x60; when the listing is no longer live there. 404 &#x60;not_found&#x60; without that outcome; 409 &#x60;conflict&#x60; when it did not fail.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createListingDelistOutcomeRetryRequest : CreateListingDelistOutcomeRetryRequest =  // CreateListingDelistOutcomeRetryRequest | 
try {
    val result : CreateListingDelistOutcomeRetryResponse = apiInstance.createListingDelistOutcomeRetry(id, createListingDelistOutcomeRetryRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingDelistOutcomeRetry")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingDelistOutcomeRetry")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createListingDelistOutcomeRetryRequest** | **CreateListingDelistOutcomeRetryRequest**|  |

### Return type

**CreateListingDelistOutcomeRetryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingDiscrepancyResolve"></a>
# **createListingDiscrepancyResolve**
> CreateListingDiscrepancyResolveResponse createListingDiscrepancyResolve(id, discrepancyId, createListingDiscrepancyResolveRequest)

Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val discrepancyId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createListingDiscrepancyResolveRequest : CreateListingDiscrepancyResolveRequest =  // CreateListingDiscrepancyResolveRequest | 
try {
    val result : CreateListingDiscrepancyResolveResponse = apiInstance.createListingDiscrepancyResolve(id, discrepancyId, createListingDiscrepancyResolveRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingDiscrepancyResolve")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingDiscrepancyResolve")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **discrepancyId** | **java.util.UUID**|  |
 **createListingDiscrepancyResolveRequest** | **CreateListingDiscrepancyResolveRequest**|  |

### Return type

**CreateListingDiscrepancyResolveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingDuplicate"></a>
# **createListingDuplicate**
> CreateListingDuplicateResponse createListingDuplicate(id, createListingDuplicateRequest)

Copy a listing into 1-50 new drafts titled like the original (no \&quot;[COPY]\&quot; suffix; &#x60;duplicatedFromId&#x60; links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createListingDuplicateRequest : CreateListingDuplicateRequest =  // CreateListingDuplicateRequest | 
try {
    val result : CreateListingDuplicateResponse = apiInstance.createListingDuplicate(id, createListingDuplicateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingDuplicate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingDuplicate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createListingDuplicateRequest** | **CreateListingDuplicateRequest**|  |

### Return type

**CreateListingDuplicateResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingImportByUrl"></a>
# **createListingImportByUrl**
> CreateListingImportByUrlResponse createListingImportByUrl(id, createListingImportByUrlRequest)

Attach a real platform listing to this listing by pasting its live URL.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createListingImportByUrlRequest : CreateListingImportByUrlRequest =  // CreateListingImportByUrlRequest | 
try {
    val result : CreateListingImportByUrlResponse = apiInstance.createListingImportByUrl(id, createListingImportByUrlRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingImportByUrl")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingImportByUrl")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createListingImportByUrlRequest** | **CreateListingImportByUrlRequest**|  |

### Return type

**CreateListingImportByUrlResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingIssueDismiss"></a>
# **createListingIssueDismiss**
> CreateListingIssueDismissResponse createListingIssueDismiss(key, createListingIssueDismissRequest)

Dismiss a listing issue for 7 or 30 days, or for good.

Returns { key, until } (until null &#x3D; for good). The issue leaves the queue while it lasts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val key : kotlin.String = key_example // kotlin.String | The issue key (from GET /api/v1/listings/issues).
val createListingIssueDismissRequest : CreateListingIssueDismissRequest =  // CreateListingIssueDismissRequest | 
try {
    val result : CreateListingIssueDismissResponse = apiInstance.createListingIssueDismiss(key, createListingIssueDismissRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingIssueDismiss")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingIssueDismiss")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **kotlin.String**| The issue key (from GET /api/v1/listings/issues). |
 **createListingIssueDismissRequest** | **CreateListingIssueDismissRequest**|  |

### Return type

**CreateListingIssueDismissResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingIssueEbayVariation"></a>
# **createListingIssueEbayVariation**
> CreateListingIssueEbayVariationResponse createListingIssueEbayVariation(key, createListingIssueEbayVariationRequest)

Resolve an ebay_multi_variation issue: split into variations, or pick the one variation.

&#x60;split&#x60;: the listing becomes a variation group with one option per eBay variation (the listing itself is the first option; prices and available quantities come from eBay), so each variation syncs on its own. &#x60;pick&#x60; with &#x60;sku&#x60;: the listing is that one eBay variation; its SKU is sent with every price/stock update. Returns { key, action, message, groupListingId?, sku? }. 409 when the issue has cleared or the listing is already split / picked; 400 when a split is refused (e.g. a variation without a SKU on eBay).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val key : kotlin.String = key_example // kotlin.String | The issue key (from GET /api/v1/listings/issues).
val createListingIssueEbayVariationRequest : CreateListingIssueEbayVariationRequest =  // CreateListingIssueEbayVariationRequest | 
try {
    val result : CreateListingIssueEbayVariationResponse = apiInstance.createListingIssueEbayVariation(key, createListingIssueEbayVariationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingIssueEbayVariation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingIssueEbayVariation")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **kotlin.String**| The issue key (from GET /api/v1/listings/issues). |
 **createListingIssueEbayVariationRequest** | **CreateListingIssueEbayVariationRequest**|  |

### Return type

**CreateListingIssueEbayVariationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingIssueFix"></a>
# **createListingIssueFix**
> CreateListingIssueFixResponse createListingIssueFix(key)

Run a listing issue&#39;s one-click fix.

delist (sold_but_live, partially_delisted), push_quantity, apply_price (the suggested price), retry_publish, check_status or link_inventory. Returns { key, verb, status, message, bulkJobId }: status &#x60;queued&#x60; (sent to the marketplace), &#x60;done&#x60; or &#x60;cleared&#x60; (nothing left to fix). 400 &#x60;manual_fix&#x60; for add_sku.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val key : kotlin.String = key_example // kotlin.String | The issue key (from GET /api/v1/listings/issues).
try {
    val result : CreateListingIssueFixResponse = apiInstance.createListingIssueFix(key)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingIssueFix")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingIssueFix")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **kotlin.String**| The issue key (from GET /api/v1/listings/issues). |

### Return type

**CreateListingIssueFixResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListingMagicFill"></a>
# **createListingMagicFill**
> CreateListingMagicFillResponse createListingMagicFill(id, createListingMagicFillRequest)

Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createListingMagicFillRequest : CreateListingMagicFillRequest =  // CreateListingMagicFillRequest | 
try {
    val result : CreateListingMagicFillResponse = apiInstance.createListingMagicFill(id, createListingMagicFillRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingMagicFill")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingMagicFill")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createListingMagicFillRequest** | **CreateListingMagicFillRequest**|  |

### Return type

**CreateListingMagicFillResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingMarketplaceFit"></a>
# **createListingMarketplaceFit**
> CreateListingMarketplaceFitResponse createListingMarketplaceFit(createListingMarketplaceFitRequest)

Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.

Pass &#x60;listingIds&#x60; (up to 200), or describe the item with &#x60;categoryId&#x60; (master category), &#x60;brand&#x60; and &#x60;price&#x60; (major units); &#x60;platforms&#x60; narrows the marketplaces (default: every one you are connected to). Each row: &#x60;listPriceCents&#x60; (per-platform override, else your price rules), &#x60;feeCents&#x60; and &#x60;feeSource&#x60; (schedule | history | flat), &#x60;estNetCents&#x60;, your &#x60;medianDaysToSell&#x60; and 30-day &#x60;sellThrough&#x60; there over the last 365 days for that category/brand, &#x60;sampleSize&#x60;, &#x60;estimated&#x60; (the segment had fewer than 5 sales there, so your overall figures were used), &#x60;score&#x60;, &#x60;recommended&#x60; (top 3) and a plain-words &#x60;reason&#x60;. Best first. A listingIds set with none of yours is a 404.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingMarketplaceFitRequest : CreateListingMarketplaceFitRequest =  // CreateListingMarketplaceFitRequest | 
try {
    val result : CreateListingMarketplaceFitResponse = apiInstance.createListingMarketplaceFit(createListingMarketplaceFitRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingMarketplaceFit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingMarketplaceFit")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingMarketplaceFitRequest** | **CreateListingMarketplaceFitRequest**|  |

### Return type

**CreateListingMarketplaceFitResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingMerge"></a>
# **createListingMerge**
> CreateListingMergeResponse createListingMerge(createListingMergeRequest)

Merge the same item listed on different marketplaces into one listing; all stay live.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingMergeRequest : CreateListingMergeRequest =  // CreateListingMergeRequest | 
try {
    val result : CreateListingMergeResponse = apiInstance.createListingMerge(createListingMergeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingMerge")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingMerge")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingMergeRequest** | **CreateListingMergeRequest**|  |

### Return type

**CreateListingMergeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingPhotoCleanup"></a>
# **createListingPhotoCleanup**
> CreateListingPhotoCleanupResponse createListingPhotoCleanup(createListingPhotoCleanupRequest)

Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan&#39;s monthly photo edits (failed photos are free). Returns a jobId to poll.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingPhotoCleanupRequest : CreateListingPhotoCleanupRequest =  // CreateListingPhotoCleanupRequest | 
try {
    val result : CreateListingPhotoCleanupResponse = apiInstance.createListingPhotoCleanup(createListingPhotoCleanupRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingPhotoCleanup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingPhotoCleanup")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingPhotoCleanupRequest** | **CreateListingPhotoCleanupRequest**|  |

### Return type

**CreateListingPhotoCleanupResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingPhotoVariantRevert"></a>
# **createListingPhotoVariantRevert**
> CreateListingPhotoVariantRevertResponse createListingPhotoVariantRevert(variantId)

Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val variantId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateListingPhotoVariantRevertResponse = apiInstance.createListingPhotoVariantRevert(variantId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingPhotoVariantRevert")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingPhotoVariantRevert")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **variantId** | **java.util.UUID**|  |

### Return type

**CreateListingPhotoVariantRevertResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListingProposal"></a>
# **createListingProposal**
> ListingProposalResponse createListingProposal(createListingProposalRequest)

Propose listing changes for review.

Exactly one of: &#x60;{ listingIds, generate: { fields: [title, description, specifics, tags], instructions? } }&#x60; (the AI writes each listing in the background: 202 with &#x60;status: generating&#x60;, poll GET /:id), &#x60;{ items: [{ listingId, field, after }] }&#x60; (fields: title, description, price, condition, brand, size, colors, tags) or &#x60;{ rows }&#x60; (a bulk-update rows body with \&quot;set\&quot; ops only). Values equal to the listing&#39;s are dropped; ones the store&#39;s automation guardrails stop are &#x60;blocked&#x60; with a &#x60;reason&#x60;. 400 &#x60;ai_key_required&#x60; without a usable AI key, &#x60;proposal_not_stageable&#x60; for an op that is not a \&quot;set\&quot;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingProposalRequest : CreateListingProposalRequest =  // CreateListingProposalRequest | 
try {
    val result : ListingProposalResponse = apiInstance.createListingProposal(createListingProposalRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingProposal")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingProposal")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingProposalRequest** | **CreateListingProposalRequest**|  | [optional]

### Return type

**ListingProposalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingProposalApply"></a>
# **createListingProposalApply**
> CreateListingProposalApplyResponse createListingProposalApply(id, createListingProposalApplyRequest)

Approve proposed changes.

Writes the chosen pending items (&#x60;itemIds&#x60;, or &#x60;all: true&#x60;) to the listings and pushes them to the marketplaces. An item whose listing changed since it was proposed, or that the guardrails stop, is &#x60;blocked&#x60; instead. Returns &#x60;proposal&#x60;, &#x60;applied&#x60;, &#x60;blocked&#x60;, &#x60;failed&#x60; and &#x60;changeSetId&#x60; (undo it with POST /v1/listings/change-sets/:id/revert). 409 &#x60;proposal_not_ready&#x60; while the AI is still writing it; 400 &#x60;proposal_nothing_pending&#x60; when none of the items sent is still pending.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createListingProposalApplyRequest : CreateListingProposalApplyRequest =  // CreateListingProposalApplyRequest | 
try {
    val result : CreateListingProposalApplyResponse = apiInstance.createListingProposalApply(id, createListingProposalApplyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingProposalApply")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingProposalApply")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createListingProposalApplyRequest** | **CreateListingProposalApplyRequest**|  | [optional]

### Return type

**CreateListingProposalApplyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingProposalRegenerate"></a>
# **createListingProposalRegenerate**
> ListingProposalResponse createListingProposalRegenerate(id, createListingProposalRegenerateRequest)

Rewrite proposed changes with a new instruction.

The AI writes the chosen pending items (&#x60;itemIds&#x60;; none &#x3D; every pending one, at most 25 listings) again following &#x60;instructions&#x60;. Each counts as one AI enhancement. 409 &#x60;proposal_not_ready&#x60; while the AI is still writing it; 400 &#x60;proposal_nothing_pending&#x60; when none of the items sent is still pending.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createListingProposalRegenerateRequest : CreateListingProposalRegenerateRequest =  // CreateListingProposalRegenerateRequest | 
try {
    val result : ListingProposalResponse = apiInstance.createListingProposalRegenerate(id, createListingProposalRegenerateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingProposalRegenerate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingProposalRegenerate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createListingProposalRegenerateRequest** | **CreateListingProposalRegenerateRequest**|  | [optional]

### Return type

**ListingProposalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingProposalReject"></a>
# **createListingProposalReject**
> ListingProposalResponse createListingProposalReject(id, createInventoryCsvExportRequest)

Reject proposed changes.

Rejects the chosen pending items (&#x60;itemIds&#x60;; none &#x3D; every pending item). Nothing is written. 409 &#x60;proposal_not_ready&#x60; while the AI is still writing it; 400 &#x60;proposal_nothing_pending&#x60; when none of the items sent is still pending.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createInventoryCsvExportRequest : CreateInventoryCsvExportRequest =  // CreateInventoryCsvExportRequest | 
try {
    val result : ListingProposalResponse = apiInstance.createListingProposalReject(id, createInventoryCsvExportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingProposalReject")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingProposalReject")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createInventoryCsvExportRequest** | **CreateInventoryCsvExportRequest**|  | [optional]

### Return type

**ListingProposalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingPublishTaskDiscard"></a>
# **createListingPublishTaskDiscard**
> CreateListingPublishTaskDiscardResponse createListingPublishTaskDiscard(id)

Discard a failed publish task.

Moves a failed task to &#x60;done&#x60; as &#x60;discarded&#x60;; nothing is sent to the marketplace. 404 for a task that is not yours; 409 for one that is not failed or was already retried or discarded.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateListingPublishTaskDiscardResponse = apiInstance.createListingPublishTaskDiscard(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingPublishTaskDiscard")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingPublishTaskDiscard")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateListingPublishTaskDiscardResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListingPublishTaskRetry"></a>
# **createListingPublishTaskRetry**
> CreateListingPublishTaskRetryResponse createListingPublishTaskRetry(createListingPublishTaskRetryRequest)

Retry failed publish tasks.

Body &#x60;{ taskIds: uuid[] (1-200), confirmOverFreeQuota? }&#x60;. Returns &#x60;{ retried: [{ taskId, bulkJobId }], skipped: [{ taskId, reason }] }&#x60;: a task that is not failed, already live on the marketplace, or refused by a plan or marketplace limit is skipped with the reason, never an error for the whole call.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingPublishTaskRetryRequest : CreateListingPublishTaskRetryRequest =  // CreateListingPublishTaskRetryRequest | 
try {
    val result : CreateListingPublishTaskRetryResponse = apiInstance.createListingPublishTaskRetry(createListingPublishTaskRetryRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingPublishTaskRetry")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingPublishTaskRetry")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingPublishTaskRetryRequest** | **CreateListingPublishTaskRetryRequest**|  |

### Return type

**CreateListingPublishTaskRetryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingRevisionRestore"></a>
# **createListingRevisionRestore**
> CreateListingChangeSetRevertResponse createListingRevisionRestore(id, revisionId)

Restore a listing to an earlier version.

Puts the listing back to how it was before that revision: every field it or a later revision changed. 400 &#x60;revision_nothing_to_restore&#x60; when the listing already matches.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val revisionId : kotlin.String = revisionId_example // kotlin.String | 
try {
    val result : CreateListingChangeSetRevertResponse = apiInstance.createListingRevisionRestore(id, revisionId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingRevisionRestore")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingRevisionRestore")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **revisionId** | **kotlin.String**|  |

### Return type

**CreateListingChangeSetRevertResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListingSchedule"></a>
# **createListingSchedule**
> CreateListingScheduleResponse createListingSchedule(createListingScheduleRequest)

Schedule a publish, delist or relist of listings for a time, or on a drip over days.

&#x60;verb&#x60; publish (default), delist or relist. mode &#x60;at&#x60;: every listing at &#x60;at&#x60;. mode &#x60;drip&#x60;: &#x60;perDay&#x60; a day from &#x60;startAt&#x60;, or spread across &#x60;times&#x60; (\&quot;HH:MM\&quot; in &#x60;tz&#x60;) each day. publish: &#x60;platforms&#x60; &#x3D; where to publish (omitted &#x3D; keep the ones booked); new marketplaces pass the plan, the monthly crosspost cap and the fee check (&#x60;confirmOverFreeQuota&#x60;). delist / relist: &#x60;platforms&#x60; omitted &#x3D; every marketplace it is live on. Booking a listing again moves it. Returns { verb, scheduled, skipped[], firstAt, lastAt, days, message }.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingScheduleRequest : CreateListingScheduleRequest =  // CreateListingScheduleRequest | 
try {
    val result : CreateListingScheduleResponse = apiInstance.createListingSchedule(createListingScheduleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingSchedule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingSchedule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingScheduleRequest** | **CreateListingScheduleRequest**|  |

### Return type

**CreateListingScheduleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingSearchParse"></a>
# **createListingSearchParse**
> CreateListingSearchParseResponse createListingSearchParse(createListingSearchParseRequest)

Turn a request in words (\&quot;sold Nike over $50 this month\&quot;) into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in &#x60;dropped&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingSearchParseRequest : CreateListingSearchParseRequest =  // CreateListingSearchParseRequest | 
try {
    val result : CreateListingSearchParseResponse = apiInstance.createListingSearchParse(createListingSearchParseRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingSearchParse")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingSearchParse")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingSearchParseRequest** | **CreateListingSearchParseRequest**|  |

### Return type

**CreateListingSearchParseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingTagBulk"></a>
# **createListingTagBulk**
> CreateListingTagBulkResponse createListingTagBulk(createListingTagBulkRequest)

Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). &#x60;dryRun&#x60; reports what would change.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingTagBulkRequest : CreateListingTagBulkRequest =  // CreateListingTagBulkRequest | 
try {
    val result : CreateListingTagBulkResponse = apiInstance.createListingTagBulk(createListingTagBulkRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingTagBulk")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingTagBulk")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingTagBulkRequest** | **CreateListingTagBulkRequest**|  |

### Return type

**CreateListingTagBulkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingTagRename"></a>
# **createListingTagRename**
> CreateListingTagRenameResponse createListingTagRename(createListingTagRenameRequest)

Rename a tag on every listing; merges into &#x60;to&#x60; when it already exists.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createListingTagRenameRequest : CreateListingTagRenameRequest =  // CreateListingTagRenameRequest | 
try {
    val result : CreateListingTagRenameResponse = apiInstance.createListingTagRename(createListingTagRenameRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingTagRename")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingTagRename")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingTagRenameRequest** | **CreateListingTagRenameRequest**|  |

### Return type

**CreateListingTagRenameResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingUnschedule"></a>
# **createListingUnschedule**
> CreateListingUnscheduleResponse createListingUnschedule(id, createListingUnscheduleRequest)

Take a listing off the scheduled queue.

Clears its scheduled publish (a draft stays a draft) and cancels its pending delist / relist. &#x60;verb&#x60; or &#x60;actionId&#x60; clears only that booking. Returns { listingId, cleared, message }.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createListingUnscheduleRequest : CreateListingUnscheduleRequest =  // CreateListingUnscheduleRequest | 
try {
    val result : CreateListingUnscheduleResponse = apiInstance.createListingUnschedule(id, createListingUnscheduleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingUnschedule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingUnschedule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createListingUnscheduleRequest** | **CreateListingUnscheduleRequest**|  |

### Return type

**CreateListingUnscheduleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createListingWordCheck"></a>
# **createListingWordCheck**
> CreateListingWordCheckResponse createListingWordCheck()

Check a listing&#39;s words against the store&#39;s word alerts.

Body: { title?, description?, tags?, brand?, platforms? (marketplace ids; omitted &#x3D; only the rules that apply everywhere, reported as \&quot;all\&quot;), overrides? ({ &lt;platform&gt;: { title?, description?, tags?, brand? } }, checked instead for that marketplace) }. Returns &#x60;blocked&#x60; (marketplaces a block hit stops) and &#x60;results&#x60; [{ platform, blocked, reason, hits: [{ ruleId, pattern, match, field, tagIndex?, start, end, severity, note }] }]. Nothing is saved.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : CreateListingWordCheckResponse = apiInstance.createListingWordCheck()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingWordCheck")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingWordCheck")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateListingWordCheckResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createListingWordRule"></a>
# **createListingWordRule**
> CreateListingWordRuleResponse createListingWordRule()

Add a word alert to the store.

Body: { platform? (a marketplace id or \&quot;all\&quot;, default all), pattern (≤ 200 characters), match? (word: the whole word or phrase, any case | regex: your own pattern, any case), fields? (title, description, tags, brand; [] &#x3D; all), severity? (warn | block: a block hit stops that marketplace&#39;s publish), note?, enabled? }. A regex that matches empty text or nests repeats is a 400. Returns the rule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : CreateListingWordRuleResponse = apiInstance.createListingWordRule()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createListingWordRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createListingWordRule")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateListingWordRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createLiveDestination"></a>
# **createLiveDestination**
> LiveDestinationResponse createLiveDestination(createLiveDestinationRequest)

Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createLiveDestinationRequest : CreateLiveDestinationRequest =  // CreateLiveDestinationRequest | 
try {
    val result : LiveDestinationResponse = apiInstance.createLiveDestination(createLiveDestinationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createLiveDestination")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createLiveDestination")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLiveDestinationRequest** | **CreateLiveDestinationRequest**|  | [optional]

### Return type

**LiveDestinationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLiveDestinationTest"></a>
# **createLiveDestinationTest**
> LiveDestinationResponse createLiveDestinationTest(id)

Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : LiveDestinationResponse = apiInstance.createLiveDestinationTest(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createLiveDestinationTest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createLiveDestinationTest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**LiveDestinationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createLiveStream"></a>
# **createLiveStream**
> LiveStreamResponse createLiveStream(createLiveStreamRequest)

Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); &#x60;fromVault&#x60; names those that ship from your Crossly vault.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createLiveStreamRequest : CreateLiveStreamRequest =  // CreateLiveStreamRequest | 
try {
    val result : LiveStreamResponse = apiInstance.createLiveStream(createLiveStreamRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createLiveStream")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createLiveStream")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLiveStreamRequest** | **CreateLiveStreamRequest**|  |

### Return type

**LiveStreamResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLiveStreamClip"></a>
# **createLiveStreamClip**
> CreateLiveStreamClipResponse createLiveStreamClip(id, createLiveStreamClipRequest)

Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createLiveStreamClipRequest : CreateLiveStreamClipRequest =  // CreateLiveStreamClipRequest | 
try {
    val result : CreateLiveStreamClipResponse = apiInstance.createLiveStreamClip(id, createLiveStreamClipRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createLiveStreamClip")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createLiveStreamClip")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createLiveStreamClipRequest** | **CreateLiveStreamClipRequest**|  | [optional]

### Return type

**CreateLiveStreamClipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLiveStreamConnection"></a>
# **createLiveStreamConnection**
> CreateLiveStreamConnectionResponse createLiveStreamConnection(id)

The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured&#x3D;false (with a reason) when the deployment has no streaming provider.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateLiveStreamConnectionResponse = apiInstance.createLiveStreamConnection(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createLiveStreamConnection")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createLiveStreamConnection")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateLiveStreamConnectionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createLiveStreamConnectionRotate"></a>
# **createLiveStreamConnectionRotate**
> CreateLiveStreamConnectionResponse createLiveStreamConnectionRotate(id)

Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateLiveStreamConnectionResponse = apiInstance.createLiveStreamConnectionRotate(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createLiveStreamConnectionRotate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createLiveStreamConnectionRotate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateLiveStreamConnectionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createLiveStreamEnd"></a>
# **createLiveStreamEnd**
> LiveStreamResponse createLiveStreamEnd(id)

End the show. Idempotent.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : LiveStreamResponse = apiInstance.createLiveStreamEnd(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createLiveStreamEnd")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createLiveStreamEnd")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**LiveStreamResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createLiveStreamNextLineup"></a>
# **createLiveStreamNextLineup**
> CreateLiveStreamNextLineupResponse createLiveStreamNextLineup(createLiveStreamNextLineupRequest)

Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createLiveStreamNextLineupRequest : CreateLiveStreamNextLineupRequest =  // CreateLiveStreamNextLineupRequest | 
try {
    val result : CreateLiveStreamNextLineupResponse = apiInstance.createLiveStreamNextLineup(createLiveStreamNextLineupRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createLiveStreamNextLineup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createLiveStreamNextLineup")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLiveStreamNextLineupRequest** | **CreateLiveStreamNextLineupRequest**|  |

### Return type

**CreateLiveStreamNextLineupResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLiveStreamPinLaunch"></a>
# **createLiveStreamPinLaunch**
> OkResponse createLiveStreamPinLaunch(id)

Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns &#x60;{ ok }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : OkResponse = apiInstance.createLiveStreamPinLaunch(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createLiveStreamPinLaunch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createLiveStreamPinLaunch")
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

<a name="createLiveStreamStart"></a>
# **createLiveStreamStart**
> LiveStreamResponse createLiveStreamStart(id)

Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : LiveStreamResponse = apiInstance.createLiveStreamStart(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createLiveStreamStart")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createLiveStreamStart")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**LiveStreamResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createPassport"></a>
# **createPassport**
> PassportResponse createPassport(createPassportRequest)

Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createPassportRequest : CreatePassportRequest =  // CreatePassportRequest | 
try {
    val result : PassportResponse = apiInstance.createPassport(createPassportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createPassport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createPassport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPassportRequest** | **CreatePassportRequest**|  |

### Return type

**PassportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPassportDraft"></a>
# **createPassportDraft**
> PassportDraftResponse createPassportDraft(createPassportDraftRequest)

Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createPassportDraftRequest : CreatePassportDraftRequest =  // CreatePassportDraftRequest | 
try {
    val result : PassportDraftResponse = apiInstance.createPassportDraft(createPassportDraftRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createPassportDraft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createPassportDraft")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPassportDraftRequest** | **CreatePassportDraftRequest**|  | [optional]

### Return type

**PassportDraftResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPassportDraftActivate"></a>
# **createPassportDraftActivate**
> PassportDraftResponse createPassportDraftActivate(id)

Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : PassportDraftResponse = apiInstance.createPassportDraftActivate(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createPassportDraftActivate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createPassportDraftActivate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**PassportDraftResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createPassportDraftCaptureLink"></a>
# **createPassportDraftCaptureLink**
> CreatePassportDraftCaptureLinkResponse createPassportDraftCaptureLink(id)

A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreatePassportDraftCaptureLinkResponse = apiInstance.createPassportDraftCaptureLink(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createPassportDraftCaptureLink")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createPassportDraftCaptureLink")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreatePassportDraftCaptureLinkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createPassportPrint"></a>
# **createPassportPrint**
> CreatePassportPrintResponse createPassportPrint(createPassportPrintRequest)

Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createPassportPrintRequest : CreatePassportPrintRequest =  // CreatePassportPrintRequest | 
try {
    val result : CreatePassportPrintResponse = apiInstance.createPassportPrint(createPassportPrintRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createPassportPrint")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createPassportPrint")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPassportPrintRequest** | **CreatePassportPrintRequest**|  | [optional]

### Return type

**CreatePassportPrintResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createPassportRevoke"></a>
# **createPassportRevoke**
> PassportResponse createPassportRevoke(id)

Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : PassportResponse = apiInstance.createPassportRevoke(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createPassportRevoke")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createPassportRevoke")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**PassportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createPassportTag"></a>
# **createPassportTag**
> PassportResponse createPassportTag(id, createPassportTagRequest)

Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createPassportTagRequest : CreatePassportTagRequest =  // CreatePassportTagRequest | 
try {
    val result : PassportResponse = apiInstance.createPassportTag(id, createPassportTagRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createPassportTag")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createPassportTag")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createPassportTagRequest** | **CreatePassportTagRequest**|  |

### Return type

**PassportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createRentalBulkRentable"></a>
# **createRentalBulkRentable**
> CreateRentalBulkRentableResponse createRentalBulkRentable(createRentalBulkRentableRequest)

Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createRentalBulkRentableRequest : CreateRentalBulkRentableRequest =  // CreateRentalBulkRentableRequest | 
try {
    val result : CreateRentalBulkRentableResponse = apiInstance.createRentalBulkRentable(createRentalBulkRentableRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createRentalBulkRentable")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createRentalBulkRentable")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createRentalBulkRentableRequest** | **CreateRentalBulkRentableRequest**|  |

### Return type

**CreateRentalBulkRentableResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createShopLimitRequest"></a>
# **createShopLimitRequest**
> CreateShopLimitRequestResponse createShopLimitRequest(createShopLimitRequestRequest)

Ask for a higher Crossly Shop selling limit.

One pending request at a time (409 otherwise). Approved on the spot when your last 90 days are clean (no auto-cancelled orders, disputes lost or chargebacks lost) and every number asked is at most twice your current limit; otherwise Crossly staff review it. &#x60;valueCents&#x60; is US cents.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createShopLimitRequestRequest : CreateShopLimitRequestRequest =  // CreateShopLimitRequestRequest | 
try {
    val result : CreateShopLimitRequestResponse = apiInstance.createShopLimitRequest(createShopLimitRequestRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createShopLimitRequest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createShopLimitRequest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createShopLimitRequestRequest** | **CreateShopLimitRequestRequest**|  |

### Return type

**CreateShopLimitRequestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createStory"></a>
# **createStory**
> CreateStoryResponse createStory(createStoryRequest)

Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createStoryRequest : CreateStoryRequest =  // CreateStoryRequest | 
try {
    val result : CreateStoryResponse = apiInstance.createStory(createStoryRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createStory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createStory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStoryRequest** | **CreateStoryRequest**|  |

### Return type

**CreateStoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVariationGroup"></a>
# **createVariationGroup**
> CreateVariationGroupResponse createVariationGroup(createVariationGroupRequest)

Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\&quot;buy any 3\&quot;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createVariationGroupRequest : CreateVariationGroupRequest =  // CreateVariationGroupRequest | 
try {
    val result : CreateVariationGroupResponse = apiInstance.createVariationGroup(createVariationGroupRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createVariationGroup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createVariationGroup")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVariationGroupRequest** | **CreateVariationGroupRequest**|  |

### Return type

**CreateVariationGroupResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVariationGroupGenerate"></a>
# **createVariationGroupGenerate**
> CreateVariationGroupGenerateResponse createVariationGroupGenerate(createVariationGroupGenerateRequest)

Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createVariationGroupGenerateRequest : CreateVariationGroupGenerateRequest =  // CreateVariationGroupGenerateRequest | 
try {
    val result : CreateVariationGroupGenerateResponse = apiInstance.createVariationGroupGenerate(createVariationGroupGenerateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createVariationGroupGenerate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createVariationGroupGenerate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVariationGroupGenerateRequest** | **CreateVariationGroupGenerateRequest**|  |

### Return type

**CreateVariationGroupGenerateResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVariationGroupGenerateMatrix"></a>
# **createVariationGroupGenerateMatrix**
> CreateVariationGroupGenerateMatrixResponse createVariationGroupGenerateMatrix(createVariationGroupGenerateMatrixRequest)

Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createVariationGroupGenerateMatrixRequest : CreateVariationGroupGenerateMatrixRequest =  // CreateVariationGroupGenerateMatrixRequest | 
try {
    val result : CreateVariationGroupGenerateMatrixResponse = apiInstance.createVariationGroupGenerateMatrix(createVariationGroupGenerateMatrixRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createVariationGroupGenerateMatrix")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createVariationGroupGenerateMatrix")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVariationGroupGenerateMatrixRequest** | **CreateVariationGroupGenerateMatrixRequest**|  |

### Return type

**CreateVariationGroupGenerateMatrixResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVariationGroupPublish"></a>
# **createVariationGroupPublish**
> CreateVariationGroupPublishResponse createVariationGroupPublish(id, createVariationGroupPublishRequest)

Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val createVariationGroupPublishRequest : CreateVariationGroupPublishRequest =  // CreateVariationGroupPublishRequest | 
try {
    val result : CreateVariationGroupPublishResponse = apiInstance.createVariationGroupPublish(id, createVariationGroupPublishRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createVariationGroupPublish")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createVariationGroupPublish")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createVariationGroupPublishRequest** | **CreateVariationGroupPublishRequest**|  |

### Return type

**CreateVariationGroupPublishResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVideoStudioFinalize"></a>
# **createVideoStudioFinalize**
> CreateVideoStudioFinalizeResponse createVideoStudioFinalize(createVideoStudioFinalizeRequest)

Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing&#39;s video.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val createVideoStudioFinalizeRequest : CreateVideoStudioFinalizeRequest =  // CreateVideoStudioFinalizeRequest | 
try {
    val result : CreateVideoStudioFinalizeResponse = apiInstance.createVideoStudioFinalize(createVideoStudioFinalizeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createVideoStudioFinalize")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createVideoStudioFinalize")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVideoStudioFinalizeRequest** | **CreateVideoStudioFinalizeRequest**|  | [optional]

### Return type

**CreateVideoStudioFinalizeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createVideoStudioUploadUrl"></a>
# **createVideoStudioUploadUrl**
> CreateVideoStudioUploadUrlResponse createVideoStudioUploadUrl()

Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : CreateVideoStudioUploadUrlResponse = apiInstance.createVideoStudioUploadUrl()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#createVideoStudioUploadUrl")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#createVideoStudioUploadUrl")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateVideoStudioUploadUrlResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteEvent"></a>
# **deleteEvent**
> DeleteEventResponse deleteEvent(id)

Delete a draft, or cancel a published event (its page then says it was called off).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteEventResponse = apiInstance.deleteEvent(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#deleteEvent")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#deleteEvent")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteEventResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteListing"></a>
# **deleteListing**
> DeleteListingResponse deleteListing(id, platforms, platformListingIds)

Delist a listing (optionally narrowed to specific platforms via ?platforms&#x3D;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated platform slugs to limit the delist fan-out.
val platformListingIds : kotlin.String = platformListingIds_example // kotlin.String | Comma-separated platform listing ids — end only those copies (e.g. one eBay site's copy).
try {
    val result : DeleteListingResponse = apiInstance.deleteListing(id, platforms, platformListingIds)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#deleteListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#deleteListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **platforms** | **kotlin.String**| Comma-separated platform slugs to limit the delist fan-out. | [optional]
 **platformListingIds** | **kotlin.String**| Comma-separated platform listing ids — end only those copies (e.g. one eBay site&#39;s copy). | [optional]

### Return type

**DeleteListingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteListingTag"></a>
# **deleteListingTag**
> UpdatedResponse deleteListingTag(tag)

Remove a tag (any case) from every listing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val tag : kotlin.String = tag_example // kotlin.String | 
try {
    val result : UpdatedResponse = apiInstance.deleteListingTag(tag)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#deleteListingTag")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#deleteListingTag")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tag** | **kotlin.String**|  |

### Return type

**UpdatedResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteListingWordRule"></a>
# **deleteListingWordRule**
> DeleteListingWordRuleResponse deleteListingWordRule(id)

Remove a word alert.

Removes the store&#39;s own rule (&#x60;deleted: true&#x60;). For a built-in it removes the store&#39;s changes, so Crossly&#39;s version applies again (&#x60;deleted: false&#x60;, &#x60;rule&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteListingWordRuleResponse = apiInstance.deleteListingWordRule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#deleteListingWordRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#deleteListingWordRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteListingWordRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteLiveClip"></a>
# **deleteLiveClip**
> DeleteLiveClipResponse deleteLiveClip(clipId)

Take a clip down.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val clipId : kotlin.String = clipId_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteLiveClip(clipId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#deleteLiveClip")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#deleteLiveClip")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clipId** | **kotlin.String**|  |

### Return type

**DeleteLiveClipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteLiveDestination"></a>
# **deleteLiveDestination**
> DeleteStoryResponse deleteLiveDestination(id)

Remove a simulcast destination. Refused while a live show is sending to it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteStoryResponse = apiInstance.deleteLiveDestination(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#deleteLiveDestination")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#deleteLiveDestination")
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

<a name="deleteLiveStreamPinLaunch"></a>
# **deleteLiveStreamPinLaunch**
> OkResponse deleteLiveStreamPinLaunch(id)

Unpin the launch from your live show. Returns &#x60;{ ok }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : OkResponse = apiInstance.deleteLiveStreamPinLaunch(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#deleteLiveStreamPinLaunch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#deleteLiveStreamPinLaunch")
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

<a name="deleteRentalOffer"></a>
# **deleteRentalOffer**
> DeleteLiveClipResponse deleteRentalOffer(platformListingId)

Stop offering a listing for rent (existing bookings stand).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val platformListingId : kotlin.String = platformListingId_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteRentalOffer(platformListingId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#deleteRentalOffer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#deleteRentalOffer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platformListingId** | **kotlin.String**|  |

### Return type

**DeleteLiveClipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteStory"></a>
# **deleteStory**
> DeleteStoryResponse deleteStory(id)

Take one story slide down before it expires.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteStoryResponse = apiInstance.deleteStory(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#deleteStory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#deleteStory")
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

<a name="deleteVariationGroup"></a>
# **deleteVariationGroup**
> DeleteLiveClipResponse deleteVariationGroup(id)

Dissolve a group. Its options stay as ordinary listings.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteLiveClipResponse = apiInstance.deleteVariationGroup(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#deleteVariationGroup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#deleteVariationGroup")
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

<a name="getEvent"></a>
# **getEvent**
> EventResponse getEvent(id)

One of your events.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : EventResponse = apiInstance.getEvent(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getEvent")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getEvent")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**EventResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getEventAnalytic"></a>
# **getEventAnalytic**
> GetEventAnalyticResponse getEventAnalytic(id)

Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetEventAnalyticResponse = apiInstance.getEventAnalytic(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getEventAnalytic")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getEventAnalytic")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetEventAnalyticResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListing"></a>
# **getListing**
> GetListingResponse getListing(id)

Get one listing with its platform rows.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetListingResponse = apiInstance.getListing(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetListingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingChangeSet"></a>
# **getListingChangeSet**
> GetListingChangeSetResponse getListingChangeSet(id)

Get a change set with its revisions.

The change set and up to 200 of its revisions, each with its field &#x60;diff&#x60; ({ field: { from, to } }).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetListingChangeSetResponse = apiInstance.getListingChangeSet(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListingChangeSet")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListingChangeSet")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetListingChangeSetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingCsvColumn"></a>
# **getListingCsvColumn**
> GetListingCsvColumnResponse getListingCsvColumn()

The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : GetListingCsvColumnResponse = apiInstance.getListingCsvColumn()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListingCsvColumn")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListingCsvColumn")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetListingCsvColumnResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingDefault"></a>
# **getListingDefault**
> GetListingDefaultResponse getListingDefault()

Get the store&#39;s listing defaults.

&#x60;ai&#x60; ({ tone: neutral | friendly | professional | humorous, length: standard | concise, &#x60;fillOptionalFields&#x60;, &#x60;instructions&#x60; { title, description, condition }, &#x60;templates&#x60; [{ id, name, prompt }] }), &#x60;descriptionFooter&#x60; (appended to every published description), &#x60;marketplaceFooters&#x60; (a marketplace&#39;s own footer, instead of the store&#39;s), &#x60;defaultMarketplaces&#x60; (where a new listing starts; [] &#x3D; every listable one), &#x60;photoFit&#x60; (marketplace id → crop | pad_white | pad_black: how its photos are fitted to its frame on publish; absent &#x3D; as uploaded), &#x60;staleAfterDays&#x60;, &#x60;requireSku&#x60; and &#x60;version&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : GetListingDefaultResponse = apiInstance.getListingDefault()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListingDefault")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListingDefault")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetListingDefaultResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingFacet"></a>
# **getListingFacet**
> GetListingFacetResponse getListingFacet()

Distinct brands + categories across listings + inventory.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : GetListingFacetResponse = apiInstance.getListingFacet()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListingFacet")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListingFacet")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetListingFacetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingIssueEbayVariation"></a>
# **getListingIssueEbayVariation**
> GetListingIssueEbayVariationResponse getListingIssueEbayVariation(key)

An ebay_multi_variation issue&#39;s eBay variations, read live from eBay.

For an &#x60;ebay_multi_variation&#x60; issue (an eBay listing with variations that Crossly holds as one listing, so eBay refuses its price and stock updates). Returns { data: { key, itemId, title, url, axes, variations: [{ sku, specifics, label, price, currency, available, pictureUrl }], splitBlockedReason } }. Resolve it with POST /api/v1/listings/issues/:key/ebay-variations.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val key : kotlin.String = key_example // kotlin.String | The issue key (from GET /api/v1/listings/issues).
try {
    val result : GetListingIssueEbayVariationResponse = apiInstance.getListingIssueEbayVariation(key)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListingIssueEbayVariation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListingIssueEbayVariation")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **kotlin.String**| The issue key (from GET /api/v1/listings/issues). |

### Return type

**GetListingIssueEbayVariationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingPhotoCleanup"></a>
# **getListingPhotoCleanup**
> GetListingPhotoCleanupResponse getListingPhotoCleanup(jobId)

A photo cleanup&#39;s progress and every photo it replaced (sourceUrl → url, with the variant id to revert).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val jobId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetListingPhotoCleanupResponse = apiInstance.getListingPhotoCleanup(jobId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListingPhotoCleanup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListingPhotoCleanup")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **jobId** | **java.util.UUID**|  |

### Return type

**GetListingPhotoCleanupResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingProposal"></a>
# **getListingProposal**
> ListingProposalResponse getListingProposal(id)

Get a proposal with its items.

Every item: the listing, the &#x60;field&#x60;, &#x60;before&#x60; (its value when proposed) and &#x60;after&#x60; (the proposed value), &#x60;status&#x60; and, when blocked or failed, the &#x60;reason&#x60;. Poll it while &#x60;status&#x60; is &#x60;generating&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListingProposalResponse = apiInstance.getListingProposal(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListingProposal")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListingProposal")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListingProposalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingReadiness"></a>
# **getListingReadiness**
> GetListingReadinessResponse getListingReadiness(id, platforms)

Check whether a listing has everything each marketplace requires before publishing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated platform ids.
try {
    val result : GetListingReadinessResponse = apiInstance.getListingReadiness(id, platforms)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListingReadiness")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListingReadiness")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **platforms** | **kotlin.String**| Comma-separated platform ids. | [optional]

### Return type

**GetListingReadinessResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingSkuExist"></a>
# **getListingSkuExist**
> GetListingSkuExistResponse getListingSkuExist(sku)

Check whether a SKU is already used by one of this user&#39;s items.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val sku : kotlin.String = sku_example // kotlin.String | 
try {
    val result : GetListingSkuExistResponse = apiInstance.getListingSkuExist(sku)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListingSkuExist")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListingSkuExist")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sku** | **kotlin.String**|  |

### Return type

**GetListingSkuExistResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getListingWordRule"></a>
# **getListingWordRule**
> GetListingWordRuleResponse getListingWordRule()

List the store&#39;s word alerts.

&#x60;rules&#x60;: [{ id, platform (a marketplace id or \&quot;all\&quot;), pattern, match (word | regex), fields ([] &#x3D; title, description, tags and brand), severity (warn | block), note, enabled, builtIn }]. Crossly&#39;s built-ins come first with id &#x60;default:&lt;key&gt;&#x60;; a block-severity hit stops that marketplace&#39;s publish.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : GetListingWordRuleResponse = apiInstance.getListingWordRule()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getListingWordRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getListingWordRule")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetListingWordRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLiveDestination"></a>
# **getLiveDestination**
> GetLiveDestinationResponse getLiveDestination()

The store&#39;s simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported&#x3D;false when this deployment&#39;s video provider cannot re-broadcast.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : GetLiveDestinationResponse = apiInstance.getLiveDestination()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getLiveDestination")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getLiveDestination")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetLiveDestinationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLiveSetting"></a>
# **getLiveSetting**
> GetLiveSettingResponse getLiveSetting()

The store&#39;s live-show defaults: the control room&#39;s preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool&#39;s starting entry rule (follow | comment + keyword | tip) and winner count.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : GetLiveSettingResponse = apiInstance.getLiveSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getLiveSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getLiveSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetLiveSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLiveShowUpcoming"></a>
# **getLiveShowUpcoming**
> GetLiveShowUpcomingResponse getLiveShowUpcoming(include)

Your shows that can still take listings (scheduled or live), soonest first. include&#x3D;whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val include : kotlin.String = include_example // kotlin.String | 
try {
    val result : GetLiveShowUpcomingResponse = apiInstance.getLiveShowUpcoming(include)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getLiveShowUpcoming")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getLiveShowUpcoming")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **include** | **kotlin.String**|  | [optional]

### Return type

**GetLiveShowUpcomingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLiveStreamAnalytic"></a>
# **getLiveStreamAnalytic**
> GetLiveStreamAnalyticResponse getLiveStreamAnalytic(id)

A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetLiveStreamAnalyticResponse = apiInstance.getLiveStreamAnalytic(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getLiveStreamAnalytic")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getLiveStreamAnalytic")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetLiveStreamAnalyticResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLiveStreamDestination"></a>
# **getLiveStreamDestination**
> GetLiveStreamDestinationResponse getLiveStreamDestination(id)

Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly&#39;s chat and checkout.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetLiveStreamDestinationResponse = apiInstance.getLiveStreamDestination(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getLiveStreamDestination")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getLiveStreamDestination")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetLiveStreamDestinationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLiveStreamPromote"></a>
# **getLiveStreamPromote**
> GetLiveStreamPromoteResponse getLiveStreamPromote(id)

A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetLiveStreamPromoteResponse = apiInstance.getLiveStreamPromote(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getLiveStreamPromote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getLiveStreamPromote")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetLiveStreamPromoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLiveStreamPromoteSetting"></a>
# **getLiveStreamPromoteSetting**
> GetLiveStreamPromoteSettingResponse getLiveStreamPromoteSetting()

Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : GetLiveStreamPromoteSettingResponse = apiInstance.getLiveStreamPromoteSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getLiveStreamPromoteSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getLiveStreamPromoteSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetLiveStreamPromoteSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLiveStreamRecap"></a>
# **getLiveStreamRecap**
> GetLiveStreamRecapResponse getLiveStreamRecap(id)

The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetLiveStreamRecapResponse = apiInstance.getLiveStreamRecap(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getLiveStreamRecap")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getLiveStreamRecap")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetLiveStreamRecapResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPassport"></a>
# **getPassport**
> GetPassportResponse getPassport(id)

One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetPassportResponse = apiInstance.getPassport(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getPassport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getPassport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetPassportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPassportDraft"></a>
# **getPassportDraft**
> PassportDraftResponse getPassportDraft(id)

A passport draft and its passports (photos, serial, tag and label state of each).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : PassportDraftResponse = apiInstance.getPassportDraft(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getPassportDraft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getPassportDraft")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**PassportDraftResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPassportPrint"></a>
# **getPassportPrint**
> GetPassportPrintResponse getPassportPrint(jobId)

Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val jobId : kotlin.String = jobId_example // kotlin.String | 
try {
    val result : GetPassportPrintResponse = apiInstance.getPassportPrint(jobId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getPassportPrint")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getPassportPrint")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **jobId** | **kotlin.String**|  |

### Return type

**GetPassportPrintResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPricingSetting"></a>
# **getPricingSetting**
> GetPricingSettingResponse getPricingSetting()

Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : GetPricingSettingResponse = apiInstance.getPricingSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getPricingSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getPricingSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetPricingSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPricingSoldComp"></a>
# **getPricingSoldComp**
> GetPricingSoldCompResponse getPricingSoldComp(marketSkuId, condition, listingId)

What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val marketSkuId : kotlin.String = marketSkuId_example // kotlin.String | 
val condition : kotlin.String = condition_example // kotlin.String | 
val listingId : kotlin.String = listingId_example // kotlin.String | 
try {
    val result : GetPricingSoldCompResponse = apiInstance.getPricingSoldComp(marketSkuId, condition, listingId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getPricingSoldComp")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getPricingSoldComp")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketSkuId** | **kotlin.String**|  | [optional]
 **condition** | **kotlin.String**|  | [optional]
 **listingId** | **kotlin.String**|  | [optional]

### Return type

**GetPricingSoldCompResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getRentalPolicy"></a>
# **getRentalPolicy**
> GetRentalPolicyResponse getRentalPolicy(listingId)

The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val listingId : kotlin.String = listingId_example // kotlin.String | 
try {
    val result : GetRentalPolicyResponse = apiInstance.getRentalPolicy(listingId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getRentalPolicy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getRentalPolicy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **listingId** | **kotlin.String**|  | [optional]

### Return type

**GetRentalPolicyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getRentalSetting"></a>
# **getRentalSetting**
> GetRentalSettingResponse getRentalSetting()

The store’s rental defaults (every item inherits them) and its payout timing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : GetRentalSettingResponse = apiInstance.getRentalSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getRentalSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getRentalSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetRentalSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getShopLimit"></a>
# **getShopLimit**
> GetShopLimitResponse getShopLimit()

Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.

Per seller account, shared by all your stores. Counts live + scheduled Crossly Shop listings once each; value is the US-dollar shop price x quantity (an auction at max(start, reserve, buy-now)). Drafts, sold/ended listings and Trade Block posts are not counted, and selling frees space at once. &#x60;unlimited&#x60; is true for sandbox sellers.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : GetShopLimitResponse = apiInstance.getShopLimit()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getShopLimit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getShopLimit")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetShopLimitResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStockxCatalog"></a>
# **getStockxCatalog**
> GetStockxCatalogResponse getStockxCatalog(q, page, pageSize)

Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val q : kotlin.String = q_example // kotlin.String | 
val page : kotlin.Int = 56 // kotlin.Int | 
val pageSize : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : GetStockxCatalogResponse = apiInstance.getStockxCatalog(q, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getStockxCatalog")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getStockxCatalog")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  |
 **page** | **kotlin.Int**|  | [optional]
 **pageSize** | **kotlin.Int**|  | [optional]

### Return type

**GetStockxCatalogResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStockxCatalogVariantMarketData"></a>
# **getStockxCatalogVariantMarketData**
> GetStockxCatalogVariantMarketDataResponse getStockxCatalogVariantMarketData(productId, variantId, currency)

Lowest ask, highest bid and suggested prices for one StockX size.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val productId : kotlin.String = productId_example // kotlin.String | 
val variantId : kotlin.String = variantId_example // kotlin.String | 
val currency : kotlin.String = currency_example // kotlin.String | 
try {
    val result : GetStockxCatalogVariantMarketDataResponse = apiInstance.getStockxCatalogVariantMarketData(productId, variantId, currency)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getStockxCatalogVariantMarketData")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getStockxCatalogVariantMarketData")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **productId** | **kotlin.String**|  |
 **variantId** | **kotlin.String**|  |
 **currency** | **kotlin.String**|  | [optional]

### Return type

**GetStockxCatalogVariantMarketDataResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getStoryAnalytic"></a>
# **getStoryAnalytic**
> GetStoryAnalyticResponse getStoryAnalytic(id)

One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetStoryAnalyticResponse = apiInstance.getStoryAnalytic(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#getStoryAnalytic")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#getStoryAnalytic")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetStoryAnalyticResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listCalendar"></a>
# **listCalendar**
> ListCalendarResponse listCalendar(from, to, kinds)

Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.

Soonest first. Each entry: &#x60;kind&#x60;, &#x60;source&#x60; (the exact feature, e.g. brand_drop or auction), &#x60;title&#x60;, &#x60;startsAt&#x60; / &#x60;endsAt&#x60; (ISO 8601; an all-day entry runs 00:00Z to 00:00Z the day after its last), &#x60;href&#x60; (the dashboard page that manages it) and &#x60;conflict&#x60; with &#x60;conflicts[]&#x60; ({ id, reason }) when it clashes with another entry: a drop during a live show, a timed sale while you are on vacation. Default window: a week back to 60 days ahead; at most 186 days. &#x60;meta.partial&#x60; is true when a source could not be read.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val from : kotlin.String = from_example // kotlin.String | Start: YYYY-MM-DD or an ISO 8601 date-time.
val to : kotlin.String = to_example // kotlin.String | End: YYYY-MM-DD (that whole day) or an ISO 8601 date-time.
val kinds : kotlin.String = kinds_example // kotlin.String | Comma list of kinds: scheduled_publish, drop, live_show, sale, event, rental, workflow_run, vacation, tax_deadline, goal_period_end, appointment. Default: every kind.
try {
    val result : ListCalendarResponse = apiInstance.listCalendar(from, to, kinds)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listCalendar")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listCalendar")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **kotlin.String**| Start: YYYY-MM-DD or an ISO 8601 date-time. | [optional]
 **to** | **kotlin.String**| End: YYYY-MM-DD (that whole day) or an ISO 8601 date-time. | [optional]
 **kinds** | **kotlin.String**| Comma list of kinds: scheduled_publish, drop, live_show, sale, event, rental, workflow_run, vacation, tax_deadline, goal_period_end, appointment. Default: every kind. | [optional]

### Return type

**ListCalendarResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listEventAttendees"></a>
# **listEventAttendees**
> ListEventAttendeesResponse listEventAttendees(id)

Who RSVPd: display name, avatar, going or interested, and when. No contact details.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListEventAttendeesResponse = apiInstance.listEventAttendees(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listEventAttendees")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listEventAttendees")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListEventAttendeesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listEvents"></a>
# **listEvents**
> ListEventsResponse listEvents()

Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : ListEventsResponse = apiInstance.listEvents()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listEvents")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listEvents")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListEventsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingAiDetections"></a>
# **listListingAiDetections**
> ListListingAiDetectionsResponse listListingAiDetections(id)

Crossly&#39;s AI-image detections for a listing&#39;s photos.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListListingAiDetectionsResponse = apiInstance.listListingAiDetections(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingAiDetections")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingAiDetections")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListListingAiDetectionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingChangeSets"></a>
# **listListingChangeSets**
> ListListingChangeSetsResponse listListingChangeSets(limit, before, source)

List change sets (edits that can be undone).

Every action that changed listings: &#x60;source&#x60; (editor, bulk_edit, grid, ai_improve, repricer, workflow, api, mcp, restore, revert), &#x60;rowCount&#x60; listings, the &#x60;fields&#x60; it touched, who made it (&#x60;actor.kind&#x60;: user, member, workflow, ai, api, mcp, system), &#x60;revertedAt&#x60; once undone and a &#x60;sample&#x60; of its listings. Filter with &#x60;source&#x60;. Kept 90 days. Newest first, keyset-paged: pass &#x60;meta.nextBefore&#x60; as &#x60;before&#x60; for the next page; absent on the last page.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val before : kotlin.String = before_example // kotlin.String | 
val source : kotlin.String = source_example // kotlin.String | 
try {
    val result : ListListingChangeSetsResponse = apiInstance.listListingChangeSets(limit, before, source)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingChangeSets")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingChangeSets")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **java.math.BigDecimal**|  | [optional]
 **before** | **kotlin.String**|  | [optional]
 **source** | **kotlin.String**|  | [optional] [enum: api, workflow, mcp, editor, bulk_edit, grid, ai_improve, repricer, restore, revert]

### Return type

**ListListingChangeSetsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingDelistOutcomes"></a>
# **listListingDelistOutcomes**
> ListListingDelistOutcomesResponse listListingDelistOutcomes(from, status, listingId, page, limit)

List delist outcomes: per sale, what happened on every other marketplace.

Sales newest first, the last 60 days by default (&#x60;from&#x60; reaches further, up to 90). Each row: &#x60;saleId&#x60;, &#x60;listingId&#x60;, &#x60;listingTitle&#x60;, &#x60;soldOn&#x60;, &#x60;detectedAt&#x60;, &#x60;qtySold&#x60;, &#x60;qtyRemaining&#x60; and &#x60;outcomes[]&#x60; ({ platform, accountSlot, code, at, error, attempt }), code one of delisted, delisted_after_offer_cancel, qty_decremented, not_listed, already_delisted, disabled_by_policy, failed_connection, failed_unexpected, pending. &#x60;status&#x60; narrows to sales with a failed outcome, one still pending, or all settled (done). Retry a failed one with POST /api/v1/listings/delist-outcomes/:saleId/retry.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val from : kotlin.String = from_example // kotlin.String | Only sales from this time on (ISO date or date-time).
val status : kotlin.String = status_example // kotlin.String | 
val listingId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | Only this listing's sales.
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListListingDelistOutcomesResponse = apiInstance.listListingDelistOutcomes(from, status, listingId, page, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingDelistOutcomes")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingDelistOutcomes")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **kotlin.String**| Only sales from this time on (ISO date or date-time). | [optional]
 **status** | **kotlin.String**|  | [optional] [enum: all, failed, pending, done]
 **listingId** | **java.util.UUID**| Only this listing&#39;s sales. | [optional]
 **page** | **kotlin.Int**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**ListListingDelistOutcomesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingDiscrepancies"></a>
# **listListingDiscrepancies**
> ListListingDiscrepanciesResponse listListingDiscrepancies(id)

List detected marketplace-drift discrepancies for a listing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListListingDiscrepanciesResponse = apiInstance.listListingDiscrepancies(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingDiscrepancies")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingDiscrepancies")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListListingDiscrepanciesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingIds"></a>
# **listListingIds**
> ListListingIdsResponse listListingIds()

Filter listings → return matching id list (no pagination).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : ListListingIdsResponse = apiInstance.listListingIds()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingIds")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingIds")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListListingIdsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingIssues"></a>
# **listListingIssues**
> ListListingIssuesResponse listListingIssues(type, listingId, page, limit)

List listing issues: what needs attention across the inventory, each with a one-click fix.

Open (not dismissed) issues, most severe first. Each: &#x60;key&#x60;, &#x60;type&#x60; (one of sold_but_live, partially_delisted, qty_mismatch, price_drift, missing_sku, publish_failed, stale_sync, unlinked_live, platform_hidden, ebay_multi_variation), &#x60;severity&#x60;, &#x60;listingId&#x60;, &#x60;listingTitle&#x60;, &#x60;platform&#x60;, &#x60;accountSlot&#x60;, &#x60;reason&#x60;, &#x60;fix&#x60; ({ verb, label }), and for qty_mismatch &#x60;listedQuantity&#x60; / &#x60;expectedQuantity&#x60;, for price_drift &#x60;listedPrice&#x60; / &#x60;suggestedPrice&#x60; / &#x60;currency&#x60;. &#x60;meta.counts&#x60; holds the open issues per type whatever &#x60;type&#x60; filter is on. Fix one with POST /api/v1/listings/issues/:key/fix, set one aside with POST /api/v1/listings/issues/:key/dismiss.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val type : kotlin.String = type_example // kotlin.String | 
val listingId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | Only this listing's issues.
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListListingIssuesResponse = apiInstance.listListingIssues(type, listingId, page, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingIssues")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingIssues")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type** | **kotlin.String**|  | [optional] [enum: all, sold_but_live, partially_delisted, qty_mismatch, price_drift, missing_sku, publish_failed, stale_sync, unlinked_live, platform_hidden, ebay_multi_variation]
 **listingId** | **java.util.UUID**| Only this listing&#39;s issues. | [optional]
 **page** | **kotlin.Int**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**ListListingIssuesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingProposals"></a>
# **listListingProposals**
> ListListingProposalsResponse listListingProposals(status, source, limit, before)

List proposed listing changes.

Proposals waiting for review or already reviewed: &#x60;source&#x60; (ai_bulk, mcp, workflow, manual, api), &#x60;status&#x60; (generating, open, closed, failed), item &#x60;counts&#x60; by status (pending, applied, rejected, blocked, failed) and &#x60;listingCount&#x60;. Filter with &#x60;status&#x60; (open, closed, all) and &#x60;source&#x60;. Newest first, keyset-paged: pass &#x60;meta.nextBefore&#x60; as &#x60;before&#x60; for the next page.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val status : kotlin.String = status_example // kotlin.String | 
val source : kotlin.String = source_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val before : kotlin.String = before_example // kotlin.String | 
try {
    val result : ListListingProposalsResponse = apiInstance.listListingProposals(status, source, limit, before)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingProposals")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingProposals")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**|  | [optional] [enum: all, open, closed]
 **source** | **kotlin.String**|  | [optional] [enum: api, manual, workflow, mcp, ai_bulk]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **before** | **kotlin.String**|  | [optional]

### Return type

**ListListingProposalsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingPublishTasks"></a>
# **listListingPublishTasks**
> ListListingPublishTasksResponse listListingPublishTasks(state, limit, cursor, platform, listingId)

List publish tasks (the Publishing queue).

One row per listing × marketplace of a crosspost, update, delist or relist job in the last 30 days, newest first. &#x60;state&#x60;: &#x60;active&#x60; (default), &#x60;failed&#x60; or &#x60;done&#x60;. Optional &#x60;platform&#x60;, &#x60;listingId&#x60;. Keyset paging: pass &#x60;meta.nextCursor&#x60; back as &#x60;cursor&#x60;. &#x60;meta.counts&#x60; holds the total per state. Retry failed tasks with POST /v1/listings/publish-tasks/retry.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val state : kotlin.String = state_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val cursor : kotlin.String = cursor_example // kotlin.String | 
val platform : kotlin.String = platform_example // kotlin.String | 
val listingId : kotlin.String = listingId_example // kotlin.String | 
try {
    val result : ListListingPublishTasksResponse = apiInstance.listListingPublishTasks(state, limit, cursor, platform, listingId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingPublishTasks")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingPublishTasks")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **state** | **kotlin.String**|  | [optional] [enum: active, failed, done]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **cursor** | **kotlin.String**|  | [optional]
 **platform** | **kotlin.String**|  | [optional]
 **listingId** | **kotlin.String**|  | [optional]

### Return type

**ListListingPublishTasksResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingRevisions"></a>
# **listListingRevisions**
> ListListingRevisionsResponse listListingRevisions(id, limit, before)

List a listing&#39;s revisions.

Each revision: &#x60;diff&#x60; ({ field: { from, to } } over title, description, price, quantity, condition, brand, size, color, tags, sku, images, category), the change set it belongs to (&#x60;changeSetId&#x60;, &#x60;source&#x60;, &#x60;label&#x60;), who made it (&#x60;actor&#x60;) and &#x60;revertedAt&#x60; when that change set was undone. Newest first, keyset-paged: pass &#x60;meta.nextBefore&#x60; as &#x60;before&#x60; for the next page; absent on the last page.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val before : kotlin.String = before_example // kotlin.String | 
try {
    val result : ListListingRevisionsResponse = apiInstance.listListingRevisions(id, limit, before)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingRevisions")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingRevisions")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **limit** | **java.math.BigDecimal**|  | [optional]
 **before** | **kotlin.String**|  | [optional]

### Return type

**ListListingRevisionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingScheduled"></a>
# **listListingScheduled**
> ListListingScheduledResponse listListingScheduled(from, to, verb)

List the scheduled queue: every publish, delist and relist booked in a window, soonest first.

Each entry: &#x60;key&#x60;, &#x60;listingId&#x60;, &#x60;title&#x60;, &#x60;imageUrl&#x60;, &#x60;listingStatus&#x60;, &#x60;verb&#x60; (publish, delist or relist), &#x60;platforms&#x60; (null &#x3D; every marketplace the listing is live on when it fires), &#x60;runAt&#x60; and &#x60;actionId&#x60; (the delist / relist booking; null for a publish). Default window: now to 31 days on, at most 62 days. &#x60;meta&#x60; holds the window. Book or move with POST /api/v1/listings/schedule, clear with POST /api/v1/listings/:id/unschedule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val from : java.time.OffsetDateTime = 2013-10-20T19:20:30+01:00 // java.time.OffsetDateTime | 
val to : java.time.OffsetDateTime = 2013-10-20T19:20:30+01:00 // java.time.OffsetDateTime | 
val verb : kotlin.String = verb_example // kotlin.String | 
try {
    val result : ListListingScheduledResponse = apiInstance.listListingScheduled(from, to, verb)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingScheduled")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingScheduled")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **java.time.OffsetDateTime**|  | [optional]
 **to** | **java.time.OffsetDateTime**|  | [optional]
 **verb** | **kotlin.String**|  | [optional] [enum: publish, delist, relist]

### Return type

**ListListingScheduledResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingTagSuggest"></a>
# **listListingTagSuggest**
> ListListingTagSuggestResponse listListingTagSuggest(listingId)

Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); &#x60;known&#x60; &#x3D; you already use the tag.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val listingId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListListingTagSuggestResponse = apiInstance.listListingTagSuggest(listingId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingTagSuggest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingTagSuggest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **listingId** | **java.util.UUID**|  |

### Return type

**ListListingTagSuggestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListingTags"></a>
# **listListingTags**
> ListListingTagsResponse listListingTags(q, limit)

Your listing tags with how many listings carry each, most used first (case-insensitive; &#x60;q&#x60; filters).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val q : kotlin.String = q_example // kotlin.String | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListListingTagsResponse = apiInstance.listListingTags(q, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListingTags")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListingTags")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**ListListingTagsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listListings"></a>
# **listListings**
> ListListingsResponse listListings(page, limit, platform, status, clientReferenceId, sku, updatedSince, kind, tag, stillLive, assignee, sortBy, sortOrder, listedDaysMin, listedDaysMax, noPriceChangeDays, engagementMin)

List active platform listings.

Each row carries &#x60;pricing&#x60;: &#x60;avgAsking&#x60; (average price across its active marketplace rows, per-platform overrides and price rules applied) and &#x60;avgSale&#x60; (average price per unit sold, refunds netted), each &#x60;{ amount, currency, count }&#x60; or null. Never averaged across currencies. &#x60;clientReferenceId&#x60; is your own id for the listing (set on create or PATCH), null when you gave none; another app’s reference is never shown. &#x60;dashboardUrl&#x60; is the listing’s page in the seller dashboard (https://crossly.net/listings/&lt;id&gt;/edit): link a seller there.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
val platform : kotlin.String = platform_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
val clientReferenceId : kotlin.String = clientReferenceId_example // kotlin.String | Only the listing carrying this clientReferenceId of yours (exact match; reaches chain children).
val sku : kotlin.String = sku_example // kotlin.String | Exact SKU match: look up the row a supplier product maps to.
val updatedSince : java.time.OffsetDateTime = 2013-10-20T19:20:30+01:00 // java.time.OffsetDateTime | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw.
val kind : kotlin.String = kind_example // kotlin.String | Physical goods or Web3 assets (NFT listings). Omit for both.
val tag : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | Only listings carrying ANY of these tags (case-insensitive): repeat `tag` or comma-separate.
val stillLive : kotlin.Boolean = true // kotlin.Boolean | Only listings still active on at least one marketplace. With status=sold: sold items still buyable somewhere (a delist failed, is pending or never ran).
val assignee : kotlin.String = assignee_example // kotlin.String | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id.
val sortBy : kotlin.String = sortBy_example // kotlin.String | Order (default created_at). health = quality score (asc = worst first); days_listed = days since first listed (desc = stalest first); last_price_change = when the price last changed (asc = longest unchanged); likes / watchers / views = current marketplace engagement summed across channels. Ignored with updatedSince (a cursor walks oldest change first).
val sortOrder : kotlin.String = sortOrder_example // kotlin.String | Default desc.
val listedDaysMin : kotlin.Int = 56 // kotlin.Int | Listed at least this many days.
val listedDaysMax : kotlin.Int = 56 // kotlin.Int | Listed at most this many days.
val noPriceChangeDays : kotlin.Int = 56 // kotlin.Int | The price has not changed for at least this many days.
val engagementMin : kotlin.Int = 56 // kotlin.Int | At least this many likes + watchers across the listing's marketplaces.
try {
    val result : ListListingsResponse = apiInstance.listListings(page, limit, platform, status, clientReferenceId, sku, updatedSince, kind, tag, stillLive, assignee, sortBy, sortOrder, listedDaysMin, listedDaysMax, noPriceChangeDays, engagementMin)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listListings")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listListings")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **kotlin.Int**|  | [optional] [default to 1]
 **limit** | **kotlin.Int**|  | [optional] [default to 25]
 **platform** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional]
 **clientReferenceId** | **kotlin.String**| Only the listing carrying this clientReferenceId of yours (exact match; reaches chain children). | [optional]
 **sku** | **kotlin.String**| Exact SKU match: look up the row a supplier product maps to. | [optional]
 **updatedSince** | **java.time.OffsetDateTime**| Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw. | [optional]
 **kind** | **kotlin.String**| Physical goods or Web3 assets (NFT listings). Omit for both. | [optional] [enum: physical, web3]
 **tag** | **kotlin.collections.List&lt;kotlin.String&gt;**| Only listings carrying ANY of these tags (case-insensitive): repeat &#x60;tag&#x60; or comma-separate. | [optional]
 **stillLive** | **kotlin.Boolean**| Only listings still active on at least one marketplace. With status&#x3D;sold: sold items still buyable somewhere (a delist failed, is pending or never ran). | [optional]
 **assignee** | **kotlin.String**| Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | [optional]
 **sortBy** | **kotlin.String**| Order (default created_at). health &#x3D; quality score (asc &#x3D; worst first); days_listed &#x3D; days since first listed (desc &#x3D; stalest first); last_price_change &#x3D; when the price last changed (asc &#x3D; longest unchanged); likes / watchers / views &#x3D; current marketplace engagement summed across channels. Ignored with updatedSince (a cursor walks oldest change first). | [optional] [enum: created_at, updated_at, price, health, days_listed, last_price_change, likes, watchers, views]
 **sortOrder** | **kotlin.String**| Default desc. | [optional] [enum: asc, desc]
 **listedDaysMin** | **kotlin.Int**| Listed at least this many days. | [optional]
 **listedDaysMax** | **kotlin.Int**| Listed at most this many days. | [optional]
 **noPriceChangeDays** | **kotlin.Int**| The price has not changed for at least this many days. | [optional]
 **engagementMin** | **kotlin.Int**| At least this many likes + watchers across the listing&#39;s marketplaces. | [optional]

### Return type

**ListListingsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLiveStreamClips"></a>
# **listLiveStreamClips**
> ListLiveStreamClipsResponse listLiveStreamClips(id)

The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListLiveStreamClipsResponse = apiInstance.listLiveStreamClips(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listLiveStreamClips")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listLiveStreamClips")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListLiveStreamClipsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLiveStreams"></a>
# **listLiveStreams**
> ListLiveStreamsResponse listLiveStreams()

Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : ListLiveStreamsResponse = apiInstance.listLiveStreams()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listLiveStreams")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listLiveStreams")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListLiveStreamsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPassportEvents"></a>
# **listPassportEvents**
> ListPassportEventsResponse listPassportEvents(id)

A passport’s event history, newest first (never a buyer or a price).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListPassportEventsResponse = apiInstance.listPassportEvents(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listPassportEvents")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listPassportEvents")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListPassportEventsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPassportPrintTargets"></a>
# **listPassportPrintTargets**
> ListPassportPrintTargetsResponse listPassportPrintTargets()

Your printer agents (online, printers, default) and the passport label templates each can print.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : ListPassportPrintTargetsResponse = apiInstance.listPassportPrintTargets()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listPassportPrintTargets")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listPassportPrintTargets")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListPassportPrintTargetsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listPassports"></a>
# **listPassports**
> ListPassportsResponse listPassports(q, status, custody, tag, printed, itemId, platformListingId, cursor, limit)

Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val q : kotlin.String = q_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
val custody : kotlin.String = custody_example // kotlin.String | 
val tag : kotlin.String = tag_example // kotlin.String | 
val printed : kotlin.String = printed_example // kotlin.String | 
val itemId : kotlin.String = itemId_example // kotlin.String | 
val platformListingId : kotlin.String = platformListingId_example // kotlin.String | 
val cursor : kotlin.String = cursor_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListPassportsResponse = apiInstance.listPassports(q, status, custody, tag, printed, itemId, platformListingId, cursor, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listPassports")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listPassports")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional] [enum: active, draft, revoked]
 **custody** | **kotlin.String**|  | [optional] [enum: in_vault, with_seller, to_vault, with_owner]
 **tag** | **kotlin.String**|  | [optional] [enum: none, bound]
 **printed** | **kotlin.String**|  | [optional] [enum: no, yes]
 **itemId** | **kotlin.String**|  | [optional]
 **platformListingId** | **kotlin.String**|  | [optional]
 **cursor** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListPassportsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listRentalOffers"></a>
# **listRentalOffers**
> ListRentalOffersResponse listRentalOffers()

What you offer for rent. Each offer carries &#x60;policy&#x60;: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with &#x60;returnPolicyOverride&#x60; when the offer writes its own return text.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : ListRentalOffersResponse = apiInstance.listRentalOffers()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listRentalOffers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listRentalOffers")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListRentalOffersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStockxCatalogVariants"></a>
# **listStockxCatalogVariants**
> ListStockxCatalogVariantsResponse listStockxCatalogVariants(productId)

List the sizes (variants) of a StockX catalog product.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val productId : kotlin.String = productId_example // kotlin.String | 
try {
    val result : ListStockxCatalogVariantsResponse = apiInstance.listStockxCatalogVariants(productId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listStockxCatalogVariants")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listStockxCatalogVariants")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **productId** | **kotlin.String**|  |

### Return type

**ListStockxCatalogVariantsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStories"></a>
# **listStories**
> ListStoriesResponse listStories()

Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : ListStoriesResponse = apiInstance.listStories()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listStories")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listStories")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListStoriesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listStoryAuto"></a>
# **listStoryAuto**
> ListStoryAutoResponse listStoryAuto()

Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : ListStoryAutoResponse = apiInstance.listStoryAuto()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#listStoryAuto")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#listStoryAuto")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListStoryAutoResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateEvent"></a>
# **updateEvent**
> EventResponse updateEvent(id, updateEventRequest)

Edit an event. Omitted fields are unchanged; null clears.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateEventRequest : UpdateEventRequest =  // UpdateEventRequest | 
try {
    val result : EventResponse = apiInstance.updateEvent(id, updateEventRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateEvent")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateEvent")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateEventRequest** | **UpdateEventRequest**|  |

### Return type

**EventResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateHotspot"></a>
# **updateHotspot**
> UpdateHotspotResponse updateHotspot(updateHotspotRequest)

Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val updateHotspotRequest : UpdateHotspotRequest =  // UpdateHotspotRequest | 
try {
    val result : UpdateHotspotResponse = apiInstance.updateHotspot(updateHotspotRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateHotspot")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateHotspot")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateHotspotRequest** | **UpdateHotspotRequest**|  |

### Return type

**UpdateHotspotResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateListing"></a>
# **updateListing**
> UpdateListingResponse updateListing(id, updateListingRequest)

Edit a listing and fan out update jobs to existing platform listings.

The fields to change go in &#x60;changes&#x60; (a sparse object, e.g. &#x60;{ \&quot;changes\&quot;: { \&quot;price\&quot;: 24.99 } }&#x60;). &#x60;data&#x60; is accepted as an alias of &#x60;changes&#x60; (the name create and bulk create use); sending both is a 400. Omit &#x60;platforms&#x60; to push the edit everywhere the listing is live. &#x60;clientReferenceId&#x60; sets (null clears) your own id for the listing; a body with only it needs no &#x60;changes&#x60;. A &#x60;listings:draft&#x60; token may edit draft listings only (403 insufficient_scope otherwise), except a clientReferenceId-only body.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateListingRequest : UpdateListingRequest =  // UpdateListingRequest | 
try {
    val result : UpdateListingResponse = apiInstance.updateListing(id, updateListingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateListingRequest** | **UpdateListingRequest**|  |

### Return type

**UpdateListingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateListingAssignee"></a>
# **updateListingAssignee**
> UpdateOrderAssigneeResponse updateListingAssignee()

Assign many listings to a teammate, round robin across several, or unassign them (null).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : UpdateOrderAssigneeResponse = apiInstance.updateListingAssignee()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateListingAssignee")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateListingAssignee")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**UpdateOrderAssigneeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateListingAssigneeById"></a>
# **updateListingAssigneeById**
> UpdateOrderAssigneeByIdResponse updateListingAssigneeById(id)

Assign one listing to a teammate, or unassign it (null).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : UpdateOrderAssigneeByIdResponse = apiInstance.updateListingAssigneeById(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateListingAssigneeById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateListingAssigneeById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**UpdateOrderAssigneeByIdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateListingCsvPreset"></a>
# **updateListingCsvPreset**
> UpdateListingCsvPresetResponse updateListingCsvPreset()

Replace the store&#39;s saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : UpdateListingCsvPresetResponse = apiInstance.updateListingCsvPreset()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateListingCsvPreset")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateListingCsvPreset")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**UpdateListingCsvPresetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateListingCustom"></a>
# **updateListingCustom**
> UpdateListingCustomResponse updateListingCustom(id, updateListingCustomRequest)

Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateListingCustomRequest : UpdateListingCustomRequest =  // UpdateListingCustomRequest | 
try {
    val result : UpdateListingCustomResponse = apiInstance.updateListingCustom(id, updateListingCustomRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateListingCustom")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateListingCustom")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateListingCustomRequest** | **UpdateListingCustomRequest**|  |

### Return type

**UpdateListingCustomResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateListingDefault"></a>
# **updateListingDefault**
> UpdateListingDefaultResponse updateListingDefault()

Update the store&#39;s listing defaults.

Only the fields sent change. &#x60;ai&#x60; merges one level deep (&#x60;{ ai: { tone: \&quot;friendly\&quot; } }&#x60; keeps the rest); &#x60;ai.templates&#x60; (at most 10, each { id?, name, prompt }; a template without an id gets one), &#x60;marketplaceFooters&#x60;, &#x60;defaultMarketplaces&#x60; and &#x60;photoFit&#x60; (marketplace id → none | crop | pad_white | pad_black) replace the whole list or map. Unknown keys are a 400. Send &#x60;expectedVersion&#x60; to refuse a save over a newer one (409). Returns the listing defaults.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
try {
    val result : UpdateListingDefaultResponse = apiInstance.updateListingDefault()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateListingDefault")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateListingDefault")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**UpdateListingDefaultResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateListingPlatformListing"></a>
# **updateListingPlatformListing**
> UpdateListingPlatformListingResponse updateListingPlatformListing(id, plId, updateListingPlatformListingRequest)

Set one marketplace copy&#39;s price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy&#39;s own currency.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val plId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateListingPlatformListingRequest : UpdateListingPlatformListingRequest =  // UpdateListingPlatformListingRequest | 
try {
    val result : UpdateListingPlatformListingResponse = apiInstance.updateListingPlatformListing(id, plId, updateListingPlatformListingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateListingPlatformListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateListingPlatformListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **plId** | **java.util.UUID**|  |
 **updateListingPlatformListingRequest** | **UpdateListingPlatformListingRequest**|  |

### Return type

**UpdateListingPlatformListingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateListingWordRule"></a>
# **updateListingWordRule**
> CreateListingWordRuleResponse updateListingWordRule(id)

Change a word alert.

Only the fields sent change ({ platform? (a marketplace id or \&quot;all\&quot;, default all), pattern (≤ 200 characters), match? (word: the whole word or phrase, any case | regex: your own pattern, any case), fields? (title, description, tags, brand; [] &#x3D; all), severity? (warn | block: a block hit stops that marketplace&#39;s publish), note?, enabled? }). A built-in (&#x60;default:&lt;key&gt;&#x60;) takes only &#x60;enabled&#x60; and &#x60;severity&#x60;. Returns the rule.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateListingWordRuleResponse = apiInstance.updateListingWordRule(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateListingWordRule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateListingWordRule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateListingWordRuleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateLiveDestination"></a>
# **updateLiveDestination**
> LiveDestinationResponse updateLiveDestination(id, updateLiveDestinationRequest)

Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateLiveDestinationRequest : UpdateLiveDestinationRequest =  // UpdateLiveDestinationRequest | 
try {
    val result : LiveDestinationResponse = apiInstance.updateLiveDestination(id, updateLiveDestinationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateLiveDestination")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateLiveDestination")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateLiveDestinationRequest** | **UpdateLiveDestinationRequest**|  | [optional]

### Return type

**LiveDestinationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateLiveSetting"></a>
# **updateLiveSetting**
> GetLiveSettingResponse updateLiveSetting(updateLiveSettingRequest)

Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val updateLiveSettingRequest : UpdateLiveSettingRequest =  // UpdateLiveSettingRequest | 
try {
    val result : GetLiveSettingResponse = apiInstance.updateLiveSetting(updateLiveSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateLiveSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateLiveSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLiveSettingRequest** | **UpdateLiveSettingRequest**|  | [optional]

### Return type

**GetLiveSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateLiveStream"></a>
# **updateLiveStream**
> LiveStreamResponse updateLiveStream(id, updateLiveStreamRequest)

Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateLiveStreamRequest : UpdateLiveStreamRequest =  // UpdateLiveStreamRequest | 
try {
    val result : LiveStreamResponse = apiInstance.updateLiveStream(id, updateLiveStreamRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateLiveStream")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateLiveStream")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateLiveStreamRequest** | **UpdateLiveStreamRequest**|  | [optional]

### Return type

**LiveStreamResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateLiveStreamDestination"></a>
# **updateLiveStreamDestination**
> GetLiveStreamDestinationResponse updateLiveStreamDestination(id, updateLiveStreamDestinationRequest)

Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateLiveStreamDestinationRequest : UpdateLiveStreamDestinationRequest =  // UpdateLiveStreamDestinationRequest | 
try {
    val result : GetLiveStreamDestinationResponse = apiInstance.updateLiveStreamDestination(id, updateLiveStreamDestinationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateLiveStreamDestination")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateLiveStreamDestination")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateLiveStreamDestinationRequest** | **UpdateLiveStreamDestinationRequest**|  | [optional]

### Return type

**GetLiveStreamDestinationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateLiveStreamLineup"></a>
# **updateLiveStreamLineup**
> UpdateLiveStreamLineupResponse updateLiveStreamLineup(id, updateLiveStreamLineupRequest)

Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. &#x60;fromVault&#x60; names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted &#x3D; every item keeps its source): when one sells the vault ships it, you never pack it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateLiveStreamLineupRequest : UpdateLiveStreamLineupRequest =  // UpdateLiveStreamLineupRequest | 
try {
    val result : UpdateLiveStreamLineupResponse = apiInstance.updateLiveStreamLineup(id, updateLiveStreamLineupRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateLiveStreamLineup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateLiveStreamLineup")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateLiveStreamLineupRequest** | **UpdateLiveStreamLineupRequest**|  |

### Return type

**UpdateLiveStreamLineupResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateLiveStreamPromote"></a>
# **updateLiveStreamPromote**
> GetLiveStreamPromoteResponse updateLiveStreamPromote(id, updateLiveStreamPromoteRequest)

Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateLiveStreamPromoteRequest : UpdateLiveStreamPromoteRequest =  // UpdateLiveStreamPromoteRequest | 
try {
    val result : GetLiveStreamPromoteResponse = apiInstance.updateLiveStreamPromote(id, updateLiveStreamPromoteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateLiveStreamPromote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateLiveStreamPromote")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateLiveStreamPromoteRequest** | **UpdateLiveStreamPromoteRequest**|  | [optional]

### Return type

**GetLiveStreamPromoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateLiveStreamPromoteSetting"></a>
# **updateLiveStreamPromoteSetting**
> GetLiveStreamPromoteSettingResponse updateLiveStreamPromoteSetting(updateLiveStreamPromoteSettingRequest)

Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val updateLiveStreamPromoteSettingRequest : UpdateLiveStreamPromoteSettingRequest =  // UpdateLiveStreamPromoteSettingRequest | 
try {
    val result : GetLiveStreamPromoteSettingResponse = apiInstance.updateLiveStreamPromoteSetting(updateLiveStreamPromoteSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateLiveStreamPromoteSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateLiveStreamPromoteSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLiveStreamPromoteSettingRequest** | **UpdateLiveStreamPromoteSettingRequest**|  | [optional]

### Return type

**GetLiveStreamPromoteSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePassport"></a>
# **updatePassport**
> UpdatePassportResponse updatePassport(id, updatePassportRequest)

Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updatePassportRequest : UpdatePassportRequest =  // UpdatePassportRequest | 
try {
    val result : UpdatePassportResponse = apiInstance.updatePassport(id, updatePassportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updatePassport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updatePassport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updatePassportRequest** | **UpdatePassportRequest**|  | [optional]

### Return type

**UpdatePassportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePassportDraft"></a>
# **updatePassportDraft**
> PassportDraftResponse updatePassportDraft(id, updatePassportDraftRequest)

Move a draft to a step, pick its label template, add items or remove draft passports.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updatePassportDraftRequest : UpdatePassportDraftRequest =  // UpdatePassportDraftRequest | 
try {
    val result : PassportDraftResponse = apiInstance.updatePassportDraft(id, updatePassportDraftRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updatePassportDraft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updatePassportDraft")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updatePassportDraftRequest** | **UpdatePassportDraftRequest**|  | [optional]

### Return type

**PassportDraftResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updatePricingSetting"></a>
# **updatePricingSetting**
> GetPricingSettingResponse updatePricingSetting(updatePricingSettingRequest)

Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val updatePricingSettingRequest : UpdatePricingSettingRequest =  // UpdatePricingSettingRequest | 
try {
    val result : GetPricingSettingResponse = apiInstance.updatePricingSetting(updatePricingSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updatePricingSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updatePricingSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updatePricingSettingRequest** | **UpdatePricingSettingRequest**|  |

### Return type

**GetPricingSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateRentalOffer"></a>
# **updateRentalOffer**
> UpdateRentalOfferResponse updateRentalOffer(platformListingId, updateRentalOfferRequest)

Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val platformListingId : kotlin.String = platformListingId_example // kotlin.String | 
val updateRentalOfferRequest : UpdateRentalOfferRequest =  // UpdateRentalOfferRequest | 
try {
    val result : UpdateRentalOfferResponse = apiInstance.updateRentalOffer(platformListingId, updateRentalOfferRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateRentalOffer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateRentalOffer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platformListingId** | **kotlin.String**|  |
 **updateRentalOfferRequest** | **UpdateRentalOfferRequest**|  |

### Return type

**UpdateRentalOfferResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateRentalSetting"></a>
# **updateRentalSetting**
> GetRentalSettingResponse updateRentalSetting(updateRentalSettingRequest)

Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val updateRentalSettingRequest : UpdateRentalSettingRequest =  // UpdateRentalSettingRequest | 
try {
    val result : GetRentalSettingResponse = apiInstance.updateRentalSetting(updateRentalSettingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateRentalSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateRentalSetting")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateRentalSettingRequest** | **UpdateRentalSettingRequest**|  | [optional]

### Return type

**GetRentalSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateStoryAuto"></a>
# **updateStoryAuto**
> UpdateStoryAutoResponse updateStoryAuto(kind, enabledRequest)

Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val kind : kotlin.String = kind_example // kotlin.String | 
val enabledRequest : EnabledRequest =  // EnabledRequest | 
try {
    val result : UpdateStoryAutoResponse = apiInstance.updateStoryAuto(kind, enabledRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateStoryAuto")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateStoryAuto")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | **kotlin.String**|  |
 **enabledRequest** | **EnabledRequest**|  |

### Return type

**UpdateStoryAutoResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateVariationGroup"></a>
# **updateVariationGroup**
> CreateVariationGroupResponse updateVariationGroup(id, updateVariationGroupRequest)

Retitle a group, rename its axis, or change a group&#39;s purchase rule (written into every member&#39;s description).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = ListingsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateVariationGroupRequest : UpdateVariationGroupRequest =  // UpdateVariationGroupRequest | 
try {
    val result : CreateVariationGroupResponse = apiInstance.updateVariationGroup(id, updateVariationGroupRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ListingsApi#updateVariationGroup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ListingsApi#updateVariationGroup")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateVariationGroupRequest** | **UpdateVariationGroupRequest**|  | [optional]

### Return type

**CreateVariationGroupResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


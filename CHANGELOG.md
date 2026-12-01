# Changelog

Every release is generated from the public Crossly OpenAPI specs; each entry lists what changed in them.

## 0.3.0 (2026-12-01)

Generated from the Crossly API specs: seller `ca77de1c0`, buyer `95de6ad46`. **Contains breaking changes.**

### seller

**Removed operations (breaking)** (1)

- `createConnectionRequest` (POST /v1/connections/{platform}/request)

**Removed models (breaking)** (71)

- `CreateCbxBoostPauseResponseData`
- `CreateCreatorCardSetPublishResponseDataSubmitted`
- `CreateCustomerBulkExportResponse`
- `CreateDetectedEventEventUndoResponse`
- `CreateDetectedEventEventUndoResponseData`
- `CreateDetectedEventEventUndoResponseDataEvent`
- `CreateInventoryCsvExportResponse`
- `CreateInventoryCsvImportResponseCapacity`
- `CreateListingBulkResponseDataError`
- `CreateMagicScanSynthesizeResponsePayloadCategory`
- `CreateMagicScanSynthesizeResponsePayloadDimensions`
- `CreateMeTemplateShareResponse`
- `CreateOrderBulkExportResponse`
- `CreateOrderDisputeResponseError`
- `CreateProductSetBulkResponseRefused`
- `CreateStorefrontSitePreviewResponseDataPageSeo`
- `CreateTcgStarterResponseData`
- `CreateTradeBlockSetRecipeResponseRecipeMembers`
- `CreateWorkflowSaleEndResponse`
- `CreateWorkflowSaleEndResponseData`
- `CreateWorldParentalChildrenUnlinkResponse`
- `CreateWorldParentalChildrenUnlinkResponseData`
- `CreateWorldSpaceEventRsvpResponseData`
- `CreateWorldSpaceRoleResponseData`
- `DeleteDaoProposalResponseData`
- `DeleteStoryResponseData`
- `FromTo2`
- `GetAiStatusResponseCapabilities`
- `GetAiStatusResponseCustomConfig`
- `GetAiStatusResponseImage`
- `GetAiStatusResponseImageSupportedProvidersItem`
- `GetAnalyticOverviewResponseDataKpisNetSales`
- `GetAnalyticOverviewResponseDataKpisNetSalesDelta`
- `GetConnectionEmailResponseOauth`
- `GetCreatorCollectionPerkResponseDataNotices`
- `GetGroupBuyResponseDataTiers`
- `GetHomeResponseGuestbookAuthor`
- `GetProductFeedReportResponseItems`
- `GetVaultMarketAlertPrefResponseMatrixAccount`
- `GetVaultMarketNavResponseHoldingsAsc820`
- `GetWorldExperienceNotificationReportResponseDataByReason`
- `GetWorldGameTemplateResponseDataFiles`
- `GetWorldMePrefResponseData`
- `IdName2`
- `ListAppsItemDocsLinks`
- `ListAutomaticDiscountsItemAppliesTo`
- `ListAutomaticDiscountsItemTiers`
- `ListChannelInventoryItem`
- `ListChannelInventoryItemCapabilities`
- `ListChannelInventoryItemCapabilitiesOutOfStockActionsItem`
- `ListChannelInventoryItemExclusions`
- `ListChannelInventoryItemPolicy`
- `ListChannelInventoryResponse`
- `ListCustomersItemBestRating`
- `ListDiscountCodesItemRulesFixedPriceSet`
- `ListDiscountCodesItemRulesSpendTiers`
- `ListEmailEventsItemPrice`
- `ListEventsItemDropRef`
- `ListListingAdPlatformsItemVerbs`
- `ListProductFeedsItemUrls`
- … and 11 more

**New operations** (564)

- `deleteAiKeyById` (DELETE /v1/ai/keys/{id})
- `deleteAnalyticGoal` (DELETE /v1/analytics/goals/{id})
- `deleteAutomationSharingSchedule` (DELETE /v1/automation/sharing-schedules/{id})
- `deleteChannelAccountSetting` (DELETE /v1/channel-accounts/{accountId}/settings)
- `deleteConnectionEmail` (DELETE /v1/connections/email/{id})
- `deleteConnectionOwnApp` (DELETE /v1/connections/own-apps/{platform})
- `deleteCreatorCardGame` (DELETE /v1/creator/cards/games/{id})
- `deleteCrmIntegration` (DELETE /v1/crm/integrations/{id})
- `deleteCustomChannel` (DELETE /v1/custom-channels/{id})
- `deleteCustomField` (DELETE /v1/custom-fields/{id})
- `deleteDesignTool` (DELETE /v1/design-tools/{tool})
- `deleteDevice` (DELETE /v1/devices/{id})
- `deleteDiscord` (DELETE /v1/discord)
- `deleteDiscordFeed` (DELETE /v1/discord/feeds/{id})
- `deleteEmailProvider` (DELETE /v1/email-providers/{id})
- `deleteIntegrationLinear` (DELETE /v1/integrations/linear)
- `deleteIntegrationNotion` (DELETE /v1/integrations/notion)
- `deleteIntegrationQuickbook` (DELETE /v1/integrations/quickbooks)
- `deleteIntegrationSentry` (DELETE /v1/integrations/sentry)
- `deleteIntegrationSentryLink` (DELETE /v1/integrations/sentry/links/{id})
- `deleteIntegrationSlack` (DELETE /v1/integrations/slack/{id})
- `deleteIntegrationSupabase` (DELETE /v1/integrations/supabase)
- `deleteListingWordRule` (DELETE /v1/listing-word-rules/{id})
- `deleteLiveClip` (DELETE /v1/live-clips/{clipId})
- `deleteLiveDestination` (DELETE /v1/live/destinations/{id})
- `deleteLocation` (DELETE /v1/locations/{id})
- `deleteLoyaltyReward` (DELETE /v1/loyalty/rewards/{rewardId})
- `deleteMarketingCampaign` (DELETE /v1/marketing/campaigns/{id})
- `deleteMarketingSegment` (DELETE /v1/marketing/segments/{id})
- `deleteMarketplaceAdRule` (DELETE /v1/marketplace-ads/rules/{id})
- `deleteMileagePlace` (DELETE /v1/mileage/places/{id})
- `deleteOfferRule` (DELETE /v1/offer-rules/{id})
- `deletePrintMailCredential` (DELETE /v1/print-mail/credentials/{id})
- `deleteProductFeedItem` (DELETE /v1/product-feeds/{id}/items/{listingId})
- `deletePromoRule` (DELETE /v1/promo-rules/{id})
- `deleteRepricingAssignment` (DELETE /v1/repricing/assignments/{id})
- `deleteRestockOrder` (DELETE /v1/restock-orders/{id})
- `deleteSkuPreset` (DELETE /v1/sku-presets/{id})
- `deleteStorefrontSitePost` (DELETE /v1/storefront/site/posts/{id})
- `deleteTeamMemberStore` (DELETE /v1/team/members/{id}/stores/{store})
- `deleteTeamRole` (DELETE /v1/team/roles/{id})
- `deleteWholesaleCatalogAccess` (DELETE /v1/wholesale/catalogs/{id}/access/{grantId})
- `deleteWorldExperienceLocalization` (DELETE /v1/worlds/experiences/{experienceId}/localization/{locale})
- `getAccountNotificationPreference` (GET /v1/account/notification-preferences)
- `getAccountSignInIdentity` (GET /v1/account/sign-in-identity)
- `getAiKey` (GET /v1/ai/keys)
- `getAiKeyResolution` (GET /v1/ai/keys/resolution)
- `getAiRouting` (GET /v1/ai/routing)
- `getAnalyticAutomation` (GET /v1/analytics/automation)
- `getAnalyticAutomationByWorkflowId` (GET /v1/analytics/automation/{workflowId})
- `getAnalyticBenchmark` (GET /v1/analytics/benchmarks)
- `getAnalyticBenchmarkSharing` (GET /v1/analytics/benchmarks/sharing)
- `getAnalyticGoal` (GET /v1/analytics/goals)
- `getAnalyticGoalProgress` (GET /v1/analytics/goals/progress)
- `getAnalyticOffer` (GET /v1/analytics/offers)
- `listApprovals` (GET /v1/approvals)
- `getAssignee` (GET /v1/assignees)
- `getAutomationActivity` (GET /v1/automation/activity)
- `listAutomationActivityEvents` (GET /v1/automation/activity/events)
- `getAutomationActivityOutcome` (GET /v1/automation/activity/outcomes)
- … and 504 more

**Changed operations** (915)

- `deleteAiKey` (DELETE /v1/ai/key)
- `deleteAutomaticDiscount` (DELETE /v1/automatic-discounts/{id})
- `deleteChannelInventory` (DELETE /v1/channel-inventory/{platform}/{slot})
- `deleteConnectionEmailImap` (DELETE /v1/connections/email/imap/{id})
- `deleteCosmHandle` (DELETE /v1/cosm/handles)
- `deleteCosmPeg` (DELETE /v1/cosm/pegs/{listingId})
- `deleteDaoProposal` (DELETE /v1/dao/proposals/{id})
- `deleteEventPolicyRule` (DELETE /v1/event-policies/rules/{id})
- `deleteLoyaltyTier` (DELETE /v1/loyalty/tiers/{id})
- `deleteRentalOffer` (DELETE /v1/rentals/offers/{platformListingId})
- `deleteSpatialSceneNode` (DELETE /v1/spatial/scenes/{id}/nodes)
- `deleteSpatialSceneWarehouseStock` (DELETE /v1/spatial/scenes/{id}/warehouse/stock)
- `deleteStorefrontSection` (DELETE /v1/storefront/sections/{id})
- `deleteVariationGroup` (DELETE /v1/variation-groups/{id})
- `deleteWholesaleBuyerTerm` (DELETE /v1/wholesale/buyers/{buyerUserId}/terms)
- `deleteWholesaleCatalog` (DELETE /v1/wholesale/catalogs/{id})
- `deleteWholesaleCatalogItem` (DELETE /v1/wholesale/catalogs/{id}/items/{platformListingId})
- `deleteWholesaleGroup` (DELETE /v1/wholesale/groups/{id})
- `deleteWholesaleGroupMember` (DELETE /v1/wholesale/groups/{id}/members/{buyerUserId})
- `deleteWorldGamePackage` (DELETE /v1/world/games/packages/{id})
- `deleteWorldPropertyTrespassed` (DELETE /v1/world/property/trespassed/{userId})
- `deleteWorldExperience` (DELETE /v1/worlds/experiences/{experienceId})
- `deleteWorldExperiencePlaceStudioScript` (DELETE /v1/worlds/experiences/{experienceId}/places/{placeId}/studio/script)
- `getAdOffsiteEligibility` (GET /v1/ads/offsite/eligibility)
- `getAnalyticBookkeeping` (GET /v1/analytics/bookkeeping)
- `getAnalyticDashboard` (GET /v1/analytics/dashboard)
- `getAnalyticInventory` (GET /v1/analytics/inventory)
- `getAnalyticItem` (GET /v1/analytics/items)
- `getAnalyticProgram` (GET /v1/analytics/programs/{program})
- `getAnalyticSegment` (GET /v1/analytics/segments)
- `getAnalyticSegmentByKey` (GET /v1/analytics/segments/{dim}/{key})
- `listAuthSessions` (GET /v1/auth/sessions)
- `listAutomaticDiscounts` (GET /v1/automatic-discounts)
- `getBookTaxProfile` (GET /v1/books/tax-profile)
- `listBrandDrops` (GET /v1/brand-drops)
- `listBrandingDrops` (GET /v1/branding/drops)
- `getBrandingEvent` (GET /v1/branding/events)
- `listCategorySearch` (GET /v1/categories/search)
- `listChannelInventory` (GET /v1/channel-inventory)
- `getChannelInventory` (GET /v1/channel-inventory/{platform}/{slot})
- `listConnectionEmail` (GET /v1/connections/email)
- `listCosmAttestations` (GET /v1/cosm/attestations)
- `getCosmAttestationProof` (GET /v1/cosm/attestations/{id}/proof)
- `listCosmAuction` (GET /v1/cosm/auction)
- `getCosmBalance` (GET /v1/cosm/balance)
- `listCosmCosmetics` (GET /v1/cosm/cosmetics)
- `getCosmEmployeeFeeQuote` (GET /v1/cosm/employee/fee-quote)
- `listCosmInventory` (GET /v1/cosm/inventory)
- `listCosmPegs` (GET /v1/cosm/pegs)
- `getCosmStakeTenure` (GET /v1/cosm/stake-tenure)
- `listCosmUnlocks` (GET /v1/cosm/unlocks)
- `listCosmWithdrawals` (GET /v1/cosm/withdrawals)
- `listCreatorCreations` (GET /v1/creator/creations)
- `listCreatorCreationReviews` (GET /v1/creator/creations/{format}/{id}/reviews)
- `listCreatorExperienceKeys` (GET /v1/creator/experience-keys)
- `listCreatorReviews` (GET /v1/creator/reviews)
- `listCustomers` (GET /v1/customers)
- `listDaoProposals` (GET /v1/dao/proposals)
- `listDetectedEventEvents` (GET /v1/detected-events/events)
- `listDiscountCodes` (GET /v1/discount-codes)
- … and 855 more

**New models** (2275)

- `AmountCurrency`
- `AutomationResponse`
- `AutomationResponseData`
- `AutomationResponseDataLimits`
- `AutomationResponseDataQuietHours`
- `AutomationSharingScheduleResponse`
- `BodyRequest`
- `CreateAccountReconfirmDeletionRequest`
- `CreateAccountRequest`
- `CreateAccountRequestDeletionRequest`
- `CreateAdOffsiteCampaignRequest`
- `CreateAiCategorizeRequest`
- `CreateAiCopyRequest`
- `CreateAiCopyResponse`
- `CreateAiEnhanceDescriptionRequest`
- `CreateAiEnhanceListingRequest`
- `CreateAiEnhanceTitleRequest`
- `CreateAiExtractReceiptRequest`
- `CreateAiGenerateListingRequest`
- `CreateAiHelpRequest`
- `CreateAiHelpRequestContext`
- `CreateAiKeyRequest`
- `CreateAiKeyResponse`
- `CreateAiKeyResponseKey`
- `CreateAiKeyResponseKeyCustomConfig`
- `CreateAiKeyResponseKeyGrants`
- `CreateAiKeyResponseTest`
- `CreateAiKeyTestRequest`
- `CreateAiKeyTestResponse`
- `CreateAiMagicListingRequest`
- `CreateAnalyticExperimentDeclareRequest`
- `CreateAnalyticExperimentRequest`
- `CreateAnalyticExperimentRequestApplyPrice`
- `CreateAnalyticExperimentRequestArms`
- `CreateAnalyticGoalResponse`
- `CreateAnalyticGoalResponseData`
- `CreateApprovalDecideRequest`
- `CreateApprovalDecideResponse`
- `CreateApprovalDecideResponseData`
- `CreateApprovalDecideResponseDataOneOf1Reprice`
- `CreateApprovalDecideResponseDataOneOf2DetectedEvent`
- `CreateApprovalDecideResponseDataOneOf2DetectedEventSteps`
- `CreateApprovalDecideResponseDataOneOfProposed`
- `CreateApprovalDecideResponseDataOneOfSubject`
- `CreateAuthSessionSignOutRequest`
- `CreateAuthSessionSignOutResponse`
- `CreateAutomaticDiscountPreviewRequest`
- `CreateAutomaticDiscountPreviewRequestCart`
- `CreateAutomaticDiscountPreviewRequestDraft`
- `CreateAutomaticDiscountPreviewRequestDraftChannelsItem`
- `CreateAutomaticDiscountRequest`
- `CreateAutomaticDiscountRequestChannelsItem`
- `CreateAutomaticDiscountRequestExclusions`
- `CreateAutomaticDiscountRequestSchedule`
- `CreateAutomaticDiscountRequestScheduleWindows`
- `CreateAutomaticDiscountRequestStacking`
- `CreateAutomationPauseRequest`
- `CreateAutomationRuleImportRequest`
- `CreateAutomationRuleImportRequestOneOf1Recipes`
- `CreateAutomationRuleImportRequestOneOfMetadata`
- … and 2215 more

**Changed models** (508)

- `AnalyticExperimentResponseData`
- `CreateActionLogSearchTranslateResponse`
- `CreateAiTestKeyResponse`
- `CreateAutomationRuleImportResponse`
- `CreateBillingUpgradeRequest`
- `CreateBookExpenseResponseData`
- `CreateBrandingDropPublishResponseData`
- `CreateBrandingDropPublishResponseDataConfig`
- `CreateBrandingDropPublishResponseDataConfigAccessModesItem`
- `CreateBrandingDropResponseDataDrop`
- `CreateBrandingDropResponseDataDropConfig`
- `CreateBrandingEventCancelResponseData`
- `CreateBulkBatchItemResponse`
- `CreateCbxAccrualPurchaseResponseData`
- `CreateCbxBoostPauseResponse`
- `CreateCbxRateQuoteResponseData`
- `CreateCbxRedemptionQuoteResponseData`
- `CreateConnectionEmailImapResponse`
- `CreateConnectionEmailImapTestResponse`
- `CreateCosmCosmeticBuyCbxResponseDataOwnership`
- `CreateCreatorCardSetPublishResponseData`
- `CreateDetectedEventRulePlaceResponseDataItems`
- `CreateDetectedEventRuleReorderResponse`
- `CreateDetectedEventRuleReorderResponseData`
- `CreateDetectedEventRuleReorderResponseDataFilter`
- `CreateDetectedEventRuleReorderResponsePagination`
- `CreateDetectedEventRuleResponseData`
- `CreateGamePackBreakPickResponseDataCoupon`
- `CreateInboxCannedResponseResponseCannedResponse`
- `CreateInboxSendOfferRequest`
- `CreateInboxSendOfferResponseMessage`
- `CreateInventoryCsvImportResponse`
- `CreateInventoryUnitLookupResponseData`
- `CreateListingBulkResponseData`
- `CreateListingBulkUpdateResponse`
- `CreateListingByIdResponseItems`
- `CreateListingLinkResponseManagementAttention`
- `CreateListingPlatformTakeOverResponse`
- `CreateListingPlatformTakeOverResponseInFlightCommands`
- `CreateLookbookResponseDataBrand`
- `CreateLookbookResponseDataDesignBrand`
- `CreateLoyaltyTierResponseDataPerksItem`
- `CreateMagicAutoRunResponse`
- `CreateMagicScanResponsePhotoIdentifierIdentifier`
- `CreateMagicScanSynthesizeResponsePayload`
- `CreateMileageResponse`
- `CreateNftMarketListingResponseListing`
- `CreateOfferRespondResponse`
- `CreateOrderDisputeResponse`
- `CreateOrderPickupResponseData`
- `CreateOrderTakeOverResponse`
- `CreatePlatformAccountHistoryImportRequest`
- `CreatePlatformAccountHistoryImportResponse`
- `CreatePlatformAccountRefreshStatusResponseResults`
- `CreatePolicyPresetResponse`
- `CreatePolicyReturnReceivedResponseData`
- `CreatePriceRulePreviewItem`
- `CreatePriceRulePreviewItemStepsItem`
- `CreateProductSetBulkResponse`
- `CreateProductionCandidateAcceptResponseCandidate`
- … and 448 more

### buyer

**Removed models (breaking)** (1)

- `CreateBuyerScanResponseIdentifier`

**New operations** (7)

- `getBuyerGroupBuyShareLink` (GET /v1/buyer/group-buys/{id}/share-link)
- `getBuyerHomePet` (GET /v1/buyer/home/pets)
- `listBuyerLoyaltyPoints` (GET /v1/buyer/loyalty/{clubId}/points)
- `getBuyerLoyaltyReward` (GET /v1/buyer/loyalty/{clubId}/rewards)
- `listBuyerStoreCredit` (GET /v1/buyer/store-credit)
- `createBuyerLoyaltyRewardRedeem` (POST /v1/buyer/loyalty/{clubId}/rewards/{rewardId}/redeem)
- `updateBuyerHomePetActive` (PUT /v1/buyer/home/pets/active)

**Changed operations** (51)

- `getBuyerAnywhere` (GET /v1/buyer/anywhere)
- `listBuyerCatalogBrowse` (GET /v1/buyer/catalog/browse)
- `listBuyerCatalogSearch` (GET /v1/buyer/catalog/search)
- `listBuyerHotspots` (GET /v1/buyer/hotspots)
- `getBuyerMarketPurchaseOption` (GET /v1/buyer/market/purchase-options)
- `getBuyerPassport` (GET /v1/buyer/passports/{code})
- `listBuyerRegistrySearch` (GET /v1/buyer/registries/search)
- `listBuyerStoreListings` (GET /v1/buyer/stores/{slug}/listings)
- `updateBuyerBoard` (PATCH /v1/buyer/boards/{id})
- `updateBuyerHome` (PATCH /v1/buyer/home)
- `updateBuyerMonitor` (PATCH /v1/buyer/monitors/{id})
- `updateBuyerRegistry` (PATCH /v1/buyer/registries/{id})
- `createBuyerAgentSessionAct` (POST /v1/buyer/agent/sessions/{id}/act)
- `createBuyerAgentSessionReact` (POST /v1/buyer/agent/sessions/{id}/react)
- `createBuyerAgentSessionTurn` (POST /v1/buyer/agent/sessions/{id}/turns)
- `createBuyerBoard` (POST /v1/buyer/boards)
- `createBuyerBoardItem` (POST /v1/buyer/boards/{id}/items)
- `createBuyerCartOptimizer` (POST /v1/buyer/cart-optimizer)
- `createBuyerCartQuote` (POST /v1/buyer/cart/quote)
- `createBuyerCatalogListingRental` (POST /v1/buyer/catalog/listings/{slug}/rental)
- `createBuyerCatalogListingRentalQuote` (POST /v1/buyer/catalog/listings/{slug}/rental/quote)
- `createBuyerCatalogListingVideoRequest` (POST /v1/buyer/catalog/listings/{slug}/video-requests)
- `createBuyerCheckout` (POST /v1/buyer/checkout)
- `createBuyerEventRsvp` (POST /v1/buyer/events/{slug}/rsvp)
- `createBuyerIdentify` (POST /v1/buyer/identify)
- `createBuyerLayawayPay` (POST /v1/buyer/layaways/{id}/pay)
- `createBuyerListingTryOn` (POST /v1/buyer/listings/{slug}/try-on)
- `createBuyerLockon` (POST /v1/buyer/lockons)
- `createBuyerLockonConfirm` (POST /v1/buyer/lockons/{id}/confirm)
- `createBuyerLockonObserve` (POST /v1/buyer/lockons/{id}/observe)
- `createBuyerMonitor` (POST /v1/buyer/monitors)
- `createBuyerPackFairnessRotate` (POST /v1/buyer/packs/fairness/rotate)
- `createBuyerPackOpen` (POST /v1/buyer/packs/{slug}/open)
- `createBuyerPassportClaim` (POST /v1/buyer/passports/{code}/claim)
- `createBuyerPurchaseFit` (POST /v1/buyer/purchases/{id}/fit)
- `createBuyerRegistry` (POST /v1/buyer/registries)
- `createBuyerRegistryGiftThanked` (POST /v1/buyer/registries/{id}/gifts/{giftId}/thanked)
- `createBuyerRentalArrivalPhoto` (POST /v1/buyer/rentals/{id}/arrival-photos)
- `createBuyerRentalClaimResponse` (POST /v1/buyer/rentals/{id}/claim-response)
- `createBuyerRentalExtension` (POST /v1/buyer/rentals/{id}/extensions)
- `createBuyerRentalReturnShipped` (POST /v1/buyer/rentals/{id}/return-shipped)
- `createBuyerScan` (POST /v1/buyer/scan)
- `createBuyerScanSession` (POST /v1/buyer/scan/sessions)
- `createBuyerVaultList` (POST /v1/buyer/vault/{id}/list)
- `createBuyerVaultWithdraw` (POST /v1/buyer/vault/{id}/withdraw)
- `updateBuyerBoardLayout` (PUT /v1/buyer/boards/{id}/layout)
- `updateBuyerCheckoutControl` (PUT /v1/buyer/checkout/controls)
- `updateBuyerCollectionSetLeaderboard` (PUT /v1/buyer/collection/sets/leaderboard)
- `updateBuyerHomeBuilder` (PUT /v1/buyer/home/builders)
- `updateBuyerHomeLayout` (PUT /v1/buyer/home/layout)
- `updateBuyerRegistryItem` (PUT /v1/buyer/registries/{id}/items/{platformListingId})

**New models** (73)

- `CreateBuyerAgentSessionActRequest`
- `CreateBuyerAgentSessionReactRequest`
- `CreateBuyerAgentSessionTurnRequest`
- `CreateBuyerBoardItemRequest`
- `CreateBuyerBoardRequest`
- `CreateBuyerCartOptimizerRequest`
- `CreateBuyerCartQuoteRequest`
- `CreateBuyerCatalogListingRentalRequest`
- `CreateBuyerCatalogListingRentalRequestShipTo`
- `CreateBuyerCatalogListingVideoRequestRequest`
- `CreateBuyerCheckoutRequest`
- `CreateBuyerCheckoutRequestGift`
- `CreateBuyerCheckoutRequestPickupPoint`
- `CreateBuyerCheckoutRequestPickupPointAddress`
- `CreateBuyerCheckoutRequestShipTo`
- `CreateBuyerEventRsvpRequest`
- `CreateBuyerIdentifyRequest`
- `CreateBuyerLayawayPayRequest`
- `CreateBuyerListingTryOnRequest`
- `CreateBuyerLockonConfirmRequest`
- `CreateBuyerLockonObserveRequest`
- `CreateBuyerLockonObserveRequestAttributes`
- `CreateBuyerLockonRequest`
- `CreateBuyerLoyaltyRewardRedeemResponse`
- `CreateBuyerLoyaltyRewardRedeemResponseData`
- `CreateBuyerMonitorRequest`
- `CreateBuyerMonitorRequestQuery`
- `CreateBuyerPackFairnessRotateRequest`
- `CreateBuyerPackOpenRequest`
- `CreateBuyerPassportClaimRequest`
- `CreateBuyerPurchaseFitRequest`
- `CreateBuyerRegistryGiftThankedRequest`
- `CreateBuyerRegistryRequest`
- `CreateBuyerRentalArrivalPhotoRequest`
- `CreateBuyerRentalClaimResponseRequest`
- `CreateBuyerRentalExtensionRequest`
- `CreateBuyerRentalReturnShippedRequest`
- `CreateBuyerScanRequest`
- `CreateBuyerScanSessionRequest`
- `CreateBuyerVaultListRequest`
- `CreateBuyerVaultWithdrawRequest`
- `GetBuyerCatalogListingRentalResponseDataOptionsPhotosBack`
- `GetBuyerCatalogListingRentalResponseDataPolicy`
- `GetBuyerCatalogListingRentalResponseDataPolicyArrivalPhotos`
- `GetBuyerGroupBuyShareLinkResponse`
- `GetBuyerGroupBuyShareLinkResponseData`
- `GetBuyerGroupBuyShareLinkResponseDataNext`
- `GetBuyerHomePetResponse`
- `GetBuyerHomePetResponseData`
- `GetBuyerHomePetResponseDataPets`
- `GetBuyerLoyaltyRewardResponse`
- `GetBuyerLoyaltyRewardResponseData`
- `GetBuyerLoyaltyRewardResponseDataItems`
- `GetBuyerLoyaltyRewardResponseDataRedeemed`
- `ListBuyerLoyaltyPointsItem`
- `ListBuyerLoyaltyPointsResponse`
- `ListBuyerStoreCreditItem`
- `ListBuyerStoreCreditResponse`
- `NsValue`
- `UpdateBuyerBoardLayoutRequest`
- … and 13 more

**Changed models** (29)

- `BuyerCompanyResponseDataMembers`
- `BuyerCompanyResponseDataYou`
- `BuyerHomeResponseDataLayoutRef`
- `BuyerWholesaleQuoteResponseData`
- `CreateBuyerAgentSessionResponseBriefPending`
- `CreateBuyerCatalogListingVideoRequestResponseData`
- `CreateBuyerCompanyApprovalResponseData`
- `CreateBuyerIdentifyResponse`
- `CreateBuyerLockonConfirmResponseIdentifier`
- `CreateBuyerRegistryResponseData`
- `CreateBuyerRentalExtensionResponseData`
- `CreateBuyerScanResponse`
- `CreateBuyerWholesaleFreightRequestResponseData`
- `ErrorError`
- `GetBuyerCatalogListingRentalResponseData`
- `GetBuyerCatalogListingRentalResponseDataOptions`
- `GetBuyerEventResponseData`
- `GetBuyerHomePlaceableResponseDataItemsRef`
- `GetBuyerRentalResponseData`
- `GetBuyerRentalResponseDataExtensions`
- `GetBuyerSellerLoyaltyResponseDataMember`
- `GetBuyerSellerLoyaltyResponseDataMemberStanding`
- `GetBuyerVaultMarketOptionChainResponseRowsCall`
- `GetBuyerVaultMarketOptionPositionResponsePositionsContract`
- `GetBuyerVaultMarketPredictionLeaderboardResponse`
- `GetBuyerVaultMarketShareResponseAutoInvest`
- `ListBuyerEventsItem`
- `ListBuyerLiveStreamLineupItem`
- `ListBuyerVaultMarketShareAutoInvestItem`

## 0.2.0 (2026-11-27)

Generated from the Crossly API specs: seller `551c14338`, buyer `d64567faf`.

### seller

First release from this repo: 2742 operations, 5649 models.

### buyer

First release from this repo: 355 operations, 770 models.

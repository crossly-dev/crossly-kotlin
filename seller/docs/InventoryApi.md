# InventoryApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createCatalogMatchConfirm**](InventoryApi.md#createCatalogMatchConfirm) | **POST** /v1/catalog-matches/{id}/confirm | Confirm a catalog-match suggestion: links the item to the catalog product (sets its market_sku_id), so sold comps and market pricing apply to it.
[**createCatalogMatchDismiss**](InventoryApi.md#createCatalogMatchDismiss) | **POST** /v1/catalog-matches/{id}/dismiss | Dismiss a catalog-match suggestion. That product is never suggested for this item again.
[**createInventory**](InventoryApi.md#createInventory) | **POST** /v1/inventory | Create a new inventory item.
[**createInventoryAdjust**](InventoryApi.md#createInventoryAdjust) | **POST** /v1/inventory/{id}/adjust | Adjust stock with a reason.
[**createInventoryBulkArchive**](InventoryApi.md#createInventoryBulkArchive) | **POST** /v1/inventory/bulk-archive | Bulk archive inventory items (soft).
[**createInventoryBulkDelete**](InventoryApi.md#createInventoryBulkDelete) | **POST** /v1/inventory/bulk-delete | Bulk delete inventory items (delinks listings).
[**createInventoryBulkLabel**](InventoryApi.md#createInventoryBulkLabel) | **POST** /v1/inventory/bulk-labels | Bulk add/remove labels on inventory items.
[**createInventoryBulkQuantity**](InventoryApi.md#createInventoryBulkQuantity) | **POST** /v1/inventory/bulk-quantity | Set / add / subtract stock across many items, or set a stock per item; syncs live listings.
[**createInventoryBulkRestore**](InventoryApi.md#createInventoryBulkRestore) | **POST** /v1/inventory/bulk-restore | Restore archived inventory items (status returns to active, or sold_out when no stock).
[**createInventoryCatalogMatchRefresh**](InventoryApi.md#createInventoryCatalogMatchRefresh) | **POST** /v1/inventory/{id}/catalog-matches/refresh | Run catalog matching for one item now. An identifier (UPC, style code, catalogue number) that resolves to exactly one product links it; otherwise likely products are returned as suggestions to confirm.
[**createInventoryCsvExport**](InventoryApi.md#createInventoryCsvExport) | **POST** /v1/inventory/csv/export | Export inventory as CSV. Round-trips back through csv/import.
[**createInventoryCsvImport**](InventoryApi.md#createInventoryCsvImport) | **POST** /v1/inventory/csv/import | Import a CSV. Rows whose sku matches an existing item update it; others are added. Pass dryRun to preview.
[**createInventoryHoldRelease**](InventoryApi.md#createInventoryHoldRelease) | **POST** /v1/inventory/holds/{holdId}/release | Release an inventory hold.
[**createInventoryLabelPrint**](InventoryApi.md#createInventoryLabelPrint) | **POST** /v1/inventory/labels/print | Print inventory labels: SKU / QR labels for items, or bin labels for locations.
[**createInventoryLabelRename**](InventoryApi.md#createInventoryLabelRename) | **POST** /v1/inventory/labels/rename | Rename a label across every inventory item.
[**createInventoryMerge**](InventoryApi.md#createInventoryMerge) | **POST** /v1/inventory/merge | Merge inventory items that are the same physical item into one (stock is not summed).
[**createInventoryMove**](InventoryApi.md#createInventoryMove) | **POST** /v1/inventory/move | Move inventory items to a location.
[**createInventoryStockCountApply**](InventoryApi.md#createInventoryStockCountApply) | **POST** /v1/inventory/stock-counts/{id}/apply | Apply a stock count as a recount.
[**createInventoryUnitIdentifier**](InventoryApi.md#createInventoryUnitIdentifier) | **POST** /v1/inventory/{id}/units/identifiers | Record a serial, IMEI, or licence key against an inventory item.
[**createInventoryUnitLookup**](InventoryApi.md#createInventoryUnitLookup) | **POST** /v1/inventory/units/lookup | Find a unit by identifier, or by any scanned code.
[**createLocation**](InventoryApi.md#createLocation) | **POST** /v1/locations | Create an inventory location.
[**createRestockOrder**](InventoryApi.md#createRestockOrder) | **POST** /v1/restock-orders | Create a restock purchase order.
[**createRestockOrderPayWithFunding**](InventoryApi.md#createRestockOrderPayWithFunding) | **POST** /v1/restock-orders/{id}/pay-with-funding | Pay a restock purchase order with Crossly Funding.
[**createRestockOrderReceive**](InventoryApi.md#createRestockOrderReceive) | **POST** /v1/restock-orders/{id}/receive | Receive units of a restock purchase order into stock.
[**createSpatialPropertyDeedLease**](InventoryApi.md#createSpatialPropertyDeedLease) | **POST** /v1/spatial/property/deeds/{id}/lease | Offer your plot for lease.
[**createSpatialPropertyDeedList**](InventoryApi.md#createSpatialPropertyDeedList) | **POST** /v1/spatial/property/deeds/{id}/list | List your plot for resale.
[**createSpatialPropertyDeedMaintenance**](InventoryApi.md#createSpatialPropertyDeedMaintenance) | **POST** /v1/spatial/property/deeds/{id}/maintenance | Pay a plot&#39;s maintenance forward.
[**createSpatialPropertyLeaseAccept**](InventoryApi.md#createSpatialPropertyLeaseAccept) | **POST** /v1/spatial/property/leases/{id}/accept | Take a plot on lease.
[**createSpatialPropertyLeaseEnd**](InventoryApi.md#createSpatialPropertyLeaseEnd) | **POST** /v1/spatial/property/leases/{id}/end | End a lease (owner or tenant).
[**createSpatialPropertyLeaseRent**](InventoryApi.md#createSpatialPropertyLeaseRent) | **POST** /v1/spatial/property/leases/{id}/rent | Pay rent forward.
[**createSpatialPropertyListingBuy**](InventoryApi.md#createSpatialPropertyListingBuy) | **POST** /v1/spatial/property/listings/{id}/buy | Buy a plot on the resale market, in CBX.
[**createSpatialPropertyListingCancel**](InventoryApi.md#createSpatialPropertyListingCancel) | **POST** /v1/spatial/property/listings/{id}/cancel | Take your plot off the market.
[**createSpatialShopStaffPay**](InventoryApi.md#createSpatialShopStaffPay) | **POST** /v1/spatial/shop/staff/{grantId}/pay | Pay a staff member&#39;s wage forward.
[**createSpatialStreetClaim**](InventoryApi.md#createSpatialStreetClaim) | **POST** /v1/spatial/streets/{slug}/claim | Put your shop on a street.
[**createSpatialStreetOwnedUpkeep**](InventoryApi.md#createSpatialStreetOwnedUpkeep) | **POST** /v1/spatial/streets/owned/{id}/upkeep | Pay a street&#39;s upkeep forward.
[**createSpatialStreetPlotBuy**](InventoryApi.md#createSpatialStreetPlotBuy) | **POST** /v1/spatial/streets/{slug}/plots/{number}/buy | Buy a vacant plot from Crossly, in CBX.
[**createSpatialStreetRequest**](InventoryApi.md#createSpatialStreetRequest) | **POST** /v1/spatial/streets/requests | Ask to found a street.
[**createSpatialStreetRequestFound**](InventoryApi.md#createSpatialStreetRequestFound) | **POST** /v1/spatial/streets/requests/{id}/found | Found an approved street, in CBX.
[**deleteInventory**](InventoryApi.md#deleteInventory) | **DELETE** /v1/inventory/{id} | Soft-archive an inventory item.
[**deleteLocation**](InventoryApi.md#deleteLocation) | **DELETE** /v1/locations/{id} | Archive an inventory location.
[**deleteRestockOrder**](InventoryApi.md#deleteRestockOrder) | **DELETE** /v1/restock-orders/{id} | Delete a draft restock purchase order.
[**deleteSpatialStreetPlot**](InventoryApi.md#deleteSpatialStreetPlot) | **DELETE** /v1/spatial/streets/{slug}/plot | Take your shop off a street.
[**getGameEventSummary**](InventoryApi.md#getGameEventSummary) | **GET** /v1/games/events/{eventId}/summary | The results of one of your metaverse events (a Branding event of type scavenger_hunt or pack_break): for a hunt -- status, place, coins and clues, players, finishers, winners (place, masked name, when) and the rewards paid or failed per kind; for a pack break -- status, whether it is live on the stage, spots, spots sold and hits revealed. 404 for an event that is not a World event of yours.
[**getGameHuntBuild**](InventoryApi.md#getGameHuntBuild) | **GET** /v1/games/hunts/{id}/build | One of your scavenger hunts as the in-world builder sees it: place, rules (days, time limit, hints, winners, ordered), rewards, the build document (coins and clue signs with positions), what still blocks publishing, and buildLink -- the Worlds app link that opens the builder. Read-only: coins are placed in the World.
[**getGameLeaderboard**](InventoryApi.md#getGameLeaderboard) | **GET** /v1/games/leaderboards | Game leaderboards: for each of Price Guess (wins, then points), scavenger hunts (finished) and speed trades (won), the top ten this week (Monday 00:00 UTC on) under week and of all time under all -- rank, name, named, value and, for Price Guess, score. A name appears only for somebody who chose to be seen by name in Crossly World; everyone else is \&quot;A player\&quot; in their place.
[**getHome**](InventoryApi.md#getHome) | **GET** /v1/homes/{slug} | A home by its address, as you may see it: open homes to anybody, friends-only homes to mutual follows, locked homes to their owner. 404 when you may not enter.
[**getHomeMine**](InventoryApi.md#getHomeMine) | **GET** /v1/homes/mine | Your Crossly World home: its address, privacy (open / friends / locked), theme, the room, the layout (each piece with what it shows -- things you no longer own are left out at read time) and the guestbook. Made on first read.
[**getInventory**](InventoryApi.md#getInventory) | **GET** /v1/inventory/{id} | Get one inventory item with platform listings.
[**getInventoryAging**](InventoryApi.md#getInventoryAging) | **GET** /v1/inventory/aging | Unsold stock by days since first listed (unlisted, 0-7, 7-30, 30-90, 90+), each bucket with items, units, known cost (items without a cost counted separately) and listed value.
[**getInventoryCatalogMatch**](InventoryApi.md#getInventoryCatalogMatch) | **GET** /v1/inventory/{id}/catalog-matches | One inventory item&#39;s catalog binding (if confirmed) and its pending match suggestions.
[**getInventoryFacet**](InventoryApi.md#getInventoryFacet) | **GET** /v1/inventory/facets | Distinct brands + categories across this user&#39;s inventory.
[**getInventoryKit**](InventoryApi.md#getInventoryKit) | **GET** /v1/inventory/{id}/kit | Get an inventory kit&#39;s contents.
[**getInventoryLabel**](InventoryApi.md#getInventoryLabel) | **GET** /v1/inventory/labels | List every distinct label across this user&#39;s inventory.
[**getInventoryLabelPrintSetting**](InventoryApi.md#getInventoryLabelPrintSetting) | **GET** /v1/inventory/labels/print-settings | The store&#39;s default label template and fields, and every template.
[**getInventoryLabelStat**](InventoryApi.md#getInventoryLabelStat) | **GET** /v1/inventory/labels/stats | List distinct labels with usage counts + colors.
[**getInventorySellThrough**](InventoryApi.md#getInventorySellThrough) | **GET** /v1/inventory/sell-through | Cohort sell-through: of the items first listed in the window (default 30-60 days ago), the share sold within 30 days of listing, with n, immature items left out, and the change vs the previous window in percentage points (pp).
[**getInventorySkuExist**](InventoryApi.md#getInventorySkuExist) | **GET** /v1/inventory/sku-exists | Check whether a SKU is already in use on this user&#39;s inventory.
[**getInventoryStale**](InventoryApi.md#getInventoryStale) | **GET** /v1/inventory/stale | Stale listings: active listings live at least &#x60;days&#x60; (60, 90 default, or 180) since they first went live, oldest first, each with days listed, likes and known shelf cost in cents (null when unknown); the page carries the cost tied up in the whole set and how many have no known cost.
[**getInventoryStockCount**](InventoryApi.md#getInventoryStockCount) | **GET** /v1/inventory/stock-counts/{id} | Get a stock count with its lines.
[**getInventoryStockCountVariance**](InventoryApi.md#getInventoryStockCountVariance) | **GET** /v1/inventory/stock-counts/{id}/variance | Get what a stock count found against the books.
[**getInventoryValueHistory**](InventoryApi.md#getInventoryValueHistory) | **GET** /v1/inventory/value-history | Cost and listed value of unsold stock over time, oldest first (one point per nightly snapshot).
[**getLocationContent**](InventoryApi.md#getLocationContent) | **GET** /v1/locations/{id}/contents | Get what is stored in one inventory location.
[**getMainStage**](InventoryApi.md#getMainStage) | **GET** /v1/main-stage | The Crossly World Main Stage right now: the live show (title, kind, host lineup), the stream on its big screen while a lineup host is on air, how many people are there (it holds 64 per copy and opens copies as it fills) and what is on next.
[**getPetMine**](InventoryApi.md#getPetMine) | **GET** /v1/pets/mine | Your Crossly World pets: every kind (cat, dog, slab bot) with whether you own it, when it was earned and the ways to earn it (a quest or a reputation level -- pets are never sold), plus the pet walking beside you and the one greeting visitors at your shop door.
[**getReputation**](InventoryApi.md#getReputation) | **GET** /v1/reputation/{profile} | Somebody&#39;s public reputation levels by their storefront handle: the level on each track and their nameplate badge. 404 for an unknown handle.
[**getReputationMine**](InventoryApi.md#getReputationMine) | **GET** /v1/reputation/mine | Your Crossly World reputation: four tracks (trader, collector, seller, host) with points, level, what each level has unlocked and the next unlock, and how the points were earned (recency-weighted; a lost dispute or a failed authentication costs points). Earned from real activity only; nothing buys a level.
[**getRestockOrder**](InventoryApi.md#getRestockOrder) | **GET** /v1/restock-orders/{id} | Get a restock purchase order with its lines and receipts.
[**getSpatialAddress**](InventoryApi.md#getSpatialAddress) | **GET** /v1/spatial/address/{street}/{number} | The shop at an address.
[**getSpatialAuctionPublic**](InventoryApi.md#getSpatialAuctionPublic) | **GET** /v1/spatial/auction/public/{slug} | A shared saleroom, opened by its public share handle.
[**getSpatialAuctionRoom**](InventoryApi.md#getSpatialAuctionRoom) | **GET** /v1/spatial/auction/rooms/{sceneId} | What the rostrum says in this room, right now.
[**getSpatialEmote**](InventoryApi.md#getSpatialEmote) | **GET** /v1/spatial/emotes | Your Crossly World emotes: every emote pack (unlocked or not, with the quest that unlocks it), your 8-slot emote wheel as stored and as it shows (labels, locks, ready dots), and the moments earned and not yet played.
[**getSpatialEmployeeConfig**](InventoryApi.md#getSpatialEmployeeConfig) | **GET** /v1/spatial/employee/config | How the shop employee in one of your rooms is configured.
[**getSpatialParty**](InventoryApi.md#getSpatialParty) | **GET** /v1/spatial/party | Your Crossly World party: party is null when you are in none, else its id, leader and up to 8 members (each with the place and copy they are in right now, or null), plus the invites it has out. invites lists the invites waiting for you.
[**getSpatialProperty**](InventoryApi.md#getSpatialProperty) | **GET** /v1/spatial/property | Your plots and tenancies.
[**getSpatialPublic**](InventoryApi.md#getSpatialPublic) | **GET** /v1/spatial/public/{slug} | A shared room, as a visitor sees it.
[**getSpatialScene**](InventoryApi.md#getSpatialScene) | **GET** /v1/spatial/scenes/{id} | A solved room: every item, where it sits, and why.
[**getSpatialSceneWarehouse**](InventoryApi.md#getSpatialSceneWarehouse) | **GET** /v1/spatial/scenes/{id}/warehouse | A warehouse room: your racks, where they stand, and what is on each.
[**getSpatialShopStaff**](InventoryApi.md#getSpatialShopStaff) | **GET** /v1/spatial/shop/staff | Your shop&#39;s staff and their wages.
[**getSpatialStreet**](InventoryApi.md#getSpatialStreet) | **GET** /v1/spatial/streets/{slug} | A street: every plot and the shop open on each.
[**getSpatialStreetFounding**](InventoryApi.md#getSpatialStreetFounding) | **GET** /v1/spatial/streets/founding | What founding a street costs.
[**getSpatialStreetPlotQuote**](InventoryApi.md#getSpatialStreetPlotQuote) | **GET** /v1/spatial/streets/{slug}/plots/{number}/quote | What a plot costs.
[**getWorldPulse**](InventoryApi.md#getWorldPulse) | **GET** /v1/world/pulse | Crossly World&#39;s pulse, aggregated with no people in it: the public world shops that made a sale today (slugs only -- never counts, amounts or buyers), the times the world&#39;s shops passed each sales milestone today (each fires a fireworks show), and what Crossly Cares took in this month against the Commons fountain&#39;s mark.
[**getWorldRoomFunnel**](InventoryApi.md#getWorldRoomFunnel) | **GET** /v1/world/rooms/{sceneId}/funnel | Your room&#39;s funnel over the last &#x60;days&#x60; (1-35, default 30): visitors (people, once a day), looks, items opened, checkouts started from the room, paid sales and revenueCents. Sales count only lines the room itself put in a cart.
[**getWorldShelf**](InventoryApi.md#getWorldShelf) | **GET** /v1/world/shelf/{listingSlug} | Where a Crossly listing sits on a shelf in a public room right now (roomSlug, roomName, itemId), or data:null when it is in no room.
[**getWorldSkusCheapest**](InventoryApi.md#getWorldSkusCheapest) | **GET** /v1/world/skus/{skuId}/cheapest | The cheapest copy of a catalogue piece for sale on Crossly now, matched by the catalogue id (listingSlug, priceCents, and the room and item when it stands on a shelf), or data:null.
[**listCatalogMatches**](InventoryApi.md#listCatalogMatches) | **GET** /v1/catalog-matches | Pending catalog-match suggestions: inventory items that look like a catalog product, awaiting your confirm.
[**listFestivals**](InventoryApi.md#listFestivals) | **GET** /v1/festivals | Live and upcoming Crossly World festivals, soonest first: a weekend when every street wears one decor and the festival quest line (limited pins) counts. meta.live is the festival on now, if any.
[**listGameBreakUpcoming**](InventoryApi.md#listGameBreakUpcoming) | **GET** /v1/games/breaks/upcoming | Pack breaks staged on shop stages in Crossly World, live first then soonest: the break, its shop, start time, spots (taken or not, buyer masked), hits revealed so far, and buyUrl -- the break&#39;s page on crossly.net, the only place a spot is bought (null once every spot has sold).
[**listGameHuntMine**](InventoryApi.md#listGameHuntMine) | **GET** /v1/games/hunts/mine | Your scavenger hunts (spec WD6: made from Branding events, built in Crossly World), newest first: title, place slug, the event it belongs to (eventId), your discount code if it rewards one, whether it is a draft (not yet built and published), live or ended, its coins, and how many people finished.
[**listGameHunts**](InventoryApi.md#listGameHunts) | **GET** /v1/games/hunts | Scavenger hunts running now in Crossly World shops and pop-up stalls, ending soonest first: title, shop (name and slug -- for a hunt at a stall, the street slug, with stall.bookingId set), how many tokens, what finishing unlocks (\&quot;10% off\&quot; -- never the code), when it ends and how many people have finished. Optional place filters to one shop or street slug.
[**listGameResultMine**](InventoryApi.md#listGameResultMine) | **GET** /v1/games/results/mine | Your market-game results, newest first: game (price_guess, price_guess_solo, hunt, speed_trade, break_host), the round/hunt/trade/break id, score, whether you won, Bucks prize in cents (0 while prizes are pins only) and detail. meta.unlocks lists the hunt coupons you earned (with their codes); meta.hits the break hits pulled for spots you bought, with the order each ships with.
[**listHomeMineBuilders**](InventoryApi.md#listHomeMineBuilders) | **GET** /v1/homes/mine/builders | Your co-builders: friends you let rearrange your home in the world (move, turn, take out your things, add free furniture; never your bought pieces). Each: userId, name, friends (false once the friendship ended: listed but powerless).
[**listHomeOfTheWeek**](InventoryApi.md#listHomeOfTheWeek) | **GET** /v1/homes/of-the-week | Home of the week: open homes by how many different people signed their guestbook in the last 7 days, most first.
[**listInventory**](InventoryApi.md#listInventory) | **GET** /v1/inventory | List inventory items.
[**listInventoryActivity**](InventoryApi.md#listInventoryActivity) | **GET** /v1/inventory/{id}/activity | Activity log for an inventory item (created/sold/edited/etc.).
[**listInventoryAdjustments**](InventoryApi.md#listInventoryAdjustments) | **GET** /v1/inventory/adjustments | List stock adjustments (the adjustments ledger).
[**listInventoryHoldIssues**](InventoryApi.md#listInventoryHoldIssues) | **GET** /v1/inventory/holds/issues | List the stock problems the holds ledger finds.
[**listInventoryHolds**](InventoryApi.md#listInventoryHolds) | **GET** /v1/inventory/{id}/holds | List the holds on an inventory item.
[**listInventoryIds**](InventoryApi.md#listInventoryIds) | **GET** /v1/inventory/ids | Filter inventory → return matching id list.
[**listInventoryReorder**](InventoryApi.md#listInventoryReorder) | **GET** /v1/inventory/reorder | List items due a restock (at or below their reorder point).
[**listInventoryStockCounts**](InventoryApi.md#listInventoryStockCounts) | **GET** /v1/inventory/stock-counts | List stock counts.
[**listInventoryUnits**](InventoryApi.md#listInventoryUnits) | **GET** /v1/inventory/{id}/units | List the individually identified units of an inventory item.
[**listJobAppraisals**](InventoryApi.md#listJobAppraisals) | **GET** /v1/jobs/appraisals | Open price checks appraisers can answer (Collector level 3+ holding 3+ pieces in the category), newest first, optionally one market category. Each has its bounty; meta.payOn says whether bounties are paid yet.
[**listJobShifts**](InventoryApi.md#listJobShifts) | **GET** /v1/jobs/shifts | Open shifts on the Crossly World Jobs board, soonest first: shop staff shifts in boutiques and grading-desk helper shifts, each with its window, place and pay. meta.payOn says whether Crossly is paying jobs yet.
[**listLocations**](InventoryApi.md#listLocations) | **GET** /v1/locations | List the store&#39;s inventory locations (warehouses, zones, shelves, bins).
[**listMainStageEvents**](InventoryApi.md#listMainStageEvents) | **GET** /v1/main-stage/events | Live and upcoming Main Stage events, soonest first: brand launches, creator meetups, talks, live sales and festival shows, each with its window and host lineup.
[**listRestockOrders**](InventoryApi.md#listRestockOrders) | **GET** /v1/restock-orders | List restock purchase orders.
[**listSpatialAuctionRoomLots**](InventoryApi.md#listSpatialAuctionRoomLots) | **GET** /v1/spatial/auction/rooms/{sceneId}/lots | The catalogue: every lot in the session this room is hosting.
[**listSpatialAuctionRooms**](InventoryApi.md#listSpatialAuctionRooms) | **GET** /v1/spatial/auction/rooms | Rooms of yours that are hosting an auction.
[**listSpatialDeedListings**](InventoryApi.md#listSpatialDeedListings) | **GET** /v1/spatial/deeds/listings | Plots for resale.
[**listSpatialEmployeeSessions**](InventoryApi.md#listSpatialEmployeeSessions) | **GET** /v1/spatial/employee/sessions | The itemised bill: one row per customer-conversation.
[**listSpatialEmployeeUsage**](InventoryApi.md#listSpatialEmployeeUsage) | **GET** /v1/spatial/employee/usage | What your shop employees cost over a period, per room.
[**listSpatialMoments**](InventoryApi.md#listSpatialMoments) | **GET** /v1/spatial/moments | Your moment emotes, newest first: unbox (a Crossly purchase delivered), slab_flip (a card graded through Crossly Grading), handshake (a trade-table shake settled). Each plays once in a room; playedAt is null until then. ready&#x3D;true lists only the unplayed ones.
[**listSpatialPartyWishlist**](InventoryApi.md#listSpatialPartyWishlist) | **GET** /v1/spatial/party/wishlist | Your party&#39;s shared wishlist, newest first: each listing (title, price in cents, image, shop slug while it is live), who added it, and every member&#39;s thumb up or down with the totals. Empty when you are in no party.
[**listSpatialPublic**](InventoryApi.md#listSpatialPublic) | **GET** /v1/spatial/public | Public rooms anyone can walk into.
[**listSpatialPublicOffers**](InventoryApi.md#listSpatialPublicOffers) | **GET** /v1/spatial/public/{slug}/offers | What is for sale in a shared room.
[**listSpatialSceneMovements**](InventoryApi.md#listSpatialSceneMovements) | **GET** /v1/spatial/scenes/{id}/movements | Stock movements in a room over a time window.
[**listSpatialScenes**](InventoryApi.md#listSpatialScenes) | **GET** /v1/spatial/scenes | The rooms this account has.
[**listSpatialShopAddresses**](InventoryApi.md#listSpatialShopAddresses) | **GET** /v1/spatial/shop/addresses | Your shop&#39;s addresses.
[**listSpatialStaffing**](InventoryApi.md#listSpatialStaffing) | **GET** /v1/spatial/staffing | Shops you work in.
[**listSpatialStreetMine**](InventoryApi.md#listSpatialStreetMine) | **GET** /v1/spatial/streets/mine | Streets your store holds.
[**listSpatialStreets**](InventoryApi.md#listSpatialStreets) | **GET** /v1/spatial/streets | Every street in the world.
[**listWorldBlocks**](InventoryApi.md#listWorldBlocks) | **GET** /v1/world/blocks | The people you blocked in Crossly World, as you saw them (label, never the account behind a pseudonym), oldest first. Blocks are made in a room, on the person.
[**listWorldItemSearch**](InventoryApi.md#listWorldItemSearch) | **GET** /v1/world/items/search | Find an item on a shelf anywhere in Crossly World: what public rooms have for sale now, by title or catalogue name (q, 2+ characters). Each hit names the room (roomSlug) and the item (itemId); /c/&lt;roomSlug&gt;?item&#x3D;&lt;itemId&gt; opens it there.
[**listWorldRoomWants**](InventoryApi.md#listWorldRoomWants) | **GET** /v1/world/rooms/{sceneId}/wants | Items your room shows but does not sell that visitors said they would buy (\&quot;I&#39;d buy this\&quot;), most wanted first: itemId and how many people.
[**searchInventoryUnits**](InventoryApi.md#searchInventoryUnits) | **GET** /v1/inventory/units | Search the identified units of your store (serials, IMEIs) across every item.
[**updateInventory**](InventoryApi.md#updateInventory) | **PATCH** /v1/inventory/{id} | Update an inventory item (partial).
[**updateInventoryAssignee**](InventoryApi.md#updateInventoryAssignee) | **PATCH** /v1/inventory/assignee | Assign many inventory items to a teammate, round robin across several, or unassign them (null).
[**updateInventoryAssigneeById**](InventoryApi.md#updateInventoryAssigneeById) | **PATCH** /v1/inventory/{id}/assignee | Assign one inventory item to a teammate, or unassign it (null).
[**updateInventoryKit**](InventoryApi.md#updateInventoryKit) | **PUT** /v1/inventory/{id}/kit | Set an inventory kit&#39;s contents.
[**updateInventoryLabelPrintSetting**](InventoryApi.md#updateInventoryLabelPrintSetting) | **PUT** /v1/inventory/labels/print-settings | Set the store&#39;s default label template and fields.
[**updateLocation**](InventoryApi.md#updateLocation) | **PATCH** /v1/locations/{id} | Change an inventory location.
[**updateRestockOrder**](InventoryApi.md#updateRestockOrder) | **PATCH** /v1/restock-orders/{id} | Update a restock purchase order, send it or close it.
[**updateSpatialEmployeeConfig**](InventoryApi.md#updateSpatialEmployeeConfig) | **PUT** /v1/spatial/employee/config | Create or replace the shop employee in one of your rooms.
[**updateSpatialShopStaffWage**](InventoryApi.md#updateSpatialShopStaffWage) | **PUT** /v1/spatial/shop/staff/{grantId}/wage | Set a staff member&#39;s weekly wage.


<a name="createCatalogMatchConfirm"></a>
# **createCatalogMatchConfirm**
> CreateCatalogMatchConfirmResponse createCatalogMatchConfirm(id)

Confirm a catalog-match suggestion: links the item to the catalog product (sets its market_sku_id), so sold comps and market pricing apply to it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateCatalogMatchConfirmResponse = apiInstance.createCatalogMatchConfirm(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createCatalogMatchConfirm")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createCatalogMatchConfirm")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateCatalogMatchConfirmResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createCatalogMatchDismiss"></a>
# **createCatalogMatchDismiss**
> CreateCatalogMatchConfirmResponse createCatalogMatchDismiss(id)

Dismiss a catalog-match suggestion. That product is never suggested for this item again.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateCatalogMatchConfirmResponse = apiInstance.createCatalogMatchDismiss(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createCatalogMatchDismiss")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createCatalogMatchDismiss")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateCatalogMatchConfirmResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createInventory"></a>
# **createInventory**
> CreateInventoryResponse createInventory(createInventoryRequest)

Create a new inventory item.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createInventoryRequest : CreateInventoryRequest =  // CreateInventoryRequest | 
try {
    val result : CreateInventoryResponse = apiInstance.createInventory(createInventoryRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryRequest** | **CreateInventoryRequest**|  |

### Return type

**CreateInventoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryAdjust"></a>
# **createInventoryAdjust**
> CreateInventoryAdjustResponse createInventoryAdjust(id, createInventoryAdjustRequest)

Adjust stock with a reason.

Send &#x60;delta&#x60; (signed) or &#x60;setTo&#x60;, and a &#x60;reason&#x60;: received, recount, damaged, lost, found, written_off, returned, transfer or correction. &#x60;note&#x60; is kept on the ledger row. &#x60;unitIds&#x60; (damaged / lost / written_off only) marks those identified units written off; with no delta it removes one per unit. Returns the ledger row (&#x60;adjustment&#x60;), the new counters and, when the marketplaces were updated, &#x60;cascade&#x60;. 400 &#x60;stock_adjustment_direction&#x60; when the reason runs the other way, &#x60;stock_adjustment_insufficient&#x60; when removing more than is available, &#x60;stock_adjustment_noop&#x60; for no change, &#x60;stock_adjustment_units_invalid&#x60; for units that are not on the shelf for this item.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
val createInventoryAdjustRequest : CreateInventoryAdjustRequest =  // CreateInventoryAdjustRequest | 
try {
    val result : CreateInventoryAdjustResponse = apiInstance.createInventoryAdjust(id, createInventoryAdjustRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryAdjust")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryAdjust")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createInventoryAdjustRequest** | **CreateInventoryAdjustRequest**|  |

### Return type

**CreateInventoryAdjustResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryBulkArchive"></a>
# **createInventoryBulkArchive**
> CreateInventoryBulkArchiveResponse createInventoryBulkArchive(createSaleBulkDeleteRequest)

Bulk archive inventory items (soft).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createSaleBulkDeleteRequest : CreateSaleBulkDeleteRequest =  // CreateSaleBulkDeleteRequest | 
try {
    val result : CreateInventoryBulkArchiveResponse = apiInstance.createInventoryBulkArchive(createSaleBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryBulkArchive")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryBulkArchive")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  |

### Return type

**CreateInventoryBulkArchiveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryBulkDelete"></a>
# **createInventoryBulkDelete**
> CreateInventoryBulkDeleteResponse createInventoryBulkDelete(createInventoryBulkDeleteRequest)

Bulk delete inventory items (delinks listings).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createInventoryBulkDeleteRequest : CreateInventoryBulkDeleteRequest =  // CreateInventoryBulkDeleteRequest | 
try {
    val result : CreateInventoryBulkDeleteResponse = apiInstance.createInventoryBulkDelete(createInventoryBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryBulkDelete")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryBulkDelete")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryBulkDeleteRequest** | **CreateInventoryBulkDeleteRequest**|  |

### Return type

**CreateInventoryBulkDeleteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryBulkLabel"></a>
# **createInventoryBulkLabel**
> CreateInventoryBulkLabelResponse createInventoryBulkLabel(createInventoryBulkLabelRequest)

Bulk add/remove labels on inventory items.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createInventoryBulkLabelRequest : CreateInventoryBulkLabelRequest =  // CreateInventoryBulkLabelRequest | 
try {
    val result : CreateInventoryBulkLabelResponse = apiInstance.createInventoryBulkLabel(createInventoryBulkLabelRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryBulkLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryBulkLabel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryBulkLabelRequest** | **CreateInventoryBulkLabelRequest**|  |

### Return type

**CreateInventoryBulkLabelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryBulkQuantity"></a>
# **createInventoryBulkQuantity**
> CreateInventoryBulkQuantityResponse createInventoryBulkQuantity()

Set / add / subtract stock across many items, or set a stock per item; syncs live listings.

Two bodies. {ids, mode: \&quot;set\&quot;|\&quot;increase\&quot;|\&quot;decrease\&quot;, value, syncMarketplaces?} applies one value to every id. {mode: \&quot;set\&quot;, items: [{id, quantity}], syncMarketplaces?} sets each item to its own quantity (1-5000 items, each id once; a repeated id, more than 5000 items, or a body mixing items with ids/value is a 400 naming both shapes). The value is the AVAILABLE stock (reserved units of open orders are kept). Stock changes at once; live listings are pushed in the background against the returned bulkJobId (anything dropping to 0 is delisted). Response: {affected, skipped, bulkJobId?}: skipped &#x3D; ids that did not move (already at that number, or not yours). Send an Idempotency-Key to retry safely.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : CreateInventoryBulkQuantityResponse = apiInstance.createInventoryBulkQuantity()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryBulkQuantity")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryBulkQuantity")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateInventoryBulkQuantityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createInventoryBulkRestore"></a>
# **createInventoryBulkRestore**
> CreateInventoryBulkRestoreResponse createInventoryBulkRestore(createSaleBulkDeleteRequest)

Restore archived inventory items (status returns to active, or sold_out when no stock).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createSaleBulkDeleteRequest : CreateSaleBulkDeleteRequest =  // CreateSaleBulkDeleteRequest | 
try {
    val result : CreateInventoryBulkRestoreResponse = apiInstance.createInventoryBulkRestore(createSaleBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryBulkRestore")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryBulkRestore")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  |

### Return type

**CreateInventoryBulkRestoreResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryCatalogMatchRefresh"></a>
# **createInventoryCatalogMatchRefresh**
> CreateInventoryCatalogMatchRefreshResponse createInventoryCatalogMatchRefresh(id)

Run catalog matching for one item now. An identifier (UPC, style code, catalogue number) that resolves to exactly one product links it; otherwise likely products are returned as suggestions to confirm.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateInventoryCatalogMatchRefreshResponse = apiInstance.createInventoryCatalogMatchRefresh(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryCatalogMatchRefresh")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryCatalogMatchRefresh")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateInventoryCatalogMatchRefreshResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createInventoryCsvExport"></a>
# **createInventoryCsvExport**
> kotlin.String createInventoryCsvExport(createInventoryCsvExportRequest)

Export inventory as CSV. Round-trips back through csv/import.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createInventoryCsvExportRequest : CreateInventoryCsvExportRequest =  // CreateInventoryCsvExportRequest | 
try {
    val result : kotlin.String = apiInstance.createInventoryCsvExport(createInventoryCsvExportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryCsvExport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryCsvExport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryCsvExportRequest** | **CreateInventoryCsvExportRequest**|  | [optional]

### Return type

**kotlin.String**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryCsvImport"></a>
# **createInventoryCsvImport**
> CreateInventoryCsvImportResponse createInventoryCsvImport(createInventoryCsvImportRequest)

Import a CSV. Rows whose sku matches an existing item update it; others are added. Pass dryRun to preview.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createInventoryCsvImportRequest : CreateInventoryCsvImportRequest =  // CreateInventoryCsvImportRequest | 
try {
    val result : CreateInventoryCsvImportResponse = apiInstance.createInventoryCsvImport(createInventoryCsvImportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryCsvImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryCsvImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryCsvImportRequest** | **CreateInventoryCsvImportRequest**|  |

### Return type

**CreateInventoryCsvImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryHoldRelease"></a>
# **createInventoryHoldRelease**
> CreateInventoryHoldReleaseResponse createInventoryHoldRelease(holdId, createInventoryHoldReleaseRequest)

Release an inventory hold.

Ends a hold now and puts its units back on sale. 404 for a hold that is not yours; 409 &#x60;hold_already_released&#x60; for one that already ended (released, converted to an order or expired).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val holdId : kotlin.String = holdId_example // kotlin.String | 
val createInventoryHoldReleaseRequest : CreateInventoryHoldReleaseRequest =  // CreateInventoryHoldReleaseRequest | 
try {
    val result : CreateInventoryHoldReleaseResponse = apiInstance.createInventoryHoldRelease(holdId, createInventoryHoldReleaseRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryHoldRelease")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryHoldRelease")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **holdId** | **kotlin.String**|  |
 **createInventoryHoldReleaseRequest** | **CreateInventoryHoldReleaseRequest**|  | [optional]

### Return type

**CreateInventoryHoldReleaseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryLabelPrint"></a>
# **createInventoryLabelPrint**
> CreateInventoryLabelPrintResponse createInventoryLabelPrint(createInventoryLabelPrintRequest)

Print inventory labels: SKU / QR labels for items, or bin labels for locations.

Send &#x60;itemIds&#x60; OR &#x60;locationIds&#x60; (up to 500), optionally &#x60;template&#x60;, &#x60;fields&#x60; and &#x60;copies&#x60; (1-10); a missing template or field list is the store&#39;s default. Every label carries a QR of the item&#39;s (or location&#39;s) Crossly page, and a Code 128 barcode of its SKU (location code) where the template has one. Sent to your print station (the Crossly desktop app includes one) when it is online and prints the size: &#x60;{ mode: \&quot;agent\&quot;, jobId, pdfUrl }&#x60;; otherwise, or with &#x60;pdfOnly&#x60;, &#x60;{ mode: \&quot;pdf\&quot;, url, reason }&#x60;, a signed PDF link valid 10 minutes. Templates: &#x60;sku_qr_2x1&#x60; (2 × 1 in roll, QR + text), &#x60;sku_barcode_2x1&#x60; (2 × 1 in roll, Code 128 of the SKU), &#x60;bin_4x6&#x60; (4 × 6 in: code large, QR, barcode), &#x60;avery_5160&#x60; (Letter sheet of 30). Fields: &#x60;title&#x60;, &#x60;sku&#x60;, &#x60;price&#x60;, &#x60;location&#x60;, &#x60;size&#x60;. 404 when an id is not yours.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createInventoryLabelPrintRequest : CreateInventoryLabelPrintRequest =  // CreateInventoryLabelPrintRequest | 
try {
    val result : CreateInventoryLabelPrintResponse = apiInstance.createInventoryLabelPrint(createInventoryLabelPrintRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryLabelPrint")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryLabelPrint")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryLabelPrintRequest** | **CreateInventoryLabelPrintRequest**|  | [optional]

### Return type

**CreateInventoryLabelPrintResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryLabelRename"></a>
# **createInventoryLabelRename**
> UpdatedResponse createInventoryLabelRename(createListingTagRenameRequest)

Rename a label across every inventory item.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createListingTagRenameRequest : CreateListingTagRenameRequest =  // CreateListingTagRenameRequest | 
try {
    val result : UpdatedResponse = apiInstance.createInventoryLabelRename(createListingTagRenameRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryLabelRename")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryLabelRename")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingTagRenameRequest** | **CreateListingTagRenameRequest**|  |

### Return type

**UpdatedResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryMerge"></a>
# **createInventoryMerge**
> CreateInventoryMergeResponse createInventoryMerge(createInventoryMergeRequest)

Merge inventory items that are the same physical item into one (stock is not summed).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createInventoryMergeRequest : CreateInventoryMergeRequest =  // CreateInventoryMergeRequest | 
try {
    val result : CreateInventoryMergeResponse = apiInstance.createInventoryMerge(createInventoryMergeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryMerge")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryMerge")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryMergeRequest** | **CreateInventoryMergeRequest**|  |

### Return type

**CreateInventoryMergeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryMove"></a>
# **createInventoryMove**
> CreateInventoryMoveResponse createInventoryMove(createInventoryMoveRequest)

Move inventory items to a location.

Sets each item&#39;s location and its storage bin to the location&#39;s code; identified units that sat with the item move too. &#x60;unitIds&#x60; places single units (copies kept in another bin). &#x60;locationId: null&#x60; clears the location. Ids that are not yours come back in &#x60;skipped&#x60;. At most 500 of each.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createInventoryMoveRequest : CreateInventoryMoveRequest =  // CreateInventoryMoveRequest | 
try {
    val result : CreateInventoryMoveResponse = apiInstance.createInventoryMove(createInventoryMoveRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryMove")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryMove")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryMoveRequest** | **CreateInventoryMoveRequest**|  |

### Return type

**CreateInventoryMoveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryStockCountApply"></a>
# **createInventoryStockCountApply**
> CreateInventoryStockCountApplyResponse createInventoryStockCountApply(id, createInventoryStockCountApplyRequest)

Apply a stock count as a recount.

Moves each counted item by counted minus expected and closes the count (&#x60;applied&#x60;). &#x60;summary&#x60; says how many items moved, units added and removed, and units marked lost. 404 for a count that is not yours; 409 &#x60;stock_count_closed&#x60; for one already applied or cancelled.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
val createInventoryStockCountApplyRequest : CreateInventoryStockCountApplyRequest =  // CreateInventoryStockCountApplyRequest | 
try {
    val result : CreateInventoryStockCountApplyResponse = apiInstance.createInventoryStockCountApply(id, createInventoryStockCountApplyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryStockCountApply")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryStockCountApply")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createInventoryStockCountApplyRequest** | **CreateInventoryStockCountApplyRequest**|  | [optional]

### Return type

**CreateInventoryStockCountApplyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryUnitIdentifier"></a>
# **createInventoryUnitIdentifier**
> CreateInventoryUnitIdentifierResponse createInventoryUnitIdentifier(id, createInventoryUnitIdentifierRequest)

Record a serial, IMEI, or licence key against an inventory item.

Creates the unit lazily if no &#x60;unitId&#x60; is given. Recording BEFORE the item sells is what makes the identifier usable as evidence on a return — one first recorded after a dispute opens is graded &#x60;weak&#x60; and says so.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
val createInventoryUnitIdentifierRequest : CreateInventoryUnitIdentifierRequest =  // CreateInventoryUnitIdentifierRequest | 
try {
    val result : CreateInventoryUnitIdentifierResponse = apiInstance.createInventoryUnitIdentifier(id, createInventoryUnitIdentifierRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryUnitIdentifier")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryUnitIdentifier")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createInventoryUnitIdentifierRequest** | **CreateInventoryUnitIdentifierRequest**|  |

### Return type

**CreateInventoryUnitIdentifierResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createInventoryUnitLookup"></a>
# **createInventoryUnitLookup**
> CreateInventoryUnitLookupResponse createInventoryUnitLookup(createInventoryUnitLookupRequest)

Find a unit by identifier, or by any scanned code.

\&quot;Have I ever seen this serial?\&quot; — for when something arrives back and nobody knows which order it belongs to. Scoped to the caller, so it can never be used to probe another seller&#39;s stock. Send { namespace, value } for one namespace, or { code } with whatever a scanner read: a product passport code or passport URL, else an identifier in any namespace; the code form answers with the unit&#39;s status, order, serial and passport code.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createInventoryUnitLookupRequest : CreateInventoryUnitLookupRequest =  // CreateInventoryUnitLookupRequest | 
try {
    val result : CreateInventoryUnitLookupResponse = apiInstance.createInventoryUnitLookup(createInventoryUnitLookupRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createInventoryUnitLookup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createInventoryUnitLookup")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryUnitLookupRequest** | **CreateInventoryUnitLookupRequest**|  |

### Return type

**CreateInventoryUnitLookupResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLocation"></a>
# **createLocation**
> LocationResponse createLocation(createLocationRequest)

Create an inventory location.

&#x60;code&#x60; is what is printed on the shelf (A-3), unique among its live siblings (409 &#x60;location_code_taken&#x60;). &#x60;parentId&#x60; nests it (null &#x3D; a root); &#x60;kind&#x60; defaults to one level below its parent (warehouse › zone › shelf › bin). &#x60;capacity&#x60; &#x3D; units it holds at most. Trees nest at most 6 deep.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createLocationRequest : CreateLocationRequest =  // CreateLocationRequest | 
try {
    val result : LocationResponse = apiInstance.createLocation(createLocationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createLocation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createLocation")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLocationRequest** | **CreateLocationRequest**|  |

### Return type

**LocationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createRestockOrder"></a>
# **createRestockOrder**
> CreateRestockOrderResponse createRestockOrder(createRestockOrderRequest)

Create a restock purchase order.

A supplier, &#x60;lines&#x60; (each an existing &#x60;inventoryItemId&#x60; or a &#x60;newItem&#x60; { title, sku }, with &#x60;qty&#x60; and &#x60;unitCostCents&#x60;), optional &#x60;shippingCents&#x60; (split over the lines by value into the landed cost), &#x60;reference&#x60;, &#x60;expectedAt&#x60; and &#x60;note&#x60;. &#x60;status: ordered&#x60; creates it already sent; default &#x60;draft&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val createRestockOrderRequest : CreateRestockOrderRequest =  // CreateRestockOrderRequest | 
try {
    val result : CreateRestockOrderResponse = apiInstance.createRestockOrder(createRestockOrderRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createRestockOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createRestockOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createRestockOrderRequest** | **CreateRestockOrderRequest**|  |

### Return type

**CreateRestockOrderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createRestockOrderPayWithFunding"></a>
# **createRestockOrderPayWithFunding**
> CreateRestockOrderPayWithFundingResponse createRestockOrderPayWithFunding(id, createRestockOrderPayWithFundingRequest)

Pay a restock purchase order with Crossly Funding.

Draws the order total on the Crossly Funding line at &#x60;acceptedAprBps&#x60; (the APR from POST /v1/funding/draws/quote; a rate that moved is a 409). A supplier with a Crossly account is paid through the spend controls as an approved supplier (the draw may wait for approval: see &#x60;draw.stage&#x60;); any other supplier needs &#x60;invoiceRef&#x60; or &#x60;invoiceUrl&#x60;. One draw per order (409 &#x60;restock_order_already_paid&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
val createRestockOrderPayWithFundingRequest : CreateRestockOrderPayWithFundingRequest =  // CreateRestockOrderPayWithFundingRequest | 
try {
    val result : CreateRestockOrderPayWithFundingResponse = apiInstance.createRestockOrderPayWithFunding(id, createRestockOrderPayWithFundingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createRestockOrderPayWithFunding")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createRestockOrderPayWithFunding")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createRestockOrderPayWithFundingRequest** | **CreateRestockOrderPayWithFundingRequest**|  |

### Return type

**CreateRestockOrderPayWithFundingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createRestockOrderReceive"></a>
# **createRestockOrderReceive**
> CreateRestockOrderReceiveResponse createRestockOrderReceive(id, createRestockOrderReceiveRequest)

Receive units of a restock purchase order into stock.

&#x60;lines: [{ lineId, qty }]&#x60;, never more than a line still has due (400 &#x60;restock_order_receive_invalid&#x60;). Units come into Available, a new-item line creates its item, each item&#39;s cost moves to the weighted average with the landed unit cost, and the receipt posts to Books as an Inventory purchases expense (&#x60;booksPosted&#x60;). The order is &#x60;received&#x60; once nothing is due.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
val createRestockOrderReceiveRequest : CreateRestockOrderReceiveRequest =  // CreateRestockOrderReceiveRequest | 
try {
    val result : CreateRestockOrderReceiveResponse = apiInstance.createRestockOrderReceive(id, createRestockOrderReceiveRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createRestockOrderReceive")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createRestockOrderReceive")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createRestockOrderReceiveRequest** | **CreateRestockOrderReceiveRequest**|  |

### Return type

**CreateRestockOrderReceiveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createSpatialPropertyDeedLease"></a>
# **createSpatialPropertyDeedLease**
> CreateSpatialPropertyDeedLeaseResponse createSpatialPropertyDeedLease(id)

Offer your plot for lease.

Body &#x60;{ rentWeeklyCents }&#x60; ($1-$5,000). The plot must be vacant and its maintenance current. Terms freeze when a tenant accepts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateSpatialPropertyDeedLeaseResponse = apiInstance.createSpatialPropertyDeedLease(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialPropertyDeedLease")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialPropertyDeedLease")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateSpatialPropertyDeedLeaseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialPropertyDeedList"></a>
# **createSpatialPropertyDeedList**
> CreateSpatialPropertyDeedListResponse createSpatialPropertyDeedList(id)

List your plot for resale.

Body &#x60;{ priceCents }&#x60; ($1-$100,000). The deed&#39;s maintenance must be current. A lease on it carries on with the buyer.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateSpatialPropertyDeedListResponse = apiInstance.createSpatialPropertyDeedList(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialPropertyDeedList")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialPropertyDeedList")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateSpatialPropertyDeedListResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialPropertyDeedMaintenance"></a>
# **createSpatialPropertyDeedMaintenance**
> CreateSpatialPropertyDeedMaintenanceResponse createSpatialPropertyDeedMaintenance(id)

Pay a plot&#39;s maintenance forward.

Body &#x60;{ weeks }&#x60; (1-12). Extends &#x60;paidThrough&#x60; from the later of now and the current date.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateSpatialPropertyDeedMaintenanceResponse = apiInstance.createSpatialPropertyDeedMaintenance(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialPropertyDeedMaintenance")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialPropertyDeedMaintenance")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateSpatialPropertyDeedMaintenanceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialPropertyLeaseAccept"></a>
# **createSpatialPropertyLeaseAccept**
> CreateWorldMarketPlotRentResponse createSpatialPropertyLeaseAccept(id)

Take a plot on lease.

Pays the first week to the owner from your EARNED CBX and moves your (public) shop onto the plot.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateWorldMarketPlotRentResponse = apiInstance.createSpatialPropertyLeaseAccept(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialPropertyLeaseAccept")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialPropertyLeaseAccept")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateWorldMarketPlotRentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialPropertyLeaseEnd"></a>
# **createSpatialPropertyLeaseEnd**
> CreateSpatialPropertyLeaseEndResponse createSpatialPropertyLeaseEnd(id)

End a lease (owner or tenant).

The tenant&#39;s showroom leaves the plot.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateSpatialPropertyLeaseEndResponse = apiInstance.createSpatialPropertyLeaseEnd(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialPropertyLeaseEnd")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialPropertyLeaseEnd")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateSpatialPropertyLeaseEndResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialPropertyLeaseRent"></a>
# **createSpatialPropertyLeaseRent**
> CreateSpatialPropertyLeaseRentResponse createSpatialPropertyLeaseRent(id)

Pay rent forward.

Body &#x60;{ weeks }&#x60; (1-12). While the owner&#39;s deed is delinquent rent is WAIVED (&#x60;waived: true&#x60;), never collected.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateSpatialPropertyLeaseRentResponse = apiInstance.createSpatialPropertyLeaseRent(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialPropertyLeaseRent")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialPropertyLeaseRent")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateSpatialPropertyLeaseRentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialPropertyListingBuy"></a>
# **createSpatialPropertyListingBuy**
> CreateSpatialPropertyListingBuyResponse createSpatialPropertyListingBuy(id)

Buy a plot on the resale market, in CBX.

Pays the asking price from your EARNED CBX to the seller (Crossly takes the 2% skim). The deed, its maintenance clock and any lease pass to you; your shop moves onto the plot if it is vacant. 409 if it has just sold.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateSpatialPropertyListingBuyResponse = apiInstance.createSpatialPropertyListingBuy(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialPropertyListingBuy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialPropertyListingBuy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateSpatialPropertyListingBuyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialPropertyListingCancel"></a>
# **createSpatialPropertyListingCancel**
> DeleteWorldJobShiftResponse createSpatialPropertyListingCancel(id)

Take your plot off the market.

Only a listing nobody is buying right now.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteWorldJobShiftResponse = apiInstance.createSpatialPropertyListingCancel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialPropertyListingCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialPropertyListingCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteWorldJobShiftResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialShopStaffPay"></a>
# **createSpatialShopStaffPay**
> CreateSpatialShopStaffPayResponse createSpatialShopStaffPay(grantId)

Pay a staff member&#39;s wage forward.

Body &#x60;{ weeks }&#x60; (1-4). Paid from your EARNED CBX to theirs. 403 while paying staff is not open.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val grantId : kotlin.String = grantId_example // kotlin.String | 
try {
    val result : CreateSpatialShopStaffPayResponse = apiInstance.createSpatialShopStaffPay(grantId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialShopStaffPay")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialShopStaffPay")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **grantId** | **kotlin.String**|  |

### Return type

**CreateSpatialShopStaffPayResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialStreetClaim"></a>
# **createSpatialStreetClaim**
> CreateSpatialStreetClaimResponse createSpatialStreetClaim(slug)

Put your shop on a street.

Seats your shop on the lowest vacant plot of an OPEN street and returns its &#x60;index&#x60; and &#x60;address&#x60;; calling it again returns the plot you already have. Your shop must be public (400 otherwise). A street that takes shops by application or invitation answers 400; a full street you do not own answers 409. Main Street grows instead of filling.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val slug : kotlin.String = slug_example // kotlin.String | 
try {
    val result : CreateSpatialStreetClaimResponse = apiInstance.createSpatialStreetClaim(slug)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialStreetClaim")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialStreetClaim")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **kotlin.String**|  |

### Return type

**CreateSpatialStreetClaimResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialStreetOwnedUpkeep"></a>
# **createSpatialStreetOwnedUpkeep**
> CreateSpatialStreetOwnedUpkeepResponse createSpatialStreetOwnedUpkeep(id)

Pay a street&#39;s upkeep forward.

Body &#x60;{ weeks }&#x60; (1-12). Extends &#x60;paidThrough&#x60; from the later of now and the current date.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateSpatialStreetOwnedUpkeepResponse = apiInstance.createSpatialStreetOwnedUpkeep(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialStreetOwnedUpkeep")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialStreetOwnedUpkeep")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateSpatialStreetOwnedUpkeepResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialStreetPlotBuy"></a>
# **createSpatialStreetPlotBuy**
> CreateSpatialStreetPlotBuyResponse createSpatialStreetPlotBuy(slug, number)

Buy a vacant plot from Crossly, in CBX.

Pays the quoted price from your EARNED CBX at spot and moves your shop onto the plot. Includes the first weeks of maintenance. 409 if the plot is taken or was just bought; 403 while property is not open.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val slug : kotlin.String = slug_example // kotlin.String | 
val number : kotlin.String = number_example // kotlin.String | 
try {
    val result : CreateSpatialStreetPlotBuyResponse = apiInstance.createSpatialStreetPlotBuy(slug, number)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialStreetPlotBuy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialStreetPlotBuy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **kotlin.String**|  |
 **number** | **kotlin.String**|  |

### Return type

**CreateSpatialStreetPlotBuyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialStreetRequest"></a>
# **createSpatialStreetRequest**
> SpatialStreetResponse createSpatialStreetRequest()

Ask to found a street.

Body &#x60;{ name, slug?, admission? }&#x60;. Free: the name (3-32 letters, numbers, spaces and &#39; &amp; . -) and its web address (derived from the name when omitted) are held for Crossly&#39;s review. Crossly&#39;s own streets and room addresses are never available. You need a public shop, and hold one street at most. 409 when the address is taken or you already hold one.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : SpatialStreetResponse = apiInstance.createSpatialStreetRequest()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialStreetRequest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialStreetRequest")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**SpatialStreetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createSpatialStreetRequestFound"></a>
# **createSpatialStreetRequestFound**
> SpatialStreetResponse createSpatialStreetRequestFound(id)

Found an approved street, in CBX.

Pays the founding premium from your EARNED CBX at spot and opens the street: its plots exist, the first weeks of upkeep are included, and your shop stands on it. 403 \&quot;CBX opens at mint\&quot; until the token is live; 409 before approval.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : SpatialStreetResponse = apiInstance.createSpatialStreetRequestFound(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#createSpatialStreetRequestFound")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#createSpatialStreetRequestFound")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**SpatialStreetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteInventory"></a>
# **deleteInventory**
> OkResponse deleteInventory(id)

Soft-archive an inventory item.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteInventory(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#deleteInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#deleteInventory")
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

<a name="deleteLocation"></a>
# **deleteLocation**
> LocationResponse deleteLocation(id)

Archive an inventory location.

Hides it from pickers; its history stays. 409 &#x60;location_not_empty&#x60; while items, units or live child locations are in it: move them first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : LocationResponse = apiInstance.deleteLocation(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#deleteLocation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#deleteLocation")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**LocationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteRestockOrder"></a>
# **deleteRestockOrder**
> DeleteWorldOutfitResponse deleteRestockOrder(id)

Delete a draft restock purchase order.

A sent order is closed instead (409 &#x60;restock_order_locked&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : DeleteWorldOutfitResponse = apiInstance.deleteRestockOrder(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#deleteRestockOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#deleteRestockOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**DeleteWorldOutfitResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteSpatialStreetPlot"></a>
# **deleteSpatialStreetPlot**
> CreateWorldCrewLeaveResponse deleteSpatialStreetPlot(slug)

Take your shop off a street.

The plot goes vacant and its address may be taken by another shop. &#x60;left: false&#x60; when your shop was not on it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val slug : kotlin.String = slug_example // kotlin.String | 
try {
    val result : CreateWorldCrewLeaveResponse = apiInstance.deleteSpatialStreetPlot(slug)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#deleteSpatialStreetPlot")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#deleteSpatialStreetPlot")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **kotlin.String**|  |

### Return type

**CreateWorldCrewLeaveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getGameEventSummary"></a>
# **getGameEventSummary**
> GetGameEventSummaryResponse getGameEventSummary(eventId)

The results of one of your metaverse events (a Branding event of type scavenger_hunt or pack_break): for a hunt -- status, place, coins and clues, players, finishers, winners (place, masked name, when) and the rewards paid or failed per kind; for a pack break -- status, whether it is live on the stage, spots, spots sold and hits revealed. 404 for an event that is not a World event of yours.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val eventId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetGameEventSummaryResponse = apiInstance.getGameEventSummary(eventId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getGameEventSummary")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getGameEventSummary")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **eventId** | **java.util.UUID**|  |

### Return type

**GetGameEventSummaryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getGameHuntBuild"></a>
# **getGameHuntBuild**
> GetGameHuntBuildResponse getGameHuntBuild(id)

One of your scavenger hunts as the in-world builder sees it: place, rules (days, time limit, hints, winners, ordered), rewards, the build document (coins and clue signs with positions), what still blocks publishing, and buildLink -- the Worlds app link that opens the builder. Read-only: coins are placed in the World.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetGameHuntBuildResponse = apiInstance.getGameHuntBuild(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getGameHuntBuild")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getGameHuntBuild")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetGameHuntBuildResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getGameLeaderboard"></a>
# **getGameLeaderboard**
> GetGameLeaderboardResponse getGameLeaderboard()

Game leaderboards: for each of Price Guess (wins, then points), scavenger hunts (finished) and speed trades (won), the top ten this week (Monday 00:00 UTC on) under week and of all time under all -- rank, name, named, value and, for Price Guess, score. A name appears only for somebody who chose to be seen by name in Crossly World; everyone else is \&quot;A player\&quot; in their place.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetGameLeaderboardResponse = apiInstance.getGameLeaderboard()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getGameLeaderboard")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getGameLeaderboard")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetGameLeaderboardResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getHome"></a>
# **getHome**
> GetHomeResponse getHome(slug)

A home by its address, as you may see it: open homes to anybody, friends-only homes to mutual follows, locked homes to their owner. 404 when you may not enter.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val slug : kotlin.String = slug_example // kotlin.String | 
try {
    val result : GetHomeResponse = apiInstance.getHome(slug)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getHome")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getHome")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **kotlin.String**|  |

### Return type

**GetHomeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getHomeMine"></a>
# **getHomeMine**
> GetHomeResponse getHomeMine()

Your Crossly World home: its address, privacy (open / friends / locked), theme, the room, the layout (each piece with what it shows -- things you no longer own are left out at read time) and the guestbook. Made on first read.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetHomeResponse = apiInstance.getHomeMine()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getHomeMine")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getHomeMine")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetHomeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventory"></a>
# **getInventory**
> GetInventoryResponse getInventory(id)

Get one inventory item with platform listings.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetInventoryResponse = apiInstance.getInventory(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetInventoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventoryAging"></a>
# **getInventoryAging**
> GetInventoryAgingResponse getInventoryAging()

Unsold stock by days since first listed (unlisted, 0-7, 7-30, 30-90, 90+), each bucket with items, units, known cost (items without a cost counted separately) and listed value.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetInventoryAgingResponse = apiInstance.getInventoryAging()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryAging")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryAging")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetInventoryAgingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventoryCatalogMatch"></a>
# **getInventoryCatalogMatch**
> GetInventoryCatalogMatchResponse getInventoryCatalogMatch(id)

One inventory item&#39;s catalog binding (if confirmed) and its pending match suggestions.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetInventoryCatalogMatchResponse = apiInstance.getInventoryCatalogMatch(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryCatalogMatch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryCatalogMatch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetInventoryCatalogMatchResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventoryFacet"></a>
# **getInventoryFacet**
> GetListingFacetResponse getInventoryFacet()

Distinct brands + categories across this user&#39;s inventory.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetListingFacetResponse = apiInstance.getInventoryFacet()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryFacet")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryFacet")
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

<a name="getInventoryKit"></a>
# **getInventoryKit**
> GetInventoryKitResponse getInventoryKit(id)

Get an inventory kit&#39;s contents.

A kit is an inventory item made of other items (a card lot, a gift set, a multi-pack). &#x60;isKit&#x60; says whether this item is one; &#x60;components&#x60; lists each item with its &#x60;qty&#x60; per kit, its &#x60;available&#x60; stock, the &#x60;kitsPossible&#x60; it alone allows and whether it is the &#x60;limiting&#x60; one. &#x60;available&#x60; is the number of complete kits the components make: what every marketplace the kit is listed on advertises. A plain item returns &#x60;isKit: false&#x60; and no components. 404 when the item is not yours.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetInventoryKitResponse = apiInstance.getInventoryKit(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryKit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryKit")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetInventoryKitResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventoryLabel"></a>
# **getInventoryLabel**
> GetInventoryLabelResponse getInventoryLabel()

List every distinct label across this user&#39;s inventory.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetInventoryLabelResponse = apiInstance.getInventoryLabel()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryLabel")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetInventoryLabelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventoryLabelPrintSetting"></a>
# **getInventoryLabelPrintSetting**
> GetInventoryLabelPrintSettingResponse getInventoryLabelPrintSetting()

The store&#39;s default label template and fields, and every template.

What Print labels starts with when a print names no template or fields. Templates: &#x60;sku_qr_2x1&#x60; (2 × 1 in roll, QR + text), &#x60;sku_barcode_2x1&#x60; (2 × 1 in roll, Code 128 of the SKU), &#x60;bin_4x6&#x60; (4 × 6 in: code large, QR, barcode), &#x60;avery_5160&#x60; (Letter sheet of 30). Fields: &#x60;title&#x60;, &#x60;sku&#x60;, &#x60;price&#x60;, &#x60;location&#x60;, &#x60;size&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetInventoryLabelPrintSettingResponse = apiInstance.getInventoryLabelPrintSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryLabelPrintSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryLabelPrintSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetInventoryLabelPrintSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventoryLabelStat"></a>
# **getInventoryLabelStat**
> GetInventoryLabelStatResponse getInventoryLabelStat()

List distinct labels with usage counts + colors.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetInventoryLabelStatResponse = apiInstance.getInventoryLabelStat()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryLabelStat")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryLabelStat")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetInventoryLabelStatResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventorySellThrough"></a>
# **getInventorySellThrough**
> GetInventorySellThroughResponse getInventorySellThrough(start, end)

Cohort sell-through: of the items first listed in the window (default 30-60 days ago), the share sold within 30 days of listing, with n, immature items left out, and the change vs the previous window in percentage points (pp).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val start : kotlin.String = start_example // kotlin.String | 
val end : kotlin.String = end_example // kotlin.String | 
try {
    val result : GetInventorySellThroughResponse = apiInstance.getInventorySellThrough(start, end)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventorySellThrough")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventorySellThrough")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start** | **kotlin.String**|  | [optional]
 **end** | **kotlin.String**|  | [optional]

### Return type

**GetInventorySellThroughResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventorySkuExist"></a>
# **getInventorySkuExist**
> GetListingSkuExistResponse getInventorySkuExist(sku)

Check whether a SKU is already in use on this user&#39;s inventory.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val sku : kotlin.String = sku_example // kotlin.String | 
try {
    val result : GetListingSkuExistResponse = apiInstance.getInventorySkuExist(sku)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventorySkuExist")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventorySkuExist")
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

<a name="getInventoryStale"></a>
# **getInventoryStale**
> GetInventoryStaleResponse getInventoryStale(days, page, pageSize)

Stale listings: active listings live at least &#x60;days&#x60; (60, 90 default, or 180) since they first went live, oldest first, each with days listed, likes and known shelf cost in cents (null when unknown); the page carries the cost tied up in the whole set and how many have no known cost.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val days : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val pageSize : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : GetInventoryStaleResponse = apiInstance.getInventoryStale(days, page, pageSize)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryStale")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryStale")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **days** | **java.math.BigDecimal**|  | [optional]
 **page** | **java.math.BigDecimal**|  | [optional]
 **pageSize** | **java.math.BigDecimal**|  | [optional]

### Return type

**GetInventoryStaleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventoryStockCount"></a>
# **getInventoryStockCount**
> GetInventoryStockCountResponse getInventoryStockCount(id)

Get a stock count with its lines.

One line per item (&#x60;unitId&#x60; null) with &#x60;expectedQty&#x60; (units the books expected in the scope when the count opened) and &#x60;countedQty&#x60;, plus one line per identified unit (&#x60;unitId&#x60; set, expected 1). &#x60;unexpected&#x60; lines were scanned here but are outside the scope: reported, never applied.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetInventoryStockCountResponse = apiInstance.getInventoryStockCount(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryStockCount")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryStockCount")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetInventoryStockCountResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventoryStockCountVariance"></a>
# **getInventoryStockCountVariance**
> GetInventoryStockCountVarianceResponse getInventoryStockCountVariance(id)

Get what a stock count found against the books.

Item lines worst first with &#x60;variance&#x60; (counted minus expected) and &#x60;kind&#x60;: missing, short, over, unexpected, uncounted or match; &#x60;missingUnits&#x60; lists identified units expected and not scanned; &#x60;totals&#x60; sums them. Applying the count moves each item by its variance.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetInventoryStockCountVarianceResponse = apiInstance.getInventoryStockCountVariance(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryStockCountVariance")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryStockCountVariance")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetInventoryStockCountVarianceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getInventoryValueHistory"></a>
# **getInventoryValueHistory**
> GetInventoryValueHistoryResponse getInventoryValueHistory(days)

Cost and listed value of unsold stock over time, oldest first (one point per nightly snapshot).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val days : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : GetInventoryValueHistoryResponse = apiInstance.getInventoryValueHistory(days)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getInventoryValueHistory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getInventoryValueHistory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **days** | **java.math.BigDecimal**|  | [optional]

### Return type

**GetInventoryValueHistoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getLocationContent"></a>
# **getLocationContent**
> GetLocationContentResponse getLocationContent(id)

Get what is stored in one inventory location.

The location, its &#x60;path&#x60; of codes from the root, its live &#x60;children&#x60;, the &#x60;items&#x60; whose location it is (with &#x60;quantity&#x60; and how many of their identified units sit elsewhere), the identified &#x60;units&#x60; placed there whose item lives elsewhere, and &#x60;fill&#x60; (used of capacity, null without a capacity). 404 for a location that is not yours.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetLocationContentResponse = apiInstance.getLocationContent(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getLocationContent")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getLocationContent")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetLocationContentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getMainStage"></a>
# **getMainStage**
> GetMainStageResponse getMainStage()

The Crossly World Main Stage right now: the live show (title, kind, host lineup), the stream on its big screen while a lineup host is on air, how many people are there (it holds 64 per copy and opens copies as it fills) and what is on next.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetMainStageResponse = apiInstance.getMainStage()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getMainStage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getMainStage")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetMainStageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPetMine"></a>
# **getPetMine**
> GetPetMineResponse getPetMine()

Your Crossly World pets: every kind (cat, dog, slab bot) with whether you own it, when it was earned and the ways to earn it (a quest or a reputation level -- pets are never sold), plus the pet walking beside you and the one greeting visitors at your shop door.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetPetMineResponse = apiInstance.getPetMine()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getPetMine")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getPetMine")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetPetMineResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getReputation"></a>
# **getReputation**
> GetReputationResponse getReputation(profile)

Somebody&#39;s public reputation levels by their storefront handle: the level on each track and their nameplate badge. 404 for an unknown handle.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val profile : kotlin.String = profile_example // kotlin.String | 
try {
    val result : GetReputationResponse = apiInstance.getReputation(profile)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getReputation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getReputation")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile** | **kotlin.String**|  |

### Return type

**GetReputationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getReputationMine"></a>
# **getReputationMine**
> GetReputationMineResponse getReputationMine()

Your Crossly World reputation: four tracks (trader, collector, seller, host) with points, level, what each level has unlocked and the next unlock, and how the points were earned (recency-weighted; a lost dispute or a failed authentication costs points). Earned from real activity only; nothing buys a level.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetReputationMineResponse = apiInstance.getReputationMine()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getReputationMine")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getReputationMine")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetReputationMineResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getRestockOrder"></a>
# **getRestockOrder**
> GetRestockOrderResponse getRestockOrder(id)

Get a restock purchase order with its lines and receipts.

Each line is an existing item (&#x60;inventoryItemId&#x60;) or a new one (&#x60;newItem&#x60;, created on its first receipt), with &#x60;qty&#x60;, &#x60;unitCostCents&#x60;, &#x60;receivedQty&#x60;, its share of the shipping and &#x60;landedUnitCostCents&#x60;, the cost each unit is received at. &#x60;receipts&#x60; lists what came in, newest first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetRestockOrderResponse = apiInstance.getRestockOrder(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getRestockOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getRestockOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetRestockOrderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialAddress"></a>
# **getSpatialAddress**
> GetSpatialAddressResponse getSpatialAddress(street, number)

The shop at an address.

Resolves &#x60;&lt;street&gt;/&lt;number&gt;&#x60; to the shop&#39;s &#x60;publicSlug&#x60; and &#x60;name&#x60;. 404 when the plot is vacant or its shop is not public.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val street : kotlin.String = street_example // kotlin.String | 
val number : kotlin.String = number_example // kotlin.String | 
try {
    val result : GetSpatialAddressResponse = apiInstance.getSpatialAddress(street, number)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialAddress")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialAddress")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **street** | **kotlin.String**|  |
 **number** | **kotlin.String**|  |

### Return type

**GetSpatialAddressResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialAuctionPublic"></a>
# **getSpatialAuctionPublic**
> GetSpatialAuctionPublicResponse getSpatialAuctionPublic(slug)

A shared saleroom, opened by its public share handle.

The bridge between the public room directory and this auction surface: /api/v1/spatial/public hands out SLUGS, while everything else here is keyed by scene id, and the two are deliberately not interchangeable. Resolves &#x60;public&#x60; rooms ONLY — an &#x60;unlisted&#x60; room is a bearer link, and crowd-shaped features stay off in those — so a slug that works on /api/v1/spatial/public/{slug} may still answer 404 here. The reply carries the &#x60;sceneId&#x60; you then pass to the room state, lots and bid endpoints. Same reading rules as the room state: amounts in CENTS, &#x60;minimumNextBidCents&#x60; rather than your own arithmetic, no reserve amount.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val slug : kotlin.String = slug_example // kotlin.String | 
try {
    val result : GetSpatialAuctionPublicResponse = apiInstance.getSpatialAuctionPublic(slug)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialAuctionPublic")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialAuctionPublic")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **kotlin.String**|  |

### Return type

**GetSpatialAuctionPublicResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialAuctionRoom"></a>
# **getSpatialAuctionRoom**
> GetSpatialAuctionRoomResponse getSpatialAuctionRoom(sceneId)

What the rostrum says in this room, right now.

Serves whoever may ENTER the room, not only its owner — a saleroom restricted to the host would leave every visitor polling a 404 while standing in it. &#x60;hosting: false&#x60; with a null &#x60;auction&#x60; is a described empty answer, not an error. READ &#x60;currentLot.minimumNextBidCents&#x60;, never &#x60;currentBidCents + bidIncrementCents&#x60;: the first bid on a lot is floored at the START price rather than start + step, so deriving it locally raises the entry price on any lot with a real increment. All amounts are CENTS. &#x60;reserveMet&#x60; says whether the seller&#39;s floor has been cleared; the floor ITSELF is never published, because a crowd that can read it bids to it and stops. &#x60;serverTime&#x60; is this server&#39;s clock, handed over so you can age the session without trusting your own — there is no per-lot deadline to report, because a lot closes when a human drops the hammer and not when a timer expires. A room you may not enter answers 404, the same as one that does not exist.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val sceneId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetSpatialAuctionRoomResponse = apiInstance.getSpatialAuctionRoom(sceneId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialAuctionRoom")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialAuctionRoom")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sceneId** | **java.util.UUID**|  |

### Return type

**GetSpatialAuctionRoomResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialEmote"></a>
# **getSpatialEmote**
> GetSpatialEmoteResponse getSpatialEmote()

Your Crossly World emotes: every emote pack (unlocked or not, with the quest that unlocks it), your 8-slot emote wheel as stored and as it shows (labels, locks, ready dots), and the moments earned and not yet played.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetSpatialEmoteResponse = apiInstance.getSpatialEmote()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialEmote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialEmote")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetSpatialEmoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialEmployeeConfig"></a>
# **getSpatialEmployeeConfig**
> GetSpatialEmployeeConfigResponse getSpatialEmployeeConfig(sceneId)

How the shop employee in one of your rooms is configured.

Owner-only, and 404 for a room this account does not own — the same answer a room that does not exist gives, so this cannot be used to discover scene ids. &#x60;config: null&#x60; means the room has never had an employee configured, which is different from one that exists and is switched off (&#x60;enabled: false&#x60;). THE SIGNING SECRET IS NEVER RETURNED, here or anywhere else. It is encrypted at rest and handed back in plaintext exactly once, in the response to the PUT that minted it; &#x60;hasAgentSecret&#x60; is the only thing any read path will say about it, and re-reading it is impossible by construction rather than by omission. &#x60;suspendedAt&#x60; non-null means the employee is off the floor because a charge was refused — &#x60;suspendedReason&#x60; says which — and saving the config again clears it. &#x60;brainKind&#x60; is idle (stands there), rules (the list in &#x60;rules&#x60;, evaluated in order, first match wins) or agent (your own endpoint decides).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val sceneId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetSpatialEmployeeConfigResponse = apiInstance.getSpatialEmployeeConfig(sceneId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialEmployeeConfig")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialEmployeeConfig")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sceneId** | **java.util.UUID**|  |

### Return type

**GetSpatialEmployeeConfigResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialParty"></a>
# **getSpatialParty**
> GetSpatialPartyResponse getSpatialParty()

Your Crossly World party: party is null when you are in none, else its id, leader and up to 8 members (each with the place and copy they are in right now, or null), plus the invites it has out. invites lists the invites waiting for you.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetSpatialPartyResponse = apiInstance.getSpatialParty()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialParty")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialParty")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetSpatialPartyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialProperty"></a>
# **getSpatialProperty**
> GetSpatialPropertyResponse getSpatialProperty()

Your plots and tenancies.

Each deed with its address, price, weekly maintenance, &#x60;paidThrough&#x60;, &#x60;status&#x60; (active, grace, delinquent — a delinquent owner cannot collect rent; past three weeks late a deed is foreclosed) and any lease; plus the leases you rent as a tenant.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetSpatialPropertyResponse = apiInstance.getSpatialProperty()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialProperty")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialProperty")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetSpatialPropertyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialPublic"></a>
# **getSpatialPublic**
> GetSpatialPublicResponse getSpatialPublic(slug)

A shared room, as a visitor sees it.

The room behind a share link: container geometry in METRES matching the real physical object, the solved arrangement, and one row per object on the shelves. REDACTED relative to the owner&#39;s view — no cost, no storage location, no listing status — so do not expect the fields /v1/spatial/scenes/{id} returns. Each placement carries &#x60;pinned&#x60;: true means a HUMAN put it there and it will not move; false means a layout SOLVER chose, and it may choose differently once the stock changes, so an unpinned placement is never a statement about where something physically is. &#x60;solved.overflow&#x60; lists what did not fit — a non-empty array means the room is INCOMPLETE and &#x60;stats.itemCount&#x60; exceeds what is on screen. Resolves rooms shared as &#x60;unlisted&#x60; as well as &#x60;public&#x60;: holding the link is the permission.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val slug : kotlin.String = slug_example // kotlin.String | 
try {
    val result : GetSpatialPublicResponse = apiInstance.getSpatialPublic(slug)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialPublic")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialPublic")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **kotlin.String**|  |

### Return type

**GetSpatialPublicResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialScene"></a>
# **getSpatialScene**
> GetSpatialSceneResponse getSpatialScene(id)

A solved room: every item, where it sits, and why.

Returns the space profile (container geometry in METRES, matching the real physical object), the solved placements, and the items. Placements carry a &#x60;pinned&#x60; flag: true means a human put it there and the layout solver will not move it; false means the solver chose, and it may choose differently once the stock changes. &#x60;overflow&#x60; lists anything that did not fit — it is reported, never silently dropped.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetSpatialSceneResponse = apiInstance.getSpatialScene(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialScene")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialScene")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetSpatialSceneResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialSceneWarehouse"></a>
# **getSpatialSceneWarehouse**
> GetSpatialSceneWarehouseResponse getSpatialSceneWarehouse(id)

A warehouse room: your racks, where they stand, and what is on each.

For a room of kind &#x60;warehouse&#x60;. Racks are your own storage units (pallet racks, shelving, garment rails, floor totes) with their location &#x60;code&#x60; (the one written to each item&#39;s storage location when stock is placed), a floor position in METRES, and &#x60;capacity&#x60; / &#x60;stocked&#x60; / &#x60;fill&#x60;. &#x60;positioned: false&#x60; means you never stood the rack anywhere and it was laid out for you. Each rack lists the items on it with the full code of the level or bin they sit in. A non-warehouse room is a 400.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetSpatialSceneWarehouseResponse = apiInstance.getSpatialSceneWarehouse(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialSceneWarehouse")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialSceneWarehouse")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetSpatialSceneWarehouseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialShopStaff"></a>
# **getSpatialShopStaff**
> GetSpatialShopStaffResponse getSpatialShopStaff()

Your shop&#39;s staff and their wages.

Staff are people holding a &#x60;staff&#x60; grant on your shop (invite them through the room-sharing flow). They may arrange the shop and move its stock, nothing else. &#x60;wageWeeklyCents&#x60; is paid by you in CBX; &#x60;pending&#x60; is an invite not yet accepted.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetSpatialShopStaffResponse = apiInstance.getSpatialShopStaff()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialShopStaff")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialShopStaff")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetSpatialShopStaffResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialStreet"></a>
# **getSpatialStreet**
> GetSpatialStreetResponse getSpatialStreet(slug)

A street: every plot and the shop open on each.

Plots in order from the entrance. Each has its &#x60;index&#x60; (0-based), house &#x60;number&#x60; (1-based), &#x60;address&#x60; (&#x60;&lt;street&gt;/&lt;number&gt;&#x60;, stable for as long as the shop stands there) and &#x60;label&#x60; (\&quot;12 Main Street\&quot;). &#x60;shop&#x60; is the open shop&#39;s directory entry, or null for a vacant plot; &#x60;shuttered: true&#x60; is a plot whose shop is not public right now — it keeps its address. &#x60;reserved&#x60; plots are newcomer plots: occupiable, never sold or leased. Each open shop&#39;s plot carries &#x60;life&#x60;: &#x60;soldToday&#x60; (the seller&#39;s sales today, America/New_York) and &#x60;window&#x60; (up to three live listings: listingId, slug, title, priceCents, imageUrl). The street carries &#x60;life.billboards&#x60; (promoted listings, paid per sale, then Crossly house ads) and &#x60;life.buskers&#x60; (shop owners on it who are live now).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val slug : kotlin.String = slug_example // kotlin.String | 
try {
    val result : GetSpatialStreetResponse = apiInstance.getSpatialStreet(slug)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialStreet")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialStreet")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **kotlin.String**|  |

### Return type

**GetSpatialStreetResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialStreetFounding"></a>
# **getSpatialStreetFounding**
> GetSpatialStreetFoundingResponse getSpatialStreetFounding()

What founding a street costs.

The founding premium &#x60;priceCents&#x60; (paid in CBX at spot, from EARNED balance), weekly upkeep &#x60;maintenanceWeeklyCents&#x60;, &#x60;includedWeeks&#x60; of upkeep included, &#x60;plots&#x60; on a founded street, &#x60;maxPerOwner&#x60;, the &#x60;admissions&#x60; an owner may pick (open | apply | invite), &#x60;cbx&#x60; {open, reason} -- closed until mint -- and, for the token owner, &#x60;refusal&#x60;: why they cannot ask yet (no public shop, already holding a street), or null.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetSpatialStreetFoundingResponse = apiInstance.getSpatialStreetFounding()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialStreetFounding")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialStreetFounding")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetSpatialStreetFoundingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSpatialStreetPlotQuote"></a>
# **getSpatialStreetPlotQuote**
> GetSpatialStreetPlotQuoteResponse getSpatialStreetPlotQuote(slug, number)

What a plot costs.

Price in CENTS (paid in CBX at spot), weekly maintenance in cents, weeks included with a purchase, and whether it can be bought now. Newcomer plots (1-2) are never sold.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val slug : kotlin.String = slug_example // kotlin.String | 
val number : kotlin.String = number_example // kotlin.String | 
try {
    val result : GetSpatialStreetPlotQuoteResponse = apiInstance.getSpatialStreetPlotQuote(slug, number)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getSpatialStreetPlotQuote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getSpatialStreetPlotQuote")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **kotlin.String**|  |
 **number** | **kotlin.String**|  |

### Return type

**GetSpatialStreetPlotQuoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWorldPulse"></a>
# **getWorldPulse**
> GetWorldPulseResponse getWorldPulse()

Crossly World&#39;s pulse, aggregated with no people in it: the public world shops that made a sale today (slugs only -- never counts, amounts or buyers), the times the world&#39;s shops passed each sales milestone today (each fires a fireworks show), and what Crossly Cares took in this month against the Commons fountain&#39;s mark.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetWorldPulseResponse = apiInstance.getWorldPulse()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getWorldPulse")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getWorldPulse")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetWorldPulseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWorldRoomFunnel"></a>
# **getWorldRoomFunnel**
> GetWorldRoomFunnelResponse getWorldRoomFunnel(sceneId, days)

Your room&#39;s funnel over the last &#x60;days&#x60; (1-35, default 30): visitors (people, once a day), looks, items opened, checkouts started from the room, paid sales and revenueCents. Sales count only lines the room itself put in a cart.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val sceneId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val days : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : GetWorldRoomFunnelResponse = apiInstance.getWorldRoomFunnel(sceneId, days)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getWorldRoomFunnel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getWorldRoomFunnel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sceneId** | **java.util.UUID**|  |
 **days** | **kotlin.Int**|  | [optional]

### Return type

**GetWorldRoomFunnelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWorldShelf"></a>
# **getWorldShelf**
> GetWorldShelfResponse getWorldShelf(listingSlug)

Where a Crossly listing sits on a shelf in a public room right now (roomSlug, roomName, itemId), or data:null when it is in no room.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val listingSlug : kotlin.String = listingSlug_example // kotlin.String | 
try {
    val result : GetWorldShelfResponse = apiInstance.getWorldShelf(listingSlug)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getWorldShelf")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getWorldShelf")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **listingSlug** | **kotlin.String**|  |

### Return type

**GetWorldShelfResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWorldSkusCheapest"></a>
# **getWorldSkusCheapest**
> GetWorldSkusCheapestResponse getWorldSkusCheapest(skuId)

The cheapest copy of a catalogue piece for sale on Crossly now, matched by the catalogue id (listingSlug, priceCents, and the room and item when it stands on a shelf), or data:null.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val skuId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetWorldSkusCheapestResponse = apiInstance.getWorldSkusCheapest(skuId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#getWorldSkusCheapest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#getWorldSkusCheapest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **skuId** | **java.util.UUID**|  |

### Return type

**GetWorldSkusCheapestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listCatalogMatches"></a>
# **listCatalogMatches**
> ListCatalogMatchesResponse listCatalogMatches(limit, before)

Pending catalog-match suggestions: inventory items that look like a catalog product, awaiting your confirm.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val limit : kotlin.Int = 56 // kotlin.Int | 
val before : java.time.OffsetDateTime = 2013-10-20T19:20:30+01:00 // java.time.OffsetDateTime | Keyset cursor: createdAt of the last row seen.
try {
    val result : ListCatalogMatchesResponse = apiInstance.listCatalogMatches(limit, before)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listCatalogMatches")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listCatalogMatches")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **kotlin.Int**|  | [optional]
 **before** | **java.time.OffsetDateTime**| Keyset cursor: createdAt of the last row seen. | [optional]

### Return type

**ListCatalogMatchesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listFestivals"></a>
# **listFestivals**
> ListFestivalsResponse listFestivals()

Live and upcoming Crossly World festivals, soonest first: a weekend when every street wears one decor and the festival quest line (limited pins) counts. meta.live is the festival on now, if any.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListFestivalsResponse = apiInstance.listFestivals()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listFestivals")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listFestivals")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListFestivalsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listGameBreakUpcoming"></a>
# **listGameBreakUpcoming**
> ListGameBreakUpcomingResponse listGameBreakUpcoming()

Pack breaks staged on shop stages in Crossly World, live first then soonest: the break, its shop, start time, spots (taken or not, buyer masked), hits revealed so far, and buyUrl -- the break&#39;s page on crossly.net, the only place a spot is bought (null once every spot has sold).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListGameBreakUpcomingResponse = apiInstance.listGameBreakUpcoming()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listGameBreakUpcoming")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listGameBreakUpcoming")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListGameBreakUpcomingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listGameHuntMine"></a>
# **listGameHuntMine**
> ListGameHuntMineResponse listGameHuntMine()

Your scavenger hunts (spec WD6: made from Branding events, built in Crossly World), newest first: title, place slug, the event it belongs to (eventId), your discount code if it rewards one, whether it is a draft (not yet built and published), live or ended, its coins, and how many people finished.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListGameHuntMineResponse = apiInstance.listGameHuntMine()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listGameHuntMine")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listGameHuntMine")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListGameHuntMineResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listGameHunts"></a>
# **listGameHunts**
> ListGameHuntsResponse listGameHunts(place)

Scavenger hunts running now in Crossly World shops and pop-up stalls, ending soonest first: title, shop (name and slug -- for a hunt at a stall, the street slug, with stall.bookingId set), how many tokens, what finishing unlocks (\&quot;10% off\&quot; -- never the code), when it ends and how many people have finished. Optional place filters to one shop or street slug.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val place : kotlin.String = place_example // kotlin.String | 
try {
    val result : ListGameHuntsResponse = apiInstance.listGameHunts(place)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listGameHunts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listGameHunts")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **place** | **kotlin.String**|  | [optional]

### Return type

**ListGameHuntsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listGameResultMine"></a>
# **listGameResultMine**
> ListGameResultMineResponse listGameResultMine()

Your market-game results, newest first: game (price_guess, price_guess_solo, hunt, speed_trade, break_host), the round/hunt/trade/break id, score, whether you won, Bucks prize in cents (0 while prizes are pins only) and detail. meta.unlocks lists the hunt coupons you earned (with their codes); meta.hits the break hits pulled for spots you bought, with the order each ships with.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListGameResultMineResponse = apiInstance.listGameResultMine()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listGameResultMine")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listGameResultMine")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListGameResultMineResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listHomeMineBuilders"></a>
# **listHomeMineBuilders**
> ListHomeMineBuildersResponse listHomeMineBuilders()

Your co-builders: friends you let rearrange your home in the world (move, turn, take out your things, add free furniture; never your bought pieces). Each: userId, name, friends (false once the friendship ended: listed but powerless).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListHomeMineBuildersResponse = apiInstance.listHomeMineBuilders()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listHomeMineBuilders")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listHomeMineBuilders")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListHomeMineBuildersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listHomeOfTheWeek"></a>
# **listHomeOfTheWeek**
> ListHomeOfTheWeekResponse listHomeOfTheWeek()

Home of the week: open homes by how many different people signed their guestbook in the last 7 days, most first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListHomeOfTheWeekResponse = apiInstance.listHomeOfTheWeek()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listHomeOfTheWeek")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listHomeOfTheWeek")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListHomeOfTheWeekResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInventory"></a>
# **listInventory**
> ListInventoryResponse listInventory(page, limit, search, status, kind, platforms, platformMode, kits, assignee, sku, updatedSince)

List inventory items.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
val search : kotlin.String = search_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
val kind : kotlin.String = kind_example // kotlin.String | Physical goods or Web3 assets (NFTs). Omit for both.
val platforms : kotlin.String = platforms_example // kotlin.String | Comma-separated marketplaces, e.g. \"ebay,vinted\". Items live (an active listing) on any of them.
val platformMode : kotlin.String = platformMode_example // kotlin.String | \"not_listed\" inverts `platforms`: items live on none of them. Default \"listed\".
val kits : kotlin.String = kits_example // kotlin.String | \"true\" = only kits (items made of other items), \"false\" = only plain items. Omit for both.
val assignee : kotlin.String = assignee_example // kotlin.String | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id.
val sku : kotlin.String = sku_example // kotlin.String | Exact SKU match: look up the row a supplier product maps to.
val updatedSince : java.time.OffsetDateTime = 2013-10-20T19:20:30+01:00 // java.time.OffsetDateTime | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw.
try {
    val result : ListInventoryResponse = apiInstance.listInventory(page, limit, search, status, kind, platforms, platformMode, kits, assignee, sku, updatedSince)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listInventory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **kotlin.Int**|  | [optional] [default to 1]
 **limit** | **kotlin.Int**|  | [optional] [default to 25]
 **search** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional]
 **kind** | **kotlin.String**| Physical goods or Web3 assets (NFTs). Omit for both. | [optional] [enum: physical, web3]
 **platforms** | **kotlin.String**| Comma-separated marketplaces, e.g. \&quot;ebay,vinted\&quot;. Items live (an active listing) on any of them. | [optional]
 **platformMode** | **kotlin.String**| \&quot;not_listed\&quot; inverts &#x60;platforms&#x60;: items live on none of them. Default \&quot;listed\&quot;. | [optional] [enum: listed, not_listed]
 **kits** | **kotlin.String**| \&quot;true\&quot; &#x3D; only kits (items made of other items), \&quot;false\&quot; &#x3D; only plain items. Omit for both. | [optional] [enum: true, false]
 **assignee** | **kotlin.String**| Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | [optional]
 **sku** | **kotlin.String**| Exact SKU match: look up the row a supplier product maps to. | [optional]
 **updatedSince** | **java.time.OffsetDateTime**| Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw. | [optional]

### Return type

**ListInventoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInventoryActivity"></a>
# **listInventoryActivity**
> ListInventoryActivityResponse listInventoryActivity(id, limit)

Activity log for an inventory item (created/sold/edited/etc.).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListInventoryActivityResponse = apiInstance.listInventoryActivity(id, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listInventoryActivity")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listInventoryActivity")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **limit** | **kotlin.Int**|  | [optional] [default to 50]

### Return type

**ListInventoryActivityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInventoryAdjustments"></a>
# **listInventoryAdjustments**
> ListInventoryAdjustmentsResponse listInventoryAdjustments(reason, from, to, itemId, limit, before)

List stock adjustments (the adjustments ledger).

Every stock move newest first: &#x60;delta&#x60; with &#x60;quantityBefore&#x60; / &#x60;quantityAfter&#x60;, &#x60;reason&#x60; (received, recount, damaged, lost, found, written_off, returned, sold, reserved, released, transfer, correction; null when the move predates reasons and none can be derived), &#x60;note&#x60;, &#x60;actorUserId&#x60; and &#x60;writeOffCents&#x60; (lost / written off at cost, the amount Books posts). Filter with &#x60;reason&#x60;, &#x60;from&#x60; / &#x60;to&#x60; (UTC days, YYYY-MM-DD, inclusive) and &#x60;itemId&#x60;. Pages by keyset: pass &#x60;meta.nextBefore&#x60; as &#x60;before&#x60;; absent on the last page.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val reason : kotlin.String = reason_example // kotlin.String | 
val from : kotlin.String = from_example // kotlin.String | 
val to : kotlin.String = to_example // kotlin.String | 
val itemId : kotlin.String = itemId_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val before : kotlin.String = before_example // kotlin.String | 
try {
    val result : ListInventoryAdjustmentsResponse = apiInstance.listInventoryAdjustments(reason, from, to, itemId, limit, before)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listInventoryAdjustments")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listInventoryAdjustments")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **reason** | **kotlin.String**|  | [optional] [enum: sold, lost, received, released, found, reserved, returned, recount, damaged, written_off, transfer, correction]
 **from** | **kotlin.String**|  | [optional]
 **to** | **kotlin.String**|  | [optional]
 **itemId** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **before** | **kotlin.String**|  | [optional]

### Return type

**ListInventoryAdjustmentsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInventoryHoldIssues"></a>
# **listInventoryHoldIssues**
> ListInventoryHoldIssuesResponse listInventoryHoldIssues()

List the stock problems the holds ledger finds.

&#x60;held_but_listed&#x60;: every unit of an item is held for a program while a marketplace listing is still live. &#x60;expired_hold_unreleased&#x60;: a hold ran past its expiry and still keeps its units off sale.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListInventoryHoldIssuesResponse = apiInstance.listInventoryHoldIssues()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listInventoryHoldIssues")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listInventoryHoldIssues")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListInventoryHoldIssuesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInventoryHolds"></a>
# **listInventoryHolds**
> ListInventoryHoldsResponse listInventoryHolds(id, history)

List the holds on an inventory item.

Each hold names the program that set units aside (&#x60;sourceKind&#x60;: wholesale_quote, rental_booking, live_lineup, cart, vault_submission, consignment, manual), its record (&#x60;sourceId&#x60;), how many units and until when. &#x60;state&#x60; is &#x60;active&#x60;, &#x60;lapsed&#x60; (past its expiry, not released yet) or &#x60;released&#x60;. Holds in force by default; &#x60;history&#x3D;true&#x60; adds released ones.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
val history : kotlin.Boolean = true // kotlin.Boolean | 
try {
    val result : ListInventoryHoldsResponse = apiInstance.listInventoryHolds(id, history)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listInventoryHolds")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listInventoryHolds")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **history** | **kotlin.Boolean**|  | [optional]

### Return type

**ListInventoryHoldsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInventoryIds"></a>
# **listInventoryIds**
> ListListingIdsResponse listInventoryIds(status, search, category, platform, labels, kind, assignee)

Filter inventory → return matching id list.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val status : kotlin.String = status_example // kotlin.String | Exact inventory status (e.g. active, archived).
val search : kotlin.String = search_example // kotlin.String | Matches the title or brand (case-insensitive substring).
val category : kotlin.String = category_example // kotlin.String | Top-level category of a listing the item is on (category.main).
val platform : kotlin.String = platform_example // kotlin.String | Only items with a platform listing on this platform.
val labels : kotlin.String = labels_example // kotlin.String | Comma-separated labels; an item needs at least one of them.
val kind : kotlin.String = kind_example // kotlin.String | 'physical' or 'web3' (NFTs). Omit, or any other value, for both.
val assignee : kotlin.String = assignee_example // kotlin.String | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id.
try {
    val result : ListListingIdsResponse = apiInstance.listInventoryIds(status, search, category, platform, labels, kind, assignee)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listInventoryIds")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listInventoryIds")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**| Exact inventory status (e.g. active, archived). | [optional]
 **search** | **kotlin.String**| Matches the title or brand (case-insensitive substring). | [optional]
 **category** | **kotlin.String**| Top-level category of a listing the item is on (category.main). | [optional]
 **platform** | **kotlin.String**| Only items with a platform listing on this platform. | [optional]
 **labels** | **kotlin.String**| Comma-separated labels; an item needs at least one of them. | [optional]
 **kind** | **kotlin.String**| &#39;physical&#39; or &#39;web3&#39; (NFTs). Omit, or any other value, for both. | [optional]
 **assignee** | **kotlin.String**| Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | [optional]

### Return type

**ListListingIdsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInventoryReorder"></a>
# **listInventoryReorder**
> ListInventoryReorderResponse listInventoryReorder(limit)

List items due a restock (at or below their reorder point).

Items whose &#x60;available&#x60; stock is at or below their &#x60;reorderPoint&#x60;, most urgent first (fewest &#x60;daysOfCover&#x60;, then furthest below the point). &#x60;suggestedQty&#x60; is &#x60;parLevel&#x60; minus available (null without a par level), &#x60;sold30d&#x60; / &#x60;dailyVelocity&#x60; count live sales of the last 30 days, &#x60;lastCostCents&#x60; is the unit cost of goods and &#x60;preferredSupplier&#x60; who the seller reorders from. &#x60;meta.total&#x60; is every due item; &#x60;limit&#x60; (1-500, default 100) caps the page.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListInventoryReorderResponse = apiInstance.listInventoryReorder(limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listInventoryReorder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listInventoryReorder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListInventoryReorderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInventoryStockCounts"></a>
# **listInventoryStockCounts**
> ListInventoryStockCountsResponse listInventoryStockCounts(status, limit)

List stock counts.

Cycle counts of one location, one label or the whole store, newest first. &#x60;status&#x60; is &#x60;open&#x60; (scanning), &#x60;reviewing&#x60;, &#x60;applied&#x60; or &#x60;cancelled&#x60;. &#x60;itemLines&#x60; is how many items the count covers and &#x60;countedLines&#x60; how many of them were scanned or typed so far.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val status : kotlin.String = status_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListInventoryStockCountsResponse = apiInstance.listInventoryStockCounts(status, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listInventoryStockCounts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listInventoryStockCounts")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**|  | [optional] [enum: cancelled, open, applied, reviewing]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListInventoryStockCountsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listInventoryUnits"></a>
# **listInventoryUnits**
> ListInventoryUnitsResponse listInventoryUnits(id)

List the individually identified units of an inventory item.

Each identifier carries a &#x60;strength&#x60; describing what it proves: &#x60;strong&#x60; was recorded before the item sold, &#x60;good&#x60; at packing, &#x60;weak&#x60; only after it shipped. The grade is derived from when it was recorded, never from the value itself.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListInventoryUnitsResponse = apiInstance.listInventoryUnits(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listInventoryUnits")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listInventoryUnits")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListInventoryUnitsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listJobAppraisals"></a>
# **listJobAppraisals**
> ListJobAppraisalsResponse listJobAppraisals(category, limit)

Open price checks appraisers can answer (Collector level 3+ holding 3+ pieces in the category), newest first, optionally one market category. Each has its bounty; meta.payOn says whether bounties are paid yet.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val category : kotlin.String = category_example // kotlin.String | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListJobAppraisalsResponse = apiInstance.listJobAppraisals(category, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listJobAppraisals")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listJobAppraisals")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category** | **kotlin.String**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**ListJobAppraisalsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listJobShifts"></a>
# **listJobShifts**
> ListJobShiftsResponse listJobShifts(limit)

Open shifts on the Crossly World Jobs board, soonest first: shop staff shifts in boutiques and grading-desk helper shifts, each with its window, place and pay. meta.payOn says whether Crossly is paying jobs yet.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListJobShiftsResponse = apiInstance.listJobShifts(limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listJobShifts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listJobShifts")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**ListJobShiftsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLocations"></a>
# **listLocations**
> ListLocationsResponse listLocations(archived)

List the store&#39;s inventory locations (warehouses, zones, shelves, bins).

Flat, each with &#x60;parentId&#x60; (null &#x3D; a root), &#x60;kind&#x60; (warehouse, zone, shelf, bin), &#x60;code&#x60; (what is printed on the shelf), &#x60;capacity&#x60; (units it holds at most, or null) and what is there now: &#x60;itemCount&#x60;, &#x60;unitCount&#x60; (identified units placed there) and &#x60;used&#x60; (units). Siblings come in pick-path order (&#x60;sortOrder&#x60;, then code). &#x60;archived&#x3D;true&#x60; adds archived locations.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val archived : kotlin.Boolean = true // kotlin.Boolean | true = archived locations too.
try {
    val result : ListLocationsResponse = apiInstance.listLocations(archived)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listLocations")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listLocations")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **archived** | **kotlin.Boolean**| true &#x3D; archived locations too. | [optional]

### Return type

**ListLocationsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listMainStageEvents"></a>
# **listMainStageEvents**
> ListMainStageEventsResponse listMainStageEvents()

Live and upcoming Main Stage events, soonest first: brand launches, creator meetups, talks, live sales and festival shows, each with its window and host lineup.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListMainStageEventsResponse = apiInstance.listMainStageEvents()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listMainStageEvents")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listMainStageEvents")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListMainStageEventsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listRestockOrders"></a>
# **listRestockOrders**
> ListRestockOrdersResponse listRestockOrders(status, limit)

List restock purchase orders.

Purchase orders to restock from a supplier, newest first. &#x60;status&#x60; is &#x60;draft&#x60;, &#x60;ordered&#x60;, &#x60;received&#x60; or &#x60;closed&#x60;. &#x60;totalCents&#x60; is the lines plus &#x60;shippingCents&#x60;; &#x60;unitsReceived&#x60; of &#x60;unitsOrdered&#x60; have come in; &#x60;fundingDrawId&#x60; is set once it was paid with Crossly Funding.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val status : kotlin.String = status_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListRestockOrdersResponse = apiInstance.listRestockOrders(status, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listRestockOrders")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listRestockOrders")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **kotlin.String**|  | [optional] [enum: draft, closed, received, ordered]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListRestockOrdersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialAuctionRoomLots"></a>
# **listSpatialAuctionRoomLots**
> ListSpatialAuctionRoomLotsResponse listSpatialAuctionRoomLots(sceneId)

The catalogue: every lot in the session this room is hosting.

In lot-number order, which is the order the auctioneer reaches them. Each row carries the same fields as the current lot — &#x60;minimumNextBidCents&#x60; is the figure the bid transaction evaluates against, and every amount is CENTS. A lot with a &#x60;hammerAt&#x60; has been sold and one with &#x60;skipped: true&#x60; failed its reserve; neither takes further bids. The reserve AMOUNT is absent by design and &#x60;reserveMet&#x60; is the only thing said about it. Which lot is UP is not derivable from this list — the auctioneer is the authority and may skip ahead — so take that from the room state endpoint rather than from the lowest open lot number. A room hosting nothing answers an empty list, not a 404: 404 here means the room does not exist or you may not enter it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val sceneId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListSpatialAuctionRoomLotsResponse = apiInstance.listSpatialAuctionRoomLots(sceneId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialAuctionRoomLots")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialAuctionRoomLots")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sceneId** | **java.util.UUID**|  |

### Return type

**ListSpatialAuctionRoomLotsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialAuctionRooms"></a>
# **listSpatialAuctionRooms**
> ListSpatialAuctionRoomsResponse listSpatialAuctionRooms()

Rooms of yours that are hosting an auction.

One row per room you OWN that currently has a live-auction session bound into it, with that session&#39;s title, status and schedule joined in so you do not have to fetch each one to find out whether anything is running. Empty is the ordinary answer: hosting nothing is the normal state of every room on the platform. This is deliberately not \&quot;rooms I could bid in\&quot; — that is the public directory at /api/v1/spatial/public, and enumerating every stranger&#39;s saleroom here would be a different endpoint wearing this one&#39;s name. &#x60;topics.auction&#x60; is the WebSocket topic the price moves on; &#x60;topics.room&#x60; is null until the room has been shared.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListSpatialAuctionRoomsResponse = apiInstance.listSpatialAuctionRooms()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialAuctionRooms")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialAuctionRooms")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListSpatialAuctionRoomsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialDeedListings"></a>
# **listSpatialDeedListings**
> ListSpatialDeedListingsResponse listSpatialDeedListings()

Plots for resale.

Live resale listings, cheapest first: address, &#x60;priceCents&#x60; (paid in CBX at spot), Crossly&#39;s &#x60;feeCents&#x60; (the 2% CBX skim), weekly maintenance, and the deed&#39;s &#x60;status&#x60; and &#x60;paidThrough&#x60; — a buyer inherits the maintenance clock. &#x60;?street&#x3D;&#x60; narrows to one street.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListSpatialDeedListingsResponse = apiInstance.listSpatialDeedListings()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialDeedListings")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialDeedListings")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListSpatialDeedListingsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialEmployeeSessions"></a>
# **listSpatialEmployeeSessions**
> ListSpatialEmployeeSessionsResponse listSpatialEmployeeSessions(since, until, sceneId, unpaidOnly, page, limit)

The itemised bill: one row per customer-conversation.

Newest first, filtered by &#x60;since&#x60;/&#x60;until&#x60; (ISO 8601, default 30 days, max 366) and optionally by &#x60;sceneId&#x60;. &#x60;unpaidOnly&#x60; narrows to the conversations that settled without payment. This is what makes a usage total checkable by hand: each row carries the interval it was priced from. &#x60;engagedMs&#x60; is SERVER-measured, from two timestamps this server wrote — no client reports its own duration anywhere in this feature — and it is null, not zero, while the conversation is still running. &#x60;settledAt&#x60; null with an &#x60;endedAt&#x60; set means billing has not yet run; &#x60;unpaidReason&#x60; set means it ran and moved nothing. Base units are STRINGS (64-bit integers). THE CUSTOMER IS NOT NAMED. Billing is per customer, but no row here carries a visitor identity — a bill is an account of what was spent, not a list of who walked in, and publishing the user ids of strangers through a seller API key is a different feature with a different consent question.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val since : kotlin.String = since_example // kotlin.String | 
val until : kotlin.String = until_example // kotlin.String | 
val sceneId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val unpaidOnly : kotlin.Boolean = true // kotlin.Boolean | 
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListSpatialEmployeeSessionsResponse = apiInstance.listSpatialEmployeeSessions(since, until, sceneId, unpaidOnly, page, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialEmployeeSessions")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialEmployeeSessions")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **kotlin.String**|  | [optional]
 **until** | **kotlin.String**|  | [optional]
 **sceneId** | **java.util.UUID**|  | [optional]
 **unpaidOnly** | **kotlin.Boolean**|  | [optional] [default to false]
 **page** | **kotlin.Int**|  | [optional] [default to 1]
 **limit** | **kotlin.Int**|  | [optional] [default to 25]

### Return type

**ListSpatialEmployeeSessionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialEmployeeUsage"></a>
# **listSpatialEmployeeUsage**
> ListSpatialEmployeeUsageResponse listSpatialEmployeeUsage(since, until, sceneId)

What your shop employees cost over a period, per room.

One row per room that had at least one conversation in the window; rooms with none are ABSENT rather than reported as zero. &#x60;since&#x60;/&#x60;until&#x60; are ISO 8601 and default to the last 30 days, and a window may span at most 366 days — longer is a 400, not a silently shortened period. Money: &#x60;billedCents&#x60; is COSM cents that were actually charged, and it is the figure to report. &#x60;burnBaseUnits&#x60; and &#x60;poolBaseUnits&#x60; are COSM base units as STRINGS because they are 64-bit integers — half the fee is destroyed and half moves to the employee-tax pool. &#x60;openConversations&#x60; are running right now: measured, not yet billed, and contributing 0 to every money field until they settle, so a total read mid-conversation is a floor rather than a final figure. &#x60;unpaidConversations&#x60; were settled WITHOUT payment — the seller was short of COSM or COSM is not live on this deployment — and each of those also suspended the employee in that room; they are not a debt and will never be retried. &#x60;meta.totals&#x60; is the same window summed in the database, not the sum of the rows. &#x60;meta.rate&#x60; restates the price so a figure can be checked by hand: billing is per STARTED minute, per CUSTOMER, only while somebody is engaged. An employee standing in an empty shop costs nothing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val since : kotlin.String = since_example // kotlin.String | 
val until : kotlin.String = until_example // kotlin.String | 
val sceneId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListSpatialEmployeeUsageResponse = apiInstance.listSpatialEmployeeUsage(since, until, sceneId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialEmployeeUsage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialEmployeeUsage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **kotlin.String**|  | [optional]
 **until** | **kotlin.String**|  | [optional]
 **sceneId** | **java.util.UUID**|  | [optional]

### Return type

**ListSpatialEmployeeUsageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialMoments"></a>
# **listSpatialMoments**
> ListSpatialMomentsResponse listSpatialMoments(limit, ready)

Your moment emotes, newest first: unbox (a Crossly purchase delivered), slab_flip (a card graded through Crossly Grading), handshake (a trade-table shake settled). Each plays once in a room; playedAt is null until then. ready&#x3D;true lists only the unplayed ones.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val limit : kotlin.Int = 56 // kotlin.Int | 
val ready : kotlin.String = ready_example // kotlin.String | 
try {
    val result : ListSpatialMomentsResponse = apiInstance.listSpatialMoments(limit, ready)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialMoments")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialMoments")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **kotlin.Int**|  | [optional]
 **ready** | **kotlin.String**|  | [optional] [enum: true, false]

### Return type

**ListSpatialMomentsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialPartyWishlist"></a>
# **listSpatialPartyWishlist**
> CreateWorldPartyWishlistResponse listSpatialPartyWishlist()

Your party&#39;s shared wishlist, newest first: each listing (title, price in cents, image, shop slug while it is live), who added it, and every member&#39;s thumb up or down with the totals. Empty when you are in no party.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : CreateWorldPartyWishlistResponse = apiInstance.listSpatialPartyWishlist()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialPartyWishlist")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialPartyWishlist")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateWorldPartyWishlistResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialPublic"></a>
# **listSpatialPublic**
> ListSpatialPublicResponse listSpatialPublic()

Public rooms anyone can walk into.

The directory behind world-hopping. A room becomes public when its owner shares it; this lists those, newest first, with enough to draw a doorway AND enough to choose one — name, slug, category, itemCount, up to four previewImages, forSaleCount, a priceFromCents/priceToCents band and updatedAt. The band is the cheapest and dearest thing for sale in the room, never a quote for one object: /api/public/spatial/{slug}/offers is the authority on that. Fetch the room itself from /api/public/spatial/{slug}. Rooms with no items are omitted: an empty room is not a destination.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListSpatialPublicResponse = apiInstance.listSpatialPublic()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialPublic")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialPublic")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListSpatialPublicResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialPublicOffers"></a>
# **listSpatialPublicOffers**
> ListSpatialPublicOffersResponse listSpatialPublicOffers(slug)

What is for sale in a shared room.

Price, stock, condition and grade for everything in the room its owner is actually selling. Correlate to the room by &#x60;itemId&#x60;, which is the SAME id the scene payload publishes per item — never by title. An item in the room with no row here is not for sale; an empty array means the owner is showing the collection rather than selling it, which is a different answer from a 404 (no such shared room). SEPARATE CALL ON PURPOSE: the room&#39;s geometry is stable for minutes, a price is not — it changes whenever the seller edits a listing. Re-read this before quoting, and do not cache a price alongside a cached room. &#x60;priceCents&#x60; is CENTS. &#x60;available&#x60; is remaining stock, or null when the listing declares none; null is unknown, not zero. Where an item sits inside more than one active listing, the offer quoted is the one for that item alone rather than a bundle it belongs to.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val slug : kotlin.String = slug_example // kotlin.String | 
try {
    val result : ListSpatialPublicOffersResponse = apiInstance.listSpatialPublicOffers(slug)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialPublicOffers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialPublicOffers")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **kotlin.String**|  |

### Return type

**ListSpatialPublicOffersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialSceneMovements"></a>
# **listSpatialSceneMovements**
> ListSpatialSceneMovementsResponse listSpatialSceneMovements(id)

Stock movements in a room over a time window.

One row per physical transition: which item, from which node, to which node, when, and of what kind (placed/moved/picked/shipped/received/removed). Nodes are referenced by id; the &#x60;fromCode&#x60;/&#x60;toCode&#x60; strings are display snapshots of the location code AT THE TIME and are not stable identifiers — correlate on the node ids. &#x60;since&#x60;/&#x60;until&#x60; are ISO timestamps, defaulting to the last seven days and clamped to 90. Movements are NOT attributed to individual team members on this surface: a token has no team role, so there is no honest way to decide whether its holder may see who did the work.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListSpatialSceneMovementsResponse = apiInstance.listSpatialSceneMovements(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialSceneMovements")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialSceneMovements")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListSpatialSceneMovementsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialScenes"></a>
# **listSpatialScenes**
> ListSpatialScenesResponse listSpatialScenes()

The rooms this account has.

The seller&#39;s ONE shop (kind &#x60;shop&#x60;, every display in one boutique) and their warehouse. Both are created on first read rather than requiring setup, so this call is safe to treat as the entry point. Older per-category rooms may also be listed as kind &#x60;collection&#x60;; they are no longer created or shown to visitors.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListSpatialScenesResponse = apiInstance.listSpatialScenes()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialScenes")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialScenes")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListSpatialScenesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialShopAddresses"></a>
# **listSpatialShopAddresses**
> ListSpatialShopAddressesResponse listSpatialShopAddresses()

Your shop&#39;s addresses.

One per street your shop stands on, Main Street first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListSpatialShopAddressesResponse = apiInstance.listSpatialShopAddresses()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialShopAddresses")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialShopAddresses")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListSpatialShopAddressesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialStaffing"></a>
# **listSpatialStaffing**
> ListSpatialStaffingResponse listSpatialStaffing()

Shops you work in.

Each shop you hold a live staff grant on, with your wage.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListSpatialStaffingResponse = apiInstance.listSpatialStaffing()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialStaffing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialStaffing")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListSpatialStaffingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialStreetMine"></a>
# **listSpatialStreetMine**
> ListSpatialStreetMineResponse listSpatialStreetMine()

Streets your store holds.

Streets the store (&#x60;X-Storefront-Id&#x60;, else your default store) holds or asked to found, newest first: &#x60;status&#x60; (pending review, approved, founding, active, dormant, rejected, released), &#x60;upkeep&#x60; (active, grace, delinquent -- a delinquent owner collects no stall rent; three weeks late the street is foreclosed and closed), &#x60;paidThrough&#x60;, &#x60;admission&#x60;, &#x60;occupied&#x60; of &#x60;plotCount&#x60;, &#x60;pendingApplications&#x60;, and Crossly&#39;s &#x60;reviewNote&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListSpatialStreetMineResponse = apiInstance.listSpatialStreetMine()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialStreetMine")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialStreetMine")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListSpatialStreetMineResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listSpatialStreets"></a>
# **listSpatialStreets**
> ListSpatialStreetsResponse listSpatialStreets()

Every street in the world.

Active streets with &#x60;plotCount&#x60; and how many plots are &#x60;occupied&#x60;. &#x60;platform: true&#x60; is Crossly&#39;s own street (Main Street), where every public shop has a plot.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListSpatialStreetsResponse = apiInstance.listSpatialStreets()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listSpatialStreets")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listSpatialStreets")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListSpatialStreetsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWorldBlocks"></a>
# **listWorldBlocks**
> ListWorldBlocksResponse listWorldBlocks()

The people you blocked in Crossly World, as you saw them (label, never the account behind a pseudonym), oldest first. Blocks are made in a room, on the person.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : ListWorldBlocksResponse = apiInstance.listWorldBlocks()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listWorldBlocks")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listWorldBlocks")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWorldBlocksResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWorldItemSearch"></a>
# **listWorldItemSearch**
> ListWorldItemSearchResponse listWorldItemSearch(q)

Find an item on a shelf anywhere in Crossly World: what public rooms have for sale now, by title or catalogue name (q, 2+ characters). Each hit names the room (roomSlug) and the item (itemId); /c/&lt;roomSlug&gt;?item&#x3D;&lt;itemId&gt; opens it there.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val q : kotlin.String = q_example // kotlin.String | 
try {
    val result : ListWorldItemSearchResponse = apiInstance.listWorldItemSearch(q)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listWorldItemSearch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listWorldItemSearch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]

### Return type

**ListWorldItemSearchResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWorldRoomWants"></a>
# **listWorldRoomWants**
> ListWorldRoomWantsResponse listWorldRoomWants(sceneId)

Items your room shows but does not sell that visitors said they would buy (\&quot;I&#39;d buy this\&quot;), most wanted first: itemId and how many people.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val sceneId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListWorldRoomWantsResponse = apiInstance.listWorldRoomWants(sceneId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#listWorldRoomWants")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#listWorldRoomWants")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sceneId** | **java.util.UUID**|  |

### Return type

**ListWorldRoomWantsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="searchInventoryUnits"></a>
# **searchInventoryUnits**
> SearchInventoryUnitsResponse searchInventoryUnits(q, status, locationId, itemId, limit, offset)

Search the identified units of your store (serials, IMEIs) across every item.

&#x60;q&#x60; matches a serial / IMEI anywhere in an identifier after normalisation (uppercase, spaces and dashes ignored), or the item title / SKU. Filter with &#x60;status&#x60; (available, reserved, sold, returned, written_off), &#x60;locationId&#x60; (units placed there) and &#x60;itemId&#x60;. Newest change first; &#x60;limit&#x60; 1-100 (default 50) and &#x60;offset&#x60;. &#x60;meta.total&#x60; is the match count, &#x60;meta.nextOffset&#x60; the next page (absent on the last). Each identifier carries its &#x60;strength&#x60; (strong / good / weak), graded from when it was recorded relative to the sale. The store is the one the &#x60;X-Storefront-Id&#x60; header names (the default store without one).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val q : kotlin.String = q_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
val locationId : kotlin.String = locationId_example // kotlin.String | 
val itemId : kotlin.String = itemId_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val offset : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : SearchInventoryUnitsResponse = apiInstance.searchInventoryUnits(q, status, locationId, itemId, limit, offset)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#searchInventoryUnits")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#searchInventoryUnits")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional] [enum: available, sold, reserved, returned, written_off]
 **locationId** | **kotlin.String**|  | [optional]
 **itemId** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **offset** | **java.math.BigDecimal**|  | [optional]

### Return type

**SearchInventoryUnitsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateInventory"></a>
# **updateInventory**
> CreateInventoryResponse updateInventory(id, updateInventoryRequest)

Update an inventory item (partial).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateInventoryRequest : UpdateInventoryRequest =  // UpdateInventoryRequest | 
try {
    val result : CreateInventoryResponse = apiInstance.updateInventory(id, updateInventoryRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#updateInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#updateInventory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateInventoryRequest** | **UpdateInventoryRequest**|  |

### Return type

**CreateInventoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateInventoryAssignee"></a>
# **updateInventoryAssignee**
> UpdateOrderAssigneeResponse updateInventoryAssignee()

Assign many inventory items to a teammate, round robin across several, or unassign them (null).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : UpdateOrderAssigneeResponse = apiInstance.updateInventoryAssignee()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#updateInventoryAssignee")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#updateInventoryAssignee")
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

<a name="updateInventoryAssigneeById"></a>
# **updateInventoryAssigneeById**
> UpdateOrderAssigneeByIdResponse updateInventoryAssigneeById(id)

Assign one inventory item to a teammate, or unassign it (null).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : UpdateOrderAssigneeByIdResponse = apiInstance.updateInventoryAssigneeById(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#updateInventoryAssigneeById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#updateInventoryAssigneeById")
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

<a name="updateInventoryKit"></a>
# **updateInventoryKit**
> UpdateInventoryKitResponse updateInventoryKit(id, updateInventoryKitRequest)

Set an inventory kit&#39;s contents.

Send &#x60;components&#x60;: &#x60;[{ componentItemId, qty }]&#x60;, the full contents (qty &#x3D; units of that item one kit uses). The item becomes a kit; an empty list makes it a plain item again. Returns the kit (&#x60;kit&#x60;, as GET /v1/inventory/:id/kit) and, when its count changed and was pushed to its marketplaces, &#x60;cascade&#x60;. 400 &#x60;inventory_kit_self&#x60; (a kit cannot contain itself), &#x60;inventory_kit_duplicate&#x60;, &#x60;inventory_kit_qty&#x60;, &#x60;inventory_kit_too_many&#x60;, &#x60;inventory_kit_nested&#x60; (a kit inside a kit, or this item is already in a kit), &#x60;inventory_kit_component_not_found&#x60;. A kit&#39;s stock cannot be adjusted directly: &#x60;inventory_kit_stock_derived&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateInventoryKitRequest : UpdateInventoryKitRequest =  // UpdateInventoryKitRequest | 
try {
    val result : UpdateInventoryKitResponse = apiInstance.updateInventoryKit(id, updateInventoryKitRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#updateInventoryKit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#updateInventoryKit")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateInventoryKitRequest** | **UpdateInventoryKitRequest**|  |

### Return type

**UpdateInventoryKitResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateInventoryLabelPrintSetting"></a>
# **updateInventoryLabelPrintSetting**
> GetInventoryLabelPrintSettingResponse updateInventoryLabelPrintSetting()

Set the store&#39;s default label template and fields.

Send &#x60;template&#x60; and/or &#x60;fields&#x60; (the full list); unknown keys are a 400. Templates: &#x60;sku_qr_2x1&#x60; (2 × 1 in roll, QR + text), &#x60;sku_barcode_2x1&#x60; (2 × 1 in roll, Code 128 of the SKU), &#x60;bin_4x6&#x60; (4 × 6 in: code large, QR, barcode), &#x60;avery_5160&#x60; (Letter sheet of 30). Fields: &#x60;title&#x60;, &#x60;sku&#x60;, &#x60;price&#x60;, &#x60;location&#x60;, &#x60;size&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
try {
    val result : GetInventoryLabelPrintSettingResponse = apiInstance.updateInventoryLabelPrintSetting()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#updateInventoryLabelPrintSetting")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#updateInventoryLabelPrintSetting")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetInventoryLabelPrintSettingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateLocation"></a>
# **updateLocation**
> LocationResponse updateLocation(id, updateLocationRequest)

Change an inventory location.

Any of &#x60;code&#x60;, &#x60;name&#x60;, &#x60;kind&#x60;, &#x60;capacity&#x60; (null &#x3D; no limit), &#x60;parentId&#x60; (null &#x3D; top level; never inside itself or another store) and &#x60;sortOrder&#x60;. A new code is written onto every item there (their storage bin) at once.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateLocationRequest : UpdateLocationRequest =  // UpdateLocationRequest | 
try {
    val result : LocationResponse = apiInstance.updateLocation(id, updateLocationRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#updateLocation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#updateLocation")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateLocationRequest** | **UpdateLocationRequest**|  |

### Return type

**LocationResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateRestockOrder"></a>
# **updateRestockOrder**
> CreateRestockOrderResponse updateRestockOrder(id, updateRestockOrderRequest)

Update a restock purchase order, send it or close it.

Lines and the supplier change only on a &#x60;draft&#x60; (409 &#x60;restock_order_locked&#x60; after); shipping until the first receipt. &#x60;status: ordered&#x60; sends a draft; &#x60;status: closed&#x60; finishes any open order, received in part or not at all. 409 &#x60;restock_order_closed&#x60; once closed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateRestockOrderRequest : UpdateRestockOrderRequest =  // UpdateRestockOrderRequest | 
try {
    val result : CreateRestockOrderResponse = apiInstance.updateRestockOrder(id, updateRestockOrderRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#updateRestockOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#updateRestockOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateRestockOrderRequest** | **UpdateRestockOrderRequest**|  | [optional]

### Return type

**CreateRestockOrderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateSpatialEmployeeConfig"></a>
# **updateSpatialEmployeeConfig**
> UpdateSpatialEmployeeConfigResponse updateSpatialEmployeeConfig(updateSpatialEmployeeConfigRequest)

Create or replace the shop employee in one of your rooms.

A full replace, not a patch: every field is written from this body, so read GET /api/v1/spatial/employee/config first and send it back changed. Owner-only — a room this account does not own answers 404, the same as one that does not exist. &#x60;brainKind&#x60; is idle (stands there), rules (&#x60;rules&#x60; evaluated in order, first match wins, max 12) or agent (your endpoint decides, and an endpoint URL is then required). A rule is &#x60;{ when, afterSeconds?, do: { act, line?, offerId?, itemId? } }&#x60;; &#x60;when&#x60; and &#x60;do.act&#x60; must come from the published vocabularies and anything else is a 400. NOTHING IN A RULE CARRIES A PRICE — &#x60;do.offerId&#x60; is a key into your own offers and the server prices it, so an employee can propose a discount it cannot grant. &#x60;displayName&#x60; and &#x60;do.line&#x60; must be printable ASCII: they are drawn in the room from a fixed glyph atlas and anything else renders as a floating box, so they are refused rather than silently rewritten. &#x60;agentEndpointUrl&#x60; is resolved and validated before it is stored — a public-looking hostname that answers with a private address is refused here rather than accepted and then never called. THE SIGNING SECRET IS RETURNED AT MOST ONCE, in the response that MINTS it: when you pass &#x60;rotateSecret: true&#x60;, or when you set an agent endpoint on a room that had no secret. Store it then — there is no read path that will ever return it again, and &#x60;hasAgentSecret&#x60; is all any GET will say. Send an Idempotency-Key if you might retry a rotation: without one, a retried rotate mints a SECOND secret and invalidates the one you just received. Saving anything also CLEARS a suspension — if the employee was paused for want of COSM it is back on the floor, and will be paused again by the next refused charge. Note what this endpoint cannot do: it cannot start a conversation. Engagements are emitted by the room as it is drawn, and they are what costs money.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val updateSpatialEmployeeConfigRequest : UpdateSpatialEmployeeConfigRequest =  // UpdateSpatialEmployeeConfigRequest | 
try {
    val result : UpdateSpatialEmployeeConfigResponse = apiInstance.updateSpatialEmployeeConfig(updateSpatialEmployeeConfigRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#updateSpatialEmployeeConfig")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#updateSpatialEmployeeConfig")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateSpatialEmployeeConfigRequest** | **UpdateSpatialEmployeeConfigRequest**|  | [optional]

### Return type

**UpdateSpatialEmployeeConfigResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateSpatialShopStaffWage"></a>
# **updateSpatialShopStaffWage**
> UpdateSpatialShopStaffWageResponse updateSpatialShopStaffWage(grantId)

Set a staff member&#39;s weekly wage.

Body &#x60;{ wageWeeklyCents }&#x60; ($1-$2,000), or null to clear it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = InventoryApi()
val grantId : kotlin.String = grantId_example // kotlin.String | 
try {
    val result : UpdateSpatialShopStaffWageResponse = apiInstance.updateSpatialShopStaffWage(grantId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling InventoryApi#updateSpatialShopStaffWage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling InventoryApi#updateSpatialShopStaffWage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **grantId** | **kotlin.String**|  |

### Return type

**UpdateSpatialShopStaffWageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


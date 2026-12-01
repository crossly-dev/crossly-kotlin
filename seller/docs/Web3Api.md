# Web3Api

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createWeb3Alert**](Web3Api.md#createWeb3Alert) | **POST** /v1/web3/alerts | Set a price alert on a token, or on a whole collection without tokenId: you are notified when one is listed at or below &#x60;price&#x60; (the chain&#39;s native coin). Setting it again moves the price.
[**createWeb3Auction**](Web3Api.md#createWeb3Auction) | **POST** /v1/web3/auctions | Start an English auction on a token in your linked wallet: &#x60;reserve&#x60; is the opening bid in the chain&#39;s native coin, &#x60;hours&#x60; its length (1–720). Bids must rise 5%; a late bid extends the end by 10 minutes.
[**createWeb3AuctionCancel**](Web3Api.md#createWeb3AuctionCancel) | **POST** /v1/web3/auctions/{id}/cancel | Call off your auction while it has no bids.
[**createWeb3CreatorClaim**](Web3Api.md#createWeb3CreatorClaim) | **POST** /v1/web3/creator/claims | Claim an EVM collection as its creator: its owner() must be one of your verified wallets. Returns &#x60;{ chain, contract }&#x60;.
[**createWeb3Crosslist**](Web3Api.md#createWeb3Crosslist) | **POST** /v1/web3/crosslist | Submit signed Seaport listings for several marketplaces at once (crossly, opensea); results per marketplace.
[**createWeb3DropRemind**](Web3Api.md#createWeb3DropRemind) | **POST** /v1/web3/drops/{id}/remind | Turn the 15-minute reminder for a drop on, or off if it already is. Returns &#x60;{ remindMe }&#x60;.
[**createWeb3Favorite**](Web3Api.md#createWeb3Favorite) | **POST** /v1/web3/favorites | Favourite an NFT, or unfavourite it if it already is. Returns &#x60;{ favorited }&#x60;.
[**createWeb3Launch**](Web3Api.md#createWeb3Launch) | **POST** /v1/web3/launches | Draft a launchpad collection: name, symbol, supply, mint price (wei of the chain’s native currency), schedule, optional holder phase and royalty. Crossly takes 5% of each mint inside the contract.
[**createWeb3LaunchAirdrop**](Web3Api.md#createWeb3LaunchAirdrop) | **POST** /v1/web3/launches/{id}/airdrop | Plan an airdrop (one free NFT each, up to 500) to &#x60;addresses&#x60; and/or the holders of &#x60;holdersOf&#x60;. Returns the transactions for the owner wallet; no payment moves.
[**createWeb3LaunchArt**](Web3Api.md#createWeb3LaunchArt) | **POST** /v1/web3/launches/{id}/art | Append per-token art (image URL, name, traits), up to the supply, before the reveal. Returns &#x60;{ count }&#x60;.
[**createWeb3LaunchConfirmDeploy**](Web3Api.md#createWeb3LaunchConfirmDeploy) | **POST** /v1/web3/launches/{id}/confirm-deploy | Confirm a sent deploy transaction: the contract must be the Crossly launch contract with this draft’s settings; it then goes live.
[**createWeb3LaunchFollowCreator**](Web3Api.md#createWeb3LaunchFollowCreator) | **POST** /v1/web3/launches/{id}/follow-creator | Follow the creator of a launch: their launches are announced to you, and again when each opens. Returns &#x60;{ following }&#x60;.
[**createWeb3LaunchReveal**](Web3Api.md#createWeb3LaunchReveal) | **POST** /v1/web3/launches/{id}/reveal | Reveal the art: one random offset maps every token to its asset for good. Returns &#x60;{ revealedAt }&#x60;.
[**createWeb3Order**](Web3Api.md#createWeb3Order) | **POST** /v1/web3/orders | Place a signed Seaport 1.6 order (listing, offer or collection offer) in the Crossly book.
[**createWeb3OrderCancel**](Web3Api.md#createWeb3OrderCancel) | **POST** /v1/web3/orders/{chain}/{hash}/cancel | Take one of your orders out of the Crossly book.
[**createWeb3OrderFulfillmentBatch**](Web3Api.md#createWeb3OrderFulfillmentBatch) | **POST** /v1/web3/orders/fulfillment-batch | Fulfilments for sweeping several listings in one Seaport transaction; unfillable ones are skipped with a reason.
[**createWeb3Phygital**](Web3Api.md#createWeb3Phygital) | **POST** /v1/web3/phygitals | Make an NFT you hold redeemable for one of your physical inventory items.
[**createWeb3PhygitalRedeem**](Web3Api.md#createWeb3PhygitalRedeem) | **POST** /v1/web3/phygitals/{id}/redeem | Redeem a phygital you hold (checked on-chain) for its physical item, with a shipping address. Once per phygital.
[**createWeb3PhygitalRedemptionShip**](Web3Api.md#createWeb3PhygitalRedemptionShip) | **POST** /v1/web3/phygitals/redemptions/{id}/ship | Mark a redemption shipped with its carrier and tracking number; the redeemer is notified.
[**createWeb3RaribleDraft**](Web3Api.md#createWeb3RaribleDraft) | **POST** /v1/web3/rarible/draft | Draft a Rarible V2 listing for an NFT in your linked wallet: the EIP-712 order to sign and whether Rarible&#39;s transfer proxy is approved.
[**createWeb3RaribleListing**](Web3Api.md#createWeb3RaribleListing) | **POST** /v1/web3/rarible/listings | Submit a signed Rarible V2 listing: the signature is verified, then the order is posted to Rarible and recorded.
[**createWeb3SolanaListTx**](Web3Api.md#createWeb3SolanaListTx) | **POST** /v1/web3/solana/{marketplace}/list-tx | Build an unsigned listing transaction on the Crossly book, Tensor or Magic Eden for a Solana NFT in your linked wallet.
[**createWeb3SolanaListing**](Web3Api.md#createWeb3SolanaListing) | **POST** /v1/web3/solana/{marketplace}/listings | Record a Crossly-book, Tensor or Magic Eden listing your wallet sent (read back from the chain first).
[**createWeb3SolanaOffer**](Web3Api.md#createWeb3SolanaOffer) | **POST** /v1/web3/solana/offers | Record a sent bid; it is recorded only once its trade state exists on chain.
[**createWeb3SolanaOfferAcceptTx**](Web3Api.md#createWeb3SolanaOfferAcceptTx) | **POST** /v1/web3/solana/offers/{hash}/accept-tx | Build the sale into a bid from your linked wallet that holds the NFT (sell + execute_sale, one transaction).
[**createWeb3SolanaOfferCancelTx**](Web3Api.md#createWeb3SolanaOfferCancelTx) | **POST** /v1/web3/solana/offers/{hash}/cancel-tx | Build the cancel of your bid: the SOL your other bids do not need comes back.
[**createWeb3SolanaOfferConfirm**](Web3Api.md#createWeb3SolanaOfferConfirm) | **POST** /v1/web3/solana/offers/{hash}/confirm | Apply a sent accept or cancel once the chain shows the bid closed.
[**createWeb3SolanaOfferTx**](Web3Api.md#createWeb3SolanaOfferTx) | **POST** /v1/web3/solana/offers/tx | Build a bid on a Solana NFT on Crossly&#39;s book for your linked wallet to sign; the SOL goes into your Auction House escrow.
[**createWeb3SolanaOrderBuyTx**](Web3Api.md#createWeb3SolanaOrderBuyTx) | **POST** /v1/web3/solana/orders/{hash}/buy-tx | Build the unsigned transaction that buys a Solana listing (price capped at the listed price).
[**createWeb3SolanaOrderConfirm**](Web3Api.md#createWeb3SolanaOrderConfirm) | **POST** /v1/web3/solana/orders/{hash}/confirm | Apply a sent Solana buy or delist to the book (the transaction is read back from the chain).
[**createWeb3SolanaOrderDelistTx**](Web3Api.md#createWeb3SolanaOrderDelistTx) | **POST** /v1/web3/solana/orders/{hash}/delist-tx | Build the unsigned transaction that takes your Solana listing down.
[**createWeb3SolanaTensorBidAcceptTx**](Web3Api.md#createWeb3SolanaTensorBidAcceptTx) | **POST** /v1/web3/solana/tensor-bids/accept-tx | Build the transaction that sells your NFT into a Tensor bid, never below &#x60;minLamports&#x60;.
[**createWeb3SolanaTensorBidCancelTx**](Web3Api.md#createWeb3SolanaTensorBidCancelTx) | **POST** /v1/web3/solana/tensor-bids/cancel-tx | Build the transaction that cancels your Tensor bid.
[**createWeb3SolanaTensorBidConfirm**](Web3Api.md#createWeb3SolanaTensorBidConfirm) | **POST** /v1/web3/solana/tensor-bids/confirm | After your wallet’s Tensor transaction confirms: &#x60;action&#x60; place, cancel or accept, with its &#x60;signature&#x60; and the &#x60;wallet&#x60; that signed. Checked on chain, then recorded in your Activity. Accept needs listings:write; place and cancel need buyer:offers:write.
[**createWeb3SolanaTensorBidPlaceTx**](Web3Api.md#createWeb3SolanaTensorBidPlaceTx) | **POST** /v1/web3/solana/tensor-bids/place-tx | Build a Tensor collection bid (or trait bid with &#x60;trait&#x60;) for your Solana wallet to sign. Price in lamports.
[**createWeb3StakingStake**](Web3Api.md#createWeb3StakingStake) | **POST** /v1/web3/staking/stake | Lock earned CBX (&#x60;baseUnits&#x60;, a string) into the best tier it reaches. 409 while a stake or unstake is in progress.
[**createWeb3StakingUnstake**](Web3Api.md#createWeb3StakingUnstake) | **POST** /v1/web3/staking/unstake | Start unstaking: the earn boost stops now, the tokens release when the tier’s cooldown ends. Returns &#x60;{ unlocksAt, cooldownDays }&#x60;.
[**createWeb3StoreWallet**](Web3Api.md#createWeb3StoreWallet) | **POST** /v1/web3/store-wallets | Link one of your verified wallets to the store so it sells NFTs from it and is paid into it.
[**createWeb3StoreWalletChallenge**](Web3Api.md#createWeb3StoreWalletChallenge) | **POST** /v1/web3/store-wallets/challenge | Start adding a selling wallet to the store: the message the wallet signs.
[**createWeb3StoreWalletImport**](Web3Api.md#createWeb3StoreWalletImport) | **POST** /v1/web3/store-wallets/{walletId}/import | Add picked NFTs (&#x60;tokens: [{ chain, contract, tokenId }]&#x60;) from a store wallet to inventory.
[**createWeb3StoreWalletSync**](Web3Api.md#createWeb3StoreWalletSync) | **POST** /v1/web3/store-wallets/{walletId}/sync | Sync a store wallet: refresh its NFTs in inventory; new ones are added when the store&#39;s link auto-imports.
[**createWeb3StoreWalletVerify**](Web3Api.md#createWeb3StoreWalletVerify) | **POST** /v1/web3/store-wallets/verify | Finish adding a selling wallet: verify its signature and link it to the store.
[**createWeb3TokenRefresh**](Web3Api.md#createWeb3TokenRefresh) | **POST** /v1/web3/tokens/{chain}/{contract}/{tokenId}/refresh | Re-read a token&#39;s metadata from the chain&#39;s provider (name, traits, image — a new image is copied to Crossly&#39;s CDN). Once per token per 10 minutes.
[**createWeb3Transaction**](Web3Api.md#createWeb3Transaction) | **POST** /v1/web3/transactions | Apply a Seaport transaction&#39;s fills and cancels to the Crossly book (read from the receipt).
[**createWeb3WalletChallenge**](Web3Api.md#createWeb3WalletChallenge) | **POST** /v1/web3/wallets/challenge | Start linking a wallet: returns the message the wallet must sign.
[**createWeb3WalletImport**](Web3Api.md#createWeb3WalletImport) | **POST** /v1/web3/wallets/{id}/import | Add picked NFTs (&#x60;tokens&#x60;: chain, contract, tokenId; up to 200) from a linked wallet to inventory. Tokens the wallet does not hold are counted in &#x60;notInWallet&#x60;, never added.
[**createWeb3WalletSync**](Web3Api.md#createWeb3WalletSync) | **POST** /v1/web3/wallets/{id}/sync | Import a linked wallet&#39;s NFTs into inventory; archives ones that have left the wallet.
[**createWeb3WalletVerify**](Web3Api.md#createWeb3WalletVerify) | **POST** /v1/web3/wallets/verify | Finish linking a wallet with its signature over the challenge message.
[**deleteWeb3Alert**](Web3Api.md#deleteWeb3Alert) | **DELETE** /v1/web3/alerts/{id} | Delete a price alert.
[**deleteWeb3HolderPerk**](Web3Api.md#deleteWeb3HolderPerk) | **DELETE** /v1/web3/holder-perks/{id} | DEPRECATED: use /api/v1/discounts/holders/:id. Remove a Collection holders deal. Returns &#x60;{ ok }&#x60;.
[**deleteWeb3Launch**](Web3Api.md#deleteWeb3Launch) | **DELETE** /v1/web3/launches/{id} | Delete a launch draft that never went live. Returns &#x60;{ ok }&#x60;.
[**deleteWeb3LaunchFollowCreator**](Web3Api.md#deleteWeb3LaunchFollowCreator) | **DELETE** /v1/web3/launches/{id}/follow-creator | Stop following the creator of a launch. Returns &#x60;{ following }&#x60;.
[**deleteWeb3LaunchPerk**](Web3Api.md#deleteWeb3LaunchPerk) | **DELETE** /v1/web3/launches/{id}/perks | Remove every collection perk of a launch. Returns &#x60;{ ok }&#x60;.
[**deleteWeb3MarketplaceKey**](Web3Api.md#deleteWeb3MarketplaceKey) | **DELETE** /v1/web3/marketplace-keys/{marketplace} | Remove your own key for a marketplace; Crossly&#39;s key is used again.
[**deleteWeb3StoreWallet**](Web3Api.md#deleteWeb3StoreWallet) | **DELETE** /v1/web3/store-wallets/{walletId} | Stop the store selling from a wallet (the wallet and its other stores are unaffected).
[**deleteWeb3Wallet**](Web3Api.md#deleteWeb3Wallet) | **DELETE** /v1/web3/wallets/{id} | Unlink a wallet. Its NFTs stay in inventory but stop syncing.
[**getWeb3Auction**](Web3Api.md#getWeb3Auction) | **GET** /v1/web3/auctions/{chain}/{contract}/{tokenId} | A token&#39;s live (or latest) auction: reserve, end, top bid, bid count and the minimum next bid.
[**getWeb3Balance**](Web3Api.md#getWeb3Balance) | **GET** /v1/web3/balances | Every CBX you have, in one read, with the three balances kept apart.
[**getWeb3Browse**](Web3Api.md#getWeb3Browse) | **GET** /v1/web3/browse | The Web3 directory&#39;s categories and chains, with how many collections each holds.
[**getWeb3Collection**](Web3Api.md#getWeb3Collection) | **GET** /v1/web3/collections/{chain}/{contract} | A collection: metadata and Crossly stats (floor, listed, volume, best collection offer).
[**getWeb3CollectionDepth**](Web3Api.md#getWeb3CollectionDepth) | **GET** /v1/web3/collections/{chain}/{contract}/depth | A collection&#39;s Crossly order book by price level — asks cheapest first, bids dearest first, with running totals — and the floor of every trait value.
[**getWeb3CollectionInsight**](Web3Api.md#getWeb3CollectionInsight) | **GET** /v1/web3/collections/{chain}/{contract}/insights | On-chain insights for a collection: holders, trait counts across the whole collection, recent transfers and a 30-day activity series.
[**getWeb3CollectionItem**](Web3Api.md#getWeb3CollectionItem) | **GET** /v1/web3/collections/{chain}/{contract}/items | A collection&#39;s NFTs: filter by traits (repeat trait&#x3D;Type:Value; OR within a type, AND across), search by name or token id, sort by id, rarity or Crossly price. Whole-collection once indexed.
[**getWeb3CollectionTrait**](Web3Api.md#getWeb3CollectionTrait) | **GET** /v1/web3/collections/{chain}/{contract}/traits | Every trait type and value in a collection, with how many tokens have each.
[**getWeb3CollectionTraitToken**](Web3Api.md#getWeb3CollectionTraitToken) | **GET** /v1/web3/collections/{chain}/{contract}/trait-tokens | Token ids in a collection with one trait — what a trait offer commits to.
[**getWeb3Collector**](Web3Api.md#getWeb3Collector) | **GET** /v1/web3/collector | Your collector perks: how many different NFTs you bought through Crossly, your Collector pin tier, relist rewards paid, and each NFT you still hold with the Bought on Crossly mark.
[**getWeb3Creator**](Web3Api.md#getWeb3Creator) | **GET** /v1/web3/creator/{chain}/{contract} | A collection’s creator dashboard: sales by marketplace and day, estimated royalties, holders, and for a launch the mint revenue and what is waiting to be withdrawn (wei of the chain’s native currency).
[**getWeb3CrosslistQuote**](Web3Api.md#getWeb3CrosslistQuote) | **GET** /v1/web3/crosslist/quote | Each marketplace&#39;s terms for listing a token: Crossly fee, OpenSea required fees and zone, Tensor availability.
[**getWeb3Featured**](Web3Api.md#getWeb3Featured) | **GET** /v1/web3/featured | The NFT home&#39;s featured collections: chosen by Crossly, else the hottest.
[**getWeb3Inventory**](Web3Api.md#getWeb3Inventory) | **GET** /v1/web3/inventory/{itemId} | The NFT behind an inventory item: its token, wallet, and open listings on every marketplace (null if it is not an NFT).
[**getWeb3LaunchAllowlistRootTx**](Web3Api.md#getWeb3LaunchAllowlistRootTx) | **GET** /v1/web3/launches/{id}/allowlist/root-tx | The setAllowlistRoot transaction for the allowlist Crossly holds (EVM, live): &#x60;{ chain, from, to, data }&#x60;.
[**getWeb3LaunchDeployTx**](Web3Api.md#getWeb3LaunchDeployTx) | **GET** /v1/web3/launches/{id}/deploy-tx | The contract-creation transaction for the draft: send it from the owner wallet, then confirm it. Returns &#x60;{ chain, from, data }&#x60;.
[**getWeb3LaunchStat**](Web3Api.md#getWeb3LaunchStat) | **GET** /v1/web3/launches/{id}/stats | A launch’s phase timeline, mint progress, proceeds (gross, Crossly’s cut, yours; airdrops excluded), allowlist and art counts, and recent mints.
[**getWeb3LaunchTool**](Web3Api.md#getWeb3LaunchTool) | **GET** /v1/web3/launches/{id}/tools | A launch’s creator tools: allowlist size and root (and whether the contract has it yet), uploaded art and reveal, supply minted.
[**getWeb3OrderFulfillment**](Web3Api.md#getWeb3OrderFulfillment) | **GET** /v1/web3/orders/{chain}/{hash}/fulfillment | The signed order a taker passes to Seaport, after re-checking it can still fill.
[**getWeb3Phygital**](Web3Api.md#getWeb3Phygital) | **GET** /v1/web3/phygitals/{chain}/{contract}/{tokenId} | A token&#39;s phygital: the physical item it can be redeemed for, and whether it has been.
[**getWeb3Phygital2**](Web3Api.md#getWeb3Phygital2) | **GET** /v1/web3/phygitals | Phygitals you linked (with each redemption and its shipping address) and ones you redeemed.
[**getWeb3Portfolio**](Web3Api.md#getWeb3Portfolio) | **GET** /v1/web3/portfolio | Your NFTs with value (Crossly floor, else recent sales) and cost (what a linked wallet paid), realised sales, and USD totals at each day’s coin price.
[**getWeb3PortfolioTax**](Web3Api.md#getWeb3PortfolioTax) | **GET** /v1/web3/portfolio/tax | One calendar year of NFT disposals from your linked wallets as CSV text: acquired, sold, proceeds, cost basis, gain (coin and USD).
[**getWeb3Profile**](Web3Api.md#getWeb3Profile) | **GET** /v1/web3/profiles/{address} | A wallet&#39;s public profile: NFTs held, open Crossly listings, and activity.
[**getWeb3Resolve**](Web3Api.md#getWeb3Resolve) | **GET** /v1/web3/resolve/{chain}/{slug} | A collection&#39;s chain and contract from its readable URL slug (e.g. eth / boredapeyachtclub).
[**getWeb3SolanaCollectionTensorBid**](Web3Api.md#getWeb3SolanaCollectionTensorBid) | **GET** /v1/web3/solana/collections/{collection}/tensor-bids | A Solana collection’s Tensor bids (collection-wide and by trait), best first; price in lamports. Needs your Tensor key.
[**getWeb3Staking**](Web3Api.md#getWeb3Staking) | **GET** /v1/web3/staking | Your CBX stake: what is locked, its tier, the tier ladder and your past positions.
[**getWeb3StoreWalletHolding**](Web3Api.md#getWeb3StoreWalletHolding) | **GET** /v1/web3/store-wallets/{walletId}/holdings | What a store wallet holds (chain + contract + token id), each marked in-inventory or not.
[**getWeb3StoreWalletNft**](Web3Api.md#getWeb3StoreWalletNft) | **GET** /v1/web3/store-wallets/nfts | The store&#39;s Crossly NFTs: plots (deeds and leases), streets its owner founded and vault receipt tokens in its wallets, with the wallets a plot purchase and a receipt export use.
[**getWeb3Token**](Web3Api.md#getWeb3Token) | **GET** /v1/web3/tokens/{chain}/{contract}/{tokenId} | One NFT: metadata, traits, owner, open listings and offers, activity.
[**getWeb3WalletHolding**](Web3Api.md#getWeb3WalletHolding) | **GET** /v1/web3/wallets/{id}/holdings | What a linked wallet holds right now, each NFT marked &#x60;inInventory&#x60; or not. Reads the chain; writes nothing.
[**listWeb3Activity**](Web3Api.md#listWeb3Activity) | **GET** /v1/web3/activity | Listings, offers, sales and cancels in the Crossly book, newest first.
[**listWeb3Alerts**](Web3Api.md#listWeb3Alerts) | **GET** /v1/web3/alerts | Your NFT price alerts, with the cheapest open Crossly listing each one covers now.
[**listWeb3Approvals**](Web3Api.md#listWeb3Approvals) | **GET** /v1/web3/approvals | Your collections the OpenSea conduit is approved to move, per linked wallet.
[**listWeb3Auctions**](Web3Api.md#listWeb3Auctions) | **GET** /v1/web3/auctions | Live English auctions on the Crossly book, ending soonest first, each with its top bid and the least the next bid can be.
[**listWeb3BrowseCollections**](Web3Api.md#listWeb3BrowseCollections) | **GET** /v1/web3/browse/collections | Browse NFT collections by chain, category and name; sort hot (Crossly sales, listings, favourites), new, volume, floor or name.
[**listWeb3BrowseTokens**](Web3Api.md#listWeb3BrowseTokens) | **GET** /v1/web3/browse/tokens | Hot NFTs: what is for sale on Crossly first, then tokens from the hottest collections.
[**listWeb3Bundles**](Web3Api.md#listWeb3Bundles) | **GET** /v1/web3/bundles | Open bundle listings (2–30 NFTs for one price), newest first, by chain or by a contract any item is from.
[**listWeb3CollectionHistory**](Web3Api.md#listWeb3CollectionHistory) | **GET** /v1/web3/collections/{chain}/{contract}/history | Daily floor, sales, volume, holders and listed count for a collection, oldest first (up to 365 days).
[**listWeb3Collections**](Web3Api.md#listWeb3Collections) | **GET** /v1/web3/collections | Collections ranked by 30-day Crossly volume, with floor and listed count.
[**listWeb3CreatorCollections**](Web3Api.md#listWeb3CreatorCollections) | **GET** /v1/web3/creator/collections | Collections you are the creator of: your launches, and contracts you claimed by owning them.
[**listWeb3Drops**](Web3Api.md#listWeb3Drops) | **GET** /v1/web3/drops | Upcoming and live NFT drops (curated mints on the creator&#39;s own page), soonest first, with whether you asked to be reminded.
[**listWeb3HolderPerks**](Web3Api.md#listWeb3HolderPerks) | **GET** /v1/web3/holder-perks | DEPRECATED: use /api/v1/discounts/holders. Your Collection holders deals in the old holder-perk shape, best first.
[**listWeb3LaunchPerks**](Web3Api.md#listWeb3LaunchPerks) | **GET** /v1/web3/launches/{id}/perks | The perks holders of this launch’s collection get (percent off your shop, early drop access, a World item, a loyalty tier, live early entry, an event ticket).
[**listWeb3Launches**](Web3Api.md#listWeb3Launches) | **GET** /v1/web3/launches | Your launchpad collections (drafts and live), newest first, with minted count and phase.
[**listWeb3Listings**](Web3Api.md#listWeb3Listings) | **GET** /v1/web3/listings | Open NFT listings in the Crossly book — the cheapest per token.
[**listWeb3MarketplaceKeys**](Web3Api.md#listWeb3MarketplaceKeys) | **GET** /v1/web3/marketplace-keys | Your own marketplace API keys (last four characters only) and whether Crossly&#39;s key covers each marketplace.
[**listWeb3Nfts**](Web3Api.md#listWeb3Nfts) | **GET** /v1/web3/nfts | List the NFTs in your inventory, imported from your linked wallets.
[**listWeb3Orders**](Web3Api.md#listWeb3Orders) | **GET** /v1/web3/orders | Your orders in the Crossly book (listings and offers), any status. With X-Storefront-Id: that store&#39;s listings (offers always).
[**listWeb3Purchases**](Web3Api.md#listWeb3Purchases) | **GET** /v1/web3/purchases | NFTs your linked wallets bought — on Crossly or any marketplace the chain feed saw — newest first, with price and whether you still hold each.
[**listWeb3Rankings**](Web3Api.md#listWeb3Rankings) | **GET** /v1/web3/rankings | Collections by sales volume over 24h, 7d or 30d, in one coin: the ETH chains together, or Polygon / Solana on their own.
[**listWeb3Reserved**](Web3Api.md#listWeb3Reserved) | **GET** /v1/web3/reserved | Private listings reserved for one of your linked wallets — only you can see or buy them.
[**listWeb3Sales**](Web3Api.md#listWeb3Sales) | **GET** /v1/web3/sales | The latest NFT sales across the directory, from the chain (Seaport and Blur) and the Crossly book, newest first; page with &#x60;before&#x60;.
[**listWeb3Search**](Web3Api.md#listWeb3Search) | **GET** /v1/web3/search | Find collections by contract address (every chain) or by name.
[**listWeb3SearchTokens**](Web3Api.md#listWeb3SearchTokens) | **GET** /v1/web3/search/tokens | Find tokens by collection name and number: &#39;pudgy 42&#39;, &#39;Bored Ape #1234&#39;.
[**listWeb3StoreWalletBalances**](Web3Api.md#listWeb3StoreWalletBalances) | **GET** /v1/web3/store-wallets/balances | The native-coin balance (SOL, ETH, POL, …) of each of the store&#39;s selling wallets, read on chain.
[**listWeb3StoreWalletMarketplaces**](Web3Api.md#listWeb3StoreWalletMarketplaces) | **GET** /v1/web3/store-wallets/marketplaces | Each NFT marketplace&#39;s status for this store: Live only with a usable API key AND a verified store wallet of its network switched on for it. &#x60;keyMode&#x60; is &#x60;crossly&#x60; (Crossly&#39;s key, nothing to set up) or &#x60;own_key&#x60; (connect your own key).
[**listWeb3StoreWallets**](Web3Api.md#listWeb3StoreWallets) | **GET** /v1/web3/store-wallets | List the store&#39;s selling wallets (X-Storefront-Id; default store when omitted).
[**listWeb3Wallets**](Web3Api.md#listWeb3Wallets) | **GET** /v1/web3/wallets | List your verified, linked wallets (EVM and Solana).
[**listWeb3Watchlist**](Web3Api.md#listWeb3Watchlist) | **GET** /v1/web3/watchlist | Your favourited NFTs, with the cheapest open Crossly listing and the last sale of each.
[**updateWeb3HolderPerk**](Web3Api.md#updateWeb3HolderPerk) | **PUT** /v1/web3/holder-perks | DEPRECATED: use /api/v1/discounts/holders. Set the percent off (100–5000 bps) holders of a collection get in your store (the key’s store, else the default); one per collection.
[**updateWeb3Launch**](Web3Api.md#updateWeb3Launch) | **PATCH** /v1/web3/launches/{id} | Edit a launch draft (or a failed deploy) before it deploys: any creation field except chain and owner. The schedule is re-checked; 409 once live.
[**updateWeb3LaunchAllowlist**](Web3Api.md#updateWeb3LaunchAllowlist) | **PUT** /v1/web3/launches/{id}/allowlist | Replace the early-phase allowlist (up to 10,000 wallets). EVM live launches get back &#x60;rootTx&#x60;, the setAllowlistRoot transaction for the owner wallet.
[**updateWeb3LaunchPerk**](Web3Api.md#updateWeb3LaunchPerk) | **PUT** /v1/web3/launches/{id}/perks | Replace a launch’s collection perks: &#x60;{ perks: [{ config: { type, ... }, active }] }&#x60;, one per type; a type left out is removed.
[**updateWeb3MarketplaceKey**](Web3Api.md#updateWeb3MarketplaceKey) | **PUT** /v1/web3/marketplace-keys/{marketplace} | Save your own API key for a marketplace (checked against the marketplace first where it can be); stored encrypted.
[**updateWeb3StoreWallet**](Web3Api.md#updateWeb3StoreWallet) | **PATCH** /v1/web3/store-wallets/{walletId} | Turn on or off whether syncing this store wallet adds new NFTs to the store’s inventory (X-Storefront-Id).
[**updateWeb3StoreWalletDefault**](Web3Api.md#updateWeb3StoreWalletDefault) | **PUT** /v1/web3/store-wallets/{walletId}/default | Make a linked wallet the store&#39;s default selling wallet on its network (EVM or Solana).
[**updateWeb3StoreWalletMarketplace**](Web3Api.md#updateWeb3StoreWalletMarketplace) | **PUT** /v1/web3/store-wallets/{walletId}/marketplaces/{marketplace} | Switch one NFT marketplace (opensea, rarible on EVM; magic_eden, tensor on Solana) on or off for a store wallet: &#x60;{ enabled }&#x60;.
[**updateWeb3Wallet**](Web3Api.md#updateWeb3Wallet) | **PATCH** /v1/web3/wallets/{id} | Change a linked wallet: &#x60;autoImport&#x60; (a sync adds new NFTs to inventory; off, it only refreshes the ones there) and &#x60;label&#x60;.


<a name="createWeb3Alert"></a>
# **createWeb3Alert**
> IdResponse createWeb3Alert(createWeb3AlertRequest)

Set a price alert on a token, or on a whole collection without tokenId: you are notified when one is listed at or below &#x60;price&#x60; (the chain&#39;s native coin). Setting it again moves the price.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3AlertRequest : CreateWeb3AlertRequest =  // CreateWeb3AlertRequest | 
try {
    val result : IdResponse = apiInstance.createWeb3Alert(createWeb3AlertRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3Alert")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3Alert")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3AlertRequest** | **CreateWeb3AlertRequest**|  |

### Return type

**IdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3Auction"></a>
# **createWeb3Auction**
> CreateWeb3AuctionResponse createWeb3Auction(createWeb3AuctionRequest)

Start an English auction on a token in your linked wallet: &#x60;reserve&#x60; is the opening bid in the chain&#39;s native coin, &#x60;hours&#x60; its length (1–720). Bids must rise 5%; a late bid extends the end by 10 minutes.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3AuctionRequest : CreateWeb3AuctionRequest =  // CreateWeb3AuctionRequest | 
try {
    val result : CreateWeb3AuctionResponse = apiInstance.createWeb3Auction(createWeb3AuctionRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3Auction")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3Auction")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3AuctionRequest** | **CreateWeb3AuctionRequest**|  |

### Return type

**CreateWeb3AuctionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3AuctionCancel"></a>
# **createWeb3AuctionCancel**
> OkResponse createWeb3AuctionCancel(id)

Call off your auction while it has no bids.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : OkResponse = apiInstance.createWeb3AuctionCancel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3AuctionCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3AuctionCancel")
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

<a name="createWeb3CreatorClaim"></a>
# **createWeb3CreatorClaim**
> CreateWeb3CreatorClaimResponse createWeb3CreatorClaim(createWeb3CreatorClaimRequest)

Claim an EVM collection as its creator: its owner() must be one of your verified wallets. Returns &#x60;{ chain, contract }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3CreatorClaimRequest : CreateWeb3CreatorClaimRequest =  // CreateWeb3CreatorClaimRequest | 
try {
    val result : CreateWeb3CreatorClaimResponse = apiInstance.createWeb3CreatorClaim(createWeb3CreatorClaimRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3CreatorClaim")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3CreatorClaim")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3CreatorClaimRequest** | **CreateWeb3CreatorClaimRequest**|  |

### Return type

**CreateWeb3CreatorClaimResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3Crosslist"></a>
# **createWeb3Crosslist**
> CreateWeb3CrosslistResponse createWeb3Crosslist(createWeb3CrosslistRequest)

Submit signed Seaport listings for several marketplaces at once (crossly, opensea); results per marketplace.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3CrosslistRequest : CreateWeb3CrosslistRequest =  // CreateWeb3CrosslistRequest | 
try {
    val result : CreateWeb3CrosslistResponse = apiInstance.createWeb3Crosslist(createWeb3CrosslistRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3Crosslist")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3Crosslist")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3CrosslistRequest** | **CreateWeb3CrosslistRequest**|  |

### Return type

**CreateWeb3CrosslistResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3DropRemind"></a>
# **createWeb3DropRemind**
> CreateWeb3DropRemindResponse createWeb3DropRemind(id)

Turn the 15-minute reminder for a drop on, or off if it already is. Returns &#x60;{ remindMe }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateWeb3DropRemindResponse = apiInstance.createWeb3DropRemind(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3DropRemind")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3DropRemind")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateWeb3DropRemindResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3Favorite"></a>
# **createWeb3Favorite**
> CreateWeb3FavoriteResponse createWeb3Favorite(createWeb3FavoriteRequest)

Favourite an NFT, or unfavourite it if it already is. Returns &#x60;{ favorited }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3FavoriteRequest : CreateWeb3FavoriteRequest =  // CreateWeb3FavoriteRequest | 
try {
    val result : CreateWeb3FavoriteResponse = apiInstance.createWeb3Favorite(createWeb3FavoriteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3Favorite")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3Favorite")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3FavoriteRequest** | **CreateWeb3FavoriteRequest**|  |

### Return type

**CreateWeb3FavoriteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3Launch"></a>
# **createWeb3Launch**
> ListWeb3LaunchesItem createWeb3Launch(createWeb3LaunchRequest)

Draft a launchpad collection: name, symbol, supply, mint price (wei of the chain’s native currency), schedule, optional holder phase and royalty. Crossly takes 5% of each mint inside the contract.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3LaunchRequest : CreateWeb3LaunchRequest =  // CreateWeb3LaunchRequest | 
try {
    val result : ListWeb3LaunchesItem = apiInstance.createWeb3Launch(createWeb3LaunchRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3Launch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3Launch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3LaunchRequest** | **CreateWeb3LaunchRequest**|  |

### Return type

**ListWeb3LaunchesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3LaunchAirdrop"></a>
# **createWeb3LaunchAirdrop**
> CreateWeb3LaunchAirdropResponse createWeb3LaunchAirdrop(id)

Plan an airdrop (one free NFT each, up to 500) to &#x60;addresses&#x60; and/or the holders of &#x60;holdersOf&#x60;. Returns the transactions for the owner wallet; no payment moves.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateWeb3LaunchAirdropResponse = apiInstance.createWeb3LaunchAirdrop(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3LaunchAirdrop")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3LaunchAirdrop")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateWeb3LaunchAirdropResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3LaunchArt"></a>
# **createWeb3LaunchArt**
> CreateWeb3LaunchArtResponse createWeb3LaunchArt(id)

Append per-token art (image URL, name, traits), up to the supply, before the reveal. Returns &#x60;{ count }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateWeb3LaunchArtResponse = apiInstance.createWeb3LaunchArt(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3LaunchArt")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3LaunchArt")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateWeb3LaunchArtResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3LaunchConfirmDeploy"></a>
# **createWeb3LaunchConfirmDeploy**
> ListWeb3LaunchesItem createWeb3LaunchConfirmDeploy(id)

Confirm a sent deploy transaction: the contract must be the Crossly launch contract with this draft’s settings; it then goes live.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListWeb3LaunchesItem = apiInstance.createWeb3LaunchConfirmDeploy(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3LaunchConfirmDeploy")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3LaunchConfirmDeploy")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListWeb3LaunchesItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3LaunchFollowCreator"></a>
# **createWeb3LaunchFollowCreator**
> CreateWeb3LaunchFollowCreatorResponse createWeb3LaunchFollowCreator(id)

Follow the creator of a launch: their launches are announced to you, and again when each opens. Returns &#x60;{ following }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateWeb3LaunchFollowCreatorResponse = apiInstance.createWeb3LaunchFollowCreator(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3LaunchFollowCreator")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3LaunchFollowCreator")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateWeb3LaunchFollowCreatorResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3LaunchReveal"></a>
# **createWeb3LaunchReveal**
> CreateWeb3LaunchRevealResponse createWeb3LaunchReveal(id)

Reveal the art: one random offset maps every token to its asset for good. Returns &#x60;{ revealedAt }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateWeb3LaunchRevealResponse = apiInstance.createWeb3LaunchReveal(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3LaunchReveal")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3LaunchReveal")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateWeb3LaunchRevealResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3Order"></a>
# **createWeb3Order**
> CreateWeb3OrderResponse createWeb3Order(createWeb3OrderRequest)

Place a signed Seaport 1.6 order (listing, offer or collection offer) in the Crossly book.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3OrderRequest : CreateWeb3OrderRequest =  // CreateWeb3OrderRequest | 
try {
    val result : CreateWeb3OrderResponse = apiInstance.createWeb3Order(createWeb3OrderRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3Order")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3Order")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3OrderRequest** | **CreateWeb3OrderRequest**|  |

### Return type

**CreateWeb3OrderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3OrderCancel"></a>
# **createWeb3OrderCancel**
> OkResponse createWeb3OrderCancel(chain, hash)

Take one of your orders out of the Crossly book.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val hash : kotlin.String = hash_example // kotlin.String | 
try {
    val result : OkResponse = apiInstance.createWeb3OrderCancel(chain, hash)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3OrderCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3OrderCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **hash** | **kotlin.String**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3OrderFulfillmentBatch"></a>
# **createWeb3OrderFulfillmentBatch**
> CreateWeb3OrderFulfillmentBatchResponse createWeb3OrderFulfillmentBatch(createWeb3OrderFulfillmentBatchRequest)

Fulfilments for sweeping several listings in one Seaport transaction; unfillable ones are skipped with a reason.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3OrderFulfillmentBatchRequest : CreateWeb3OrderFulfillmentBatchRequest =  // CreateWeb3OrderFulfillmentBatchRequest | 
try {
    val result : CreateWeb3OrderFulfillmentBatchResponse = apiInstance.createWeb3OrderFulfillmentBatch(createWeb3OrderFulfillmentBatchRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3OrderFulfillmentBatch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3OrderFulfillmentBatch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3OrderFulfillmentBatchRequest** | **CreateWeb3OrderFulfillmentBatchRequest**|  |

### Return type

**CreateWeb3OrderFulfillmentBatchResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3Phygital"></a>
# **createWeb3Phygital**
> CreateWeb3PhygitalResponse createWeb3Phygital(createWeb3PhygitalRequest)

Make an NFT you hold redeemable for one of your physical inventory items.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3PhygitalRequest : CreateWeb3PhygitalRequest =  // CreateWeb3PhygitalRequest | 
try {
    val result : CreateWeb3PhygitalResponse = apiInstance.createWeb3Phygital(createWeb3PhygitalRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3Phygital")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3Phygital")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3PhygitalRequest** | **CreateWeb3PhygitalRequest**|  |

### Return type

**CreateWeb3PhygitalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3PhygitalRedeem"></a>
# **createWeb3PhygitalRedeem**
> CreateWeb3PhygitalRedeemResponse createWeb3PhygitalRedeem(id, createWeb3PhygitalRedeemRequest)

Redeem a phygital you hold (checked on-chain) for its physical item, with a shipping address. Once per phygital.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
val createWeb3PhygitalRedeemRequest : CreateWeb3PhygitalRedeemRequest =  // CreateWeb3PhygitalRedeemRequest | 
try {
    val result : CreateWeb3PhygitalRedeemResponse = apiInstance.createWeb3PhygitalRedeem(id, createWeb3PhygitalRedeemRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3PhygitalRedeem")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3PhygitalRedeem")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createWeb3PhygitalRedeemRequest** | **CreateWeb3PhygitalRedeemRequest**|  |

### Return type

**CreateWeb3PhygitalRedeemResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3PhygitalRedemptionShip"></a>
# **createWeb3PhygitalRedemptionShip**
> OkResponse createWeb3PhygitalRedemptionShip(id, createWeb3PhygitalRedemptionShipRequest)

Mark a redemption shipped with its carrier and tracking number; the redeemer is notified.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
val createWeb3PhygitalRedemptionShipRequest : CreateWeb3PhygitalRedemptionShipRequest =  // CreateWeb3PhygitalRedemptionShipRequest | 
try {
    val result : OkResponse = apiInstance.createWeb3PhygitalRedemptionShip(id, createWeb3PhygitalRedemptionShipRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3PhygitalRedemptionShip")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3PhygitalRedemptionShip")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createWeb3PhygitalRedemptionShipRequest** | **CreateWeb3PhygitalRedemptionShipRequest**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3RaribleDraft"></a>
# **createWeb3RaribleDraft**
> CreateWeb3RaribleDraftResponse createWeb3RaribleDraft(createWeb3RaribleDraftRequest)

Draft a Rarible V2 listing for an NFT in your linked wallet: the EIP-712 order to sign and whether Rarible&#39;s transfer proxy is approved.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3RaribleDraftRequest : CreateWeb3RaribleDraftRequest =  // CreateWeb3RaribleDraftRequest | 
try {
    val result : CreateWeb3RaribleDraftResponse = apiInstance.createWeb3RaribleDraft(createWeb3RaribleDraftRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3RaribleDraft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3RaribleDraft")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3RaribleDraftRequest** | **CreateWeb3RaribleDraftRequest**|  |

### Return type

**CreateWeb3RaribleDraftResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3RaribleListing"></a>
# **createWeb3RaribleListing**
> OrderHashResponse createWeb3RaribleListing(createWeb3RaribleListingRequest)

Submit a signed Rarible V2 listing: the signature is verified, then the order is posted to Rarible and recorded.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3RaribleListingRequest : CreateWeb3RaribleListingRequest =  // CreateWeb3RaribleListingRequest | 
try {
    val result : OrderHashResponse = apiInstance.createWeb3RaribleListing(createWeb3RaribleListingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3RaribleListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3RaribleListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3RaribleListingRequest** | **CreateWeb3RaribleListingRequest**|  |

### Return type

**OrderHashResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaListTx"></a>
# **createWeb3SolanaListTx**
> CreateWeb3SolanaListTxResponse createWeb3SolanaListTx(marketplace, createWeb3SolanaListTxRequest)

Build an unsigned listing transaction on the Crossly book, Tensor or Magic Eden for a Solana NFT in your linked wallet.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val marketplace : kotlin.String = marketplace_example // kotlin.String | 
val createWeb3SolanaListTxRequest : CreateWeb3SolanaListTxRequest =  // CreateWeb3SolanaListTxRequest | 
try {
    val result : CreateWeb3SolanaListTxResponse = apiInstance.createWeb3SolanaListTx(marketplace, createWeb3SolanaListTxRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaListTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaListTx")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketplace** | **kotlin.String**|  | [enum: crossly, tensor, magic_eden]
 **createWeb3SolanaListTxRequest** | **CreateWeb3SolanaListTxRequest**|  |

### Return type

**CreateWeb3SolanaListTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaListing"></a>
# **createWeb3SolanaListing**
> OrderHashResponse createWeb3SolanaListing(marketplace, createWeb3SolanaListingRequest)

Record a Crossly-book, Tensor or Magic Eden listing your wallet sent (read back from the chain first).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val marketplace : kotlin.String = marketplace_example // kotlin.String | 
val createWeb3SolanaListingRequest : CreateWeb3SolanaListingRequest =  // CreateWeb3SolanaListingRequest | 
try {
    val result : OrderHashResponse = apiInstance.createWeb3SolanaListing(marketplace, createWeb3SolanaListingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketplace** | **kotlin.String**|  | [enum: crossly, tensor, magic_eden]
 **createWeb3SolanaListingRequest** | **CreateWeb3SolanaListingRequest**|  |

### Return type

**OrderHashResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaOffer"></a>
# **createWeb3SolanaOffer**
> OrderHashResponse createWeb3SolanaOffer(createWeb3SolanaOfferRequest)

Record a sent bid; it is recorded only once its trade state exists on chain.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3SolanaOfferRequest : CreateWeb3SolanaOfferRequest =  // CreateWeb3SolanaOfferRequest | 
try {
    val result : OrderHashResponse = apiInstance.createWeb3SolanaOffer(createWeb3SolanaOfferRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaOffer")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaOffer")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3SolanaOfferRequest** | **CreateWeb3SolanaOfferRequest**|  |

### Return type

**OrderHashResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaOfferAcceptTx"></a>
# **createWeb3SolanaOfferAcceptTx**
> CreateWeb3SolanaListTxResponse createWeb3SolanaOfferAcceptTx(hash, createWeb3SolanaOfferAcceptTxRequest)

Build the sale into a bid from your linked wallet that holds the NFT (sell + execute_sale, one transaction).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val hash : kotlin.String = hash_example // kotlin.String | 
val createWeb3SolanaOfferAcceptTxRequest : CreateWeb3SolanaOfferAcceptTxRequest =  // CreateWeb3SolanaOfferAcceptTxRequest | 
try {
    val result : CreateWeb3SolanaListTxResponse = apiInstance.createWeb3SolanaOfferAcceptTx(hash, createWeb3SolanaOfferAcceptTxRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaOfferAcceptTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaOfferAcceptTx")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **kotlin.String**|  |
 **createWeb3SolanaOfferAcceptTxRequest** | **CreateWeb3SolanaOfferAcceptTxRequest**|  |

### Return type

**CreateWeb3SolanaListTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaOfferCancelTx"></a>
# **createWeb3SolanaOfferCancelTx**
> CreateWeb3SolanaListTxResponse createWeb3SolanaOfferCancelTx(hash, createWeb3SolanaOfferCancelTxRequest)

Build the cancel of your bid: the SOL your other bids do not need comes back.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val hash : kotlin.String = hash_example // kotlin.String | 
val createWeb3SolanaOfferCancelTxRequest : CreateWeb3SolanaOfferCancelTxRequest =  // CreateWeb3SolanaOfferCancelTxRequest | 
try {
    val result : CreateWeb3SolanaListTxResponse = apiInstance.createWeb3SolanaOfferCancelTx(hash, createWeb3SolanaOfferCancelTxRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaOfferCancelTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaOfferCancelTx")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **kotlin.String**|  |
 **createWeb3SolanaOfferCancelTxRequest** | **CreateWeb3SolanaOfferCancelTxRequest**|  |

### Return type

**CreateWeb3SolanaListTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaOfferConfirm"></a>
# **createWeb3SolanaOfferConfirm**
> CreateWeb3SolanaOfferConfirmResponse createWeb3SolanaOfferConfirm(hash, createWeb3SolanaOfferConfirmRequest)

Apply a sent accept or cancel once the chain shows the bid closed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val hash : kotlin.String = hash_example // kotlin.String | 
val createWeb3SolanaOfferConfirmRequest : CreateWeb3SolanaOfferConfirmRequest =  // CreateWeb3SolanaOfferConfirmRequest | 
try {
    val result : CreateWeb3SolanaOfferConfirmResponse = apiInstance.createWeb3SolanaOfferConfirm(hash, createWeb3SolanaOfferConfirmRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaOfferConfirm")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaOfferConfirm")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **kotlin.String**|  |
 **createWeb3SolanaOfferConfirmRequest** | **CreateWeb3SolanaOfferConfirmRequest**|  |

### Return type

**CreateWeb3SolanaOfferConfirmResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaOfferTx"></a>
# **createWeb3SolanaOfferTx**
> CreateWeb3SolanaOfferTxResponse createWeb3SolanaOfferTx(createWeb3SolanaOfferTxRequest)

Build a bid on a Solana NFT on Crossly&#39;s book for your linked wallet to sign; the SOL goes into your Auction House escrow.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3SolanaOfferTxRequest : CreateWeb3SolanaOfferTxRequest =  // CreateWeb3SolanaOfferTxRequest | 
try {
    val result : CreateWeb3SolanaOfferTxResponse = apiInstance.createWeb3SolanaOfferTx(createWeb3SolanaOfferTxRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaOfferTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaOfferTx")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3SolanaOfferTxRequest** | **CreateWeb3SolanaOfferTxRequest**|  |

### Return type

**CreateWeb3SolanaOfferTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaOrderBuyTx"></a>
# **createWeb3SolanaOrderBuyTx**
> CreateWeb3SolanaOrderBuyTxResponse createWeb3SolanaOrderBuyTx(hash, createWeb3SolanaOrderBuyTxRequest)

Build the unsigned transaction that buys a Solana listing (price capped at the listed price).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val hash : kotlin.String = hash_example // kotlin.String | 
val createWeb3SolanaOrderBuyTxRequest : CreateWeb3SolanaOrderBuyTxRequest =  // CreateWeb3SolanaOrderBuyTxRequest | 
try {
    val result : CreateWeb3SolanaOrderBuyTxResponse = apiInstance.createWeb3SolanaOrderBuyTx(hash, createWeb3SolanaOrderBuyTxRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaOrderBuyTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaOrderBuyTx")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **kotlin.String**|  |
 **createWeb3SolanaOrderBuyTxRequest** | **CreateWeb3SolanaOrderBuyTxRequest**|  |

### Return type

**CreateWeb3SolanaOrderBuyTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaOrderConfirm"></a>
# **createWeb3SolanaOrderConfirm**
> CreateWeb3SolanaOfferConfirmResponse createWeb3SolanaOrderConfirm(hash, createWeb3SolanaOrderConfirmRequest)

Apply a sent Solana buy or delist to the book (the transaction is read back from the chain).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val hash : kotlin.String = hash_example // kotlin.String | 
val createWeb3SolanaOrderConfirmRequest : CreateWeb3SolanaOrderConfirmRequest =  // CreateWeb3SolanaOrderConfirmRequest | 
try {
    val result : CreateWeb3SolanaOfferConfirmResponse = apiInstance.createWeb3SolanaOrderConfirm(hash, createWeb3SolanaOrderConfirmRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaOrderConfirm")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaOrderConfirm")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **kotlin.String**|  |
 **createWeb3SolanaOrderConfirmRequest** | **CreateWeb3SolanaOrderConfirmRequest**|  |

### Return type

**CreateWeb3SolanaOfferConfirmResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaOrderDelistTx"></a>
# **createWeb3SolanaOrderDelistTx**
> CreateWeb3SolanaListTxResponse createWeb3SolanaOrderDelistTx(hash, createWeb3SolanaOfferCancelTxRequest)

Build the unsigned transaction that takes your Solana listing down.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val hash : kotlin.String = hash_example // kotlin.String | 
val createWeb3SolanaOfferCancelTxRequest : CreateWeb3SolanaOfferCancelTxRequest =  // CreateWeb3SolanaOfferCancelTxRequest | 
try {
    val result : CreateWeb3SolanaListTxResponse = apiInstance.createWeb3SolanaOrderDelistTx(hash, createWeb3SolanaOfferCancelTxRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaOrderDelistTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaOrderDelistTx")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **kotlin.String**|  |
 **createWeb3SolanaOfferCancelTxRequest** | **CreateWeb3SolanaOfferCancelTxRequest**|  |

### Return type

**CreateWeb3SolanaListTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3SolanaTensorBidAcceptTx"></a>
# **createWeb3SolanaTensorBidAcceptTx**
> CreateWeb3SolanaTensorBidPlaceTxResponse createWeb3SolanaTensorBidAcceptTx()

Build the transaction that sells your NFT into a Tensor bid, never below &#x60;minLamports&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : CreateWeb3SolanaTensorBidPlaceTxResponse = apiInstance.createWeb3SolanaTensorBidAcceptTx()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaTensorBidAcceptTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaTensorBidAcceptTx")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateWeb3SolanaTensorBidPlaceTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3SolanaTensorBidCancelTx"></a>
# **createWeb3SolanaTensorBidCancelTx**
> CreateWeb3SolanaTensorBidPlaceTxResponse createWeb3SolanaTensorBidCancelTx()

Build the transaction that cancels your Tensor bid.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : CreateWeb3SolanaTensorBidPlaceTxResponse = apiInstance.createWeb3SolanaTensorBidCancelTx()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaTensorBidCancelTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaTensorBidCancelTx")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateWeb3SolanaTensorBidPlaceTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3SolanaTensorBidConfirm"></a>
# **createWeb3SolanaTensorBidConfirm**
> CreateWeb3SolanaTensorBidConfirmResponse createWeb3SolanaTensorBidConfirm()

After your wallet’s Tensor transaction confirms: &#x60;action&#x60; place, cancel or accept, with its &#x60;signature&#x60; and the &#x60;wallet&#x60; that signed. Checked on chain, then recorded in your Activity. Accept needs listings:write; place and cancel need buyer:offers:write.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : CreateWeb3SolanaTensorBidConfirmResponse = apiInstance.createWeb3SolanaTensorBidConfirm()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaTensorBidConfirm")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaTensorBidConfirm")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateWeb3SolanaTensorBidConfirmResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3SolanaTensorBidPlaceTx"></a>
# **createWeb3SolanaTensorBidPlaceTx**
> CreateWeb3SolanaTensorBidPlaceTxResponse createWeb3SolanaTensorBidPlaceTx()

Build a Tensor collection bid (or trait bid with &#x60;trait&#x60;) for your Solana wallet to sign. Price in lamports.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : CreateWeb3SolanaTensorBidPlaceTxResponse = apiInstance.createWeb3SolanaTensorBidPlaceTx()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3SolanaTensorBidPlaceTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3SolanaTensorBidPlaceTx")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateWeb3SolanaTensorBidPlaceTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3StakingStake"></a>
# **createWeb3StakingStake**
> CreateWeb3StakingStakeResponse createWeb3StakingStake()

Lock earned CBX (&#x60;baseUnits&#x60;, a string) into the best tier it reaches. 409 while a stake or unstake is in progress.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : CreateWeb3StakingStakeResponse = apiInstance.createWeb3StakingStake()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3StakingStake")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3StakingStake")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateWeb3StakingStakeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3StakingUnstake"></a>
# **createWeb3StakingUnstake**
> CreateWeb3StakingUnstakeResponse createWeb3StakingUnstake()

Start unstaking: the earn boost stops now, the tokens release when the tier’s cooldown ends. Returns &#x60;{ unlocksAt, cooldownDays }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : CreateWeb3StakingUnstakeResponse = apiInstance.createWeb3StakingUnstake()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3StakingUnstake")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3StakingUnstake")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateWeb3StakingUnstakeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3StoreWallet"></a>
# **createWeb3StoreWallet**
> CreateWeb3StoreWalletResponse createWeb3StoreWallet(createWeb3StoreWalletRequest)

Link one of your verified wallets to the store so it sells NFTs from it and is paid into it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3StoreWalletRequest : CreateWeb3StoreWalletRequest =  // CreateWeb3StoreWalletRequest | 
try {
    val result : CreateWeb3StoreWalletResponse = apiInstance.createWeb3StoreWallet(createWeb3StoreWalletRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3StoreWallet")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3StoreWallet")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3StoreWalletRequest** | **CreateWeb3StoreWalletRequest**|  |

### Return type

**CreateWeb3StoreWalletResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3StoreWalletChallenge"></a>
# **createWeb3StoreWalletChallenge**
> CreateWeb3WalletChallengeResponse createWeb3StoreWalletChallenge(createWeb3WalletChallengeRequest)

Start adding a selling wallet to the store: the message the wallet signs.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3WalletChallengeRequest : CreateWeb3WalletChallengeRequest =  // CreateWeb3WalletChallengeRequest | 
try {
    val result : CreateWeb3WalletChallengeResponse = apiInstance.createWeb3StoreWalletChallenge(createWeb3WalletChallengeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3StoreWalletChallenge")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3StoreWalletChallenge")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3WalletChallengeRequest** | **CreateWeb3WalletChallengeRequest**|  |

### Return type

**CreateWeb3WalletChallengeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3StoreWalletImport"></a>
# **createWeb3StoreWalletImport**
> CreateWeb3WalletImportResponse createWeb3StoreWalletImport(walletId, createWeb3StoreWalletImportRequest)

Add picked NFTs (&#x60;tokens: [{ chain, contract, tokenId }]&#x60;) from a store wallet to inventory.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val walletId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createWeb3StoreWalletImportRequest : CreateWeb3StoreWalletImportRequest =  // CreateWeb3StoreWalletImportRequest | 
try {
    val result : CreateWeb3WalletImportResponse = apiInstance.createWeb3StoreWalletImport(walletId, createWeb3StoreWalletImportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3StoreWalletImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3StoreWalletImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **walletId** | **java.util.UUID**|  |
 **createWeb3StoreWalletImportRequest** | **CreateWeb3StoreWalletImportRequest**|  |

### Return type

**CreateWeb3WalletImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3StoreWalletSync"></a>
# **createWeb3StoreWalletSync**
> CreateWeb3StoreWalletSyncResponse createWeb3StoreWalletSync(walletId)

Sync a store wallet: refresh its NFTs in inventory; new ones are added when the store&#39;s link auto-imports.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val walletId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateWeb3StoreWalletSyncResponse = apiInstance.createWeb3StoreWalletSync(walletId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3StoreWalletSync")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3StoreWalletSync")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **walletId** | **java.util.UUID**|  |

### Return type

**CreateWeb3StoreWalletSyncResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3StoreWalletVerify"></a>
# **createWeb3StoreWalletVerify**
> CreateWeb3StoreWalletResponse createWeb3StoreWalletVerify(createWeb3StoreWalletVerifyRequest)

Finish adding a selling wallet: verify its signature and link it to the store.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3StoreWalletVerifyRequest : CreateWeb3StoreWalletVerifyRequest =  // CreateWeb3StoreWalletVerifyRequest | 
try {
    val result : CreateWeb3StoreWalletResponse = apiInstance.createWeb3StoreWalletVerify(createWeb3StoreWalletVerifyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3StoreWalletVerify")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3StoreWalletVerify")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3StoreWalletVerifyRequest** | **CreateWeb3StoreWalletVerifyRequest**|  |

### Return type

**CreateWeb3StoreWalletResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3TokenRefresh"></a>
# **createWeb3TokenRefresh**
> CreateWeb3TokenRefreshResponse createWeb3TokenRefresh(chain, contract, tokenId)

Re-read a token&#39;s metadata from the chain&#39;s provider (name, traits, image — a new image is copied to Crossly&#39;s CDN). Once per token per 10 minutes.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val tokenId : kotlin.String = tokenId_example // kotlin.String | 
try {
    val result : CreateWeb3TokenRefreshResponse = apiInstance.createWeb3TokenRefresh(chain, contract, tokenId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3TokenRefresh")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3TokenRefresh")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |
 **tokenId** | **kotlin.String**|  |

### Return type

**CreateWeb3TokenRefreshResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3Transaction"></a>
# **createWeb3Transaction**
> CreateWeb3TransactionResponse createWeb3Transaction(createWeb3TransactionRequest)

Apply a Seaport transaction&#39;s fills and cancels to the Crossly book (read from the receipt).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3TransactionRequest : CreateWeb3TransactionRequest =  // CreateWeb3TransactionRequest | 
try {
    val result : CreateWeb3TransactionResponse = apiInstance.createWeb3Transaction(createWeb3TransactionRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3Transaction")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3Transaction")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3TransactionRequest** | **CreateWeb3TransactionRequest**|  |

### Return type

**CreateWeb3TransactionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3WalletChallenge"></a>
# **createWeb3WalletChallenge**
> CreateWeb3WalletChallengeResponse createWeb3WalletChallenge(createWeb3WalletChallengeRequest)

Start linking a wallet: returns the message the wallet must sign.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3WalletChallengeRequest : CreateWeb3WalletChallengeRequest =  // CreateWeb3WalletChallengeRequest | 
try {
    val result : CreateWeb3WalletChallengeResponse = apiInstance.createWeb3WalletChallenge(createWeb3WalletChallengeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3WalletChallenge")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3WalletChallenge")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3WalletChallengeRequest** | **CreateWeb3WalletChallengeRequest**|  |

### Return type

**CreateWeb3WalletChallengeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createWeb3WalletImport"></a>
# **createWeb3WalletImport**
> CreateWeb3WalletImportResponse createWeb3WalletImport(id)

Add picked NFTs (&#x60;tokens&#x60;: chain, contract, tokenId; up to 200) from a linked wallet to inventory. Tokens the wallet does not hold are counted in &#x60;notInWallet&#x60;, never added.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateWeb3WalletImportResponse = apiInstance.createWeb3WalletImport(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3WalletImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3WalletImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateWeb3WalletImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3WalletSync"></a>
# **createWeb3WalletSync**
> CreateWeb3WalletSyncResponse createWeb3WalletSync(id)

Import a linked wallet&#39;s NFTs into inventory; archives ones that have left the wallet.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateWeb3WalletSyncResponse = apiInstance.createWeb3WalletSync(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3WalletSync")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3WalletSync")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateWeb3WalletSyncResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createWeb3WalletVerify"></a>
# **createWeb3WalletVerify**
> CreateWeb3WalletVerifyResponse createWeb3WalletVerify(createWeb3WalletVerifyRequest)

Finish linking a wallet with its signature over the challenge message.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val createWeb3WalletVerifyRequest : CreateWeb3WalletVerifyRequest =  // CreateWeb3WalletVerifyRequest | 
try {
    val result : CreateWeb3WalletVerifyResponse = apiInstance.createWeb3WalletVerify(createWeb3WalletVerifyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#createWeb3WalletVerify")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#createWeb3WalletVerify")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createWeb3WalletVerifyRequest** | **CreateWeb3WalletVerifyRequest**|  |

### Return type

**CreateWeb3WalletVerifyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteWeb3Alert"></a>
# **deleteWeb3Alert**
> OkResponse deleteWeb3Alert(id)

Delete a price alert.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : OkResponse = apiInstance.deleteWeb3Alert(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#deleteWeb3Alert")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#deleteWeb3Alert")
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

<a name="deleteWeb3HolderPerk"></a>
# **deleteWeb3HolderPerk**
> OkResponse deleteWeb3HolderPerk(id)

DEPRECATED: use /api/v1/discounts/holders/:id. Remove a Collection holders deal. Returns &#x60;{ ok }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : OkResponse = apiInstance.deleteWeb3HolderPerk(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#deleteWeb3HolderPerk")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#deleteWeb3HolderPerk")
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

<a name="deleteWeb3Launch"></a>
# **deleteWeb3Launch**
> OkResponse deleteWeb3Launch(id)

Delete a launch draft that never went live. Returns &#x60;{ ok }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : OkResponse = apiInstance.deleteWeb3Launch(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#deleteWeb3Launch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#deleteWeb3Launch")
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

<a name="deleteWeb3LaunchFollowCreator"></a>
# **deleteWeb3LaunchFollowCreator**
> CreateWeb3LaunchFollowCreatorResponse deleteWeb3LaunchFollowCreator(id)

Stop following the creator of a launch. Returns &#x60;{ following }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateWeb3LaunchFollowCreatorResponse = apiInstance.deleteWeb3LaunchFollowCreator(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#deleteWeb3LaunchFollowCreator")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#deleteWeb3LaunchFollowCreator")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateWeb3LaunchFollowCreatorResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteWeb3LaunchPerk"></a>
# **deleteWeb3LaunchPerk**
> OkResponse deleteWeb3LaunchPerk(id)

Remove every collection perk of a launch. Returns &#x60;{ ok }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : OkResponse = apiInstance.deleteWeb3LaunchPerk(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#deleteWeb3LaunchPerk")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#deleteWeb3LaunchPerk")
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

<a name="deleteWeb3MarketplaceKey"></a>
# **deleteWeb3MarketplaceKey**
> deleteWeb3MarketplaceKey(marketplace)

Remove your own key for a marketplace; Crossly&#39;s key is used again.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val marketplace : kotlin.String = marketplace_example // kotlin.String | 
try {
    apiInstance.deleteWeb3MarketplaceKey(marketplace)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#deleteWeb3MarketplaceKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#deleteWeb3MarketplaceKey")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketplace** | **kotlin.String**|  | [enum: opensea, tensor, magic_eden, rarible]

### Return type

null (empty response body)

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteWeb3StoreWallet"></a>
# **deleteWeb3StoreWallet**
> deleteWeb3StoreWallet(walletId)

Stop the store selling from a wallet (the wallet and its other stores are unaffected).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val walletId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    apiInstance.deleteWeb3StoreWallet(walletId)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#deleteWeb3StoreWallet")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#deleteWeb3StoreWallet")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **walletId** | **java.util.UUID**|  |

### Return type

null (empty response body)

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteWeb3Wallet"></a>
# **deleteWeb3Wallet**
> OkResponse deleteWeb3Wallet(id)

Unlink a wallet. Its NFTs stay in inventory but stop syncing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : OkResponse = apiInstance.deleteWeb3Wallet(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#deleteWeb3Wallet")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#deleteWeb3Wallet")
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

<a name="getWeb3Auction"></a>
# **getWeb3Auction**
> GetWeb3AuctionResponse getWeb3Auction(chain, contract, tokenId)

A token&#39;s live (or latest) auction: reserve, end, top bid, bid count and the minimum next bid.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val tokenId : kotlin.String = tokenId_example // kotlin.String | 
try {
    val result : GetWeb3AuctionResponse = apiInstance.getWeb3Auction(chain, contract, tokenId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Auction")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Auction")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |
 **tokenId** | **kotlin.String**|  |

### Return type

**GetWeb3AuctionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Balance"></a>
# **getWeb3Balance**
> GetWeb3BalanceResponse getWeb3Balance()

Every CBX you have, in one read, with the three balances kept apart.

&#x60;credit&#x60;: EARNED (withdrawable once matured; &#x60;withdrawableBaseUnits&#x60; is earned minus anything staked) and GRANTED (in-platform spend only, never withdrawable). &#x60;connected&#x60;: headroom on your connected-wallet delegation, a ceiling on what Crossly may pull, never a balance. &#x60;wallets&#x60;: each linked wallet with its own on-chain CBX (&#x60;status&#x60; read / not_solana / not_live / unavailable). &#x60;totals.allBaseUnits&#x60; is credit + wallets and never adds the delegation headroom. Amounts are base-unit strings (&#x60;decimals&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : GetWeb3BalanceResponse = apiInstance.getWeb3Balance()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Balance")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Balance")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetWeb3BalanceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Browse"></a>
# **getWeb3Browse**
> GetWeb3BrowseResponse getWeb3Browse(chain, category)

The Web3 directory&#39;s categories and chains, with how many collections each holds.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val category : kotlin.String = category_example // kotlin.String | 
try {
    val result : GetWeb3BrowseResponse = apiInstance.getWeb3Browse(chain, category)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Browse")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Browse")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **category** | **kotlin.String**|  | [optional] [enum: pfps, art, gaming, memberships, music, photography, sports-collectibles, physical-collectibles, virtual-worlds, domains]

### Return type

**GetWeb3BrowseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Collection"></a>
# **getWeb3Collection**
> GetWeb3CollectionResponse getWeb3Collection(chain, contract)

A collection: metadata and Crossly stats (floor, listed, volume, best collection offer).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
try {
    val result : GetWeb3CollectionResponse = apiInstance.getWeb3Collection(chain, contract)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Collection")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Collection")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |

### Return type

**GetWeb3CollectionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3CollectionDepth"></a>
# **getWeb3CollectionDepth**
> GetWeb3CollectionDepthResponse getWeb3CollectionDepth(chain, contract)

A collection&#39;s Crossly order book by price level — asks cheapest first, bids dearest first, with running totals — and the floor of every trait value.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
try {
    val result : GetWeb3CollectionDepthResponse = apiInstance.getWeb3CollectionDepth(chain, contract)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3CollectionDepth")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3CollectionDepth")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |

### Return type

**GetWeb3CollectionDepthResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3CollectionInsight"></a>
# **getWeb3CollectionInsight**
> GetWeb3CollectionInsightResponse getWeb3CollectionInsight(chain, contract)

On-chain insights for a collection: holders, trait counts across the whole collection, recent transfers and a 30-day activity series.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
try {
    val result : GetWeb3CollectionInsightResponse = apiInstance.getWeb3CollectionInsight(chain, contract)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3CollectionInsight")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3CollectionInsight")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |

### Return type

**GetWeb3CollectionInsightResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3CollectionItem"></a>
# **getWeb3CollectionItem**
> GetWeb3CollectionItemResponse getWeb3CollectionItem(chain, contract, offset, limit, q, sort, trait, listed, pageKey)

A collection&#39;s NFTs: filter by traits (repeat trait&#x3D;Type:Value; OR within a type, AND across), search by name or token id, sort by id, rarity or Crossly price. Whole-collection once indexed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val offset : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val q : kotlin.String = q_example // kotlin.String | 
val sort : kotlin.String = sort_example // kotlin.String | 
val trait : kotlin.String = trait_example // kotlin.String | 
val listed : kotlin.Boolean = true // kotlin.Boolean | 
val pageKey : kotlin.String = pageKey_example // kotlin.String | 
try {
    val result : GetWeb3CollectionItemResponse = apiInstance.getWeb3CollectionItem(chain, contract, offset, limit, q, sort, trait, listed, pageKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3CollectionItem")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3CollectionItem")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |
 **offset** | **java.math.BigDecimal**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **q** | **kotlin.String**|  | [optional]
 **sort** | **kotlin.String**|  | [optional] [enum: id, price, rarity]
 **trait** | **kotlin.String**|  | [optional]
 **listed** | **kotlin.Boolean**|  | [optional]
 **pageKey** | **kotlin.String**|  | [optional]

### Return type

**GetWeb3CollectionItemResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3CollectionTrait"></a>
# **getWeb3CollectionTrait**
> GetWeb3CollectionTraitResponse getWeb3CollectionTrait(chain, contract)

Every trait type and value in a collection, with how many tokens have each.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
try {
    val result : GetWeb3CollectionTraitResponse = apiInstance.getWeb3CollectionTrait(chain, contract)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3CollectionTrait")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3CollectionTrait")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |

### Return type

**GetWeb3CollectionTraitResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3CollectionTraitToken"></a>
# **getWeb3CollectionTraitToken**
> GetWeb3CollectionTraitTokenResponse getWeb3CollectionTraitToken(chain, contract, type, `value`)

Token ids in a collection with one trait — what a trait offer commits to.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val type : kotlin.String = type_example // kotlin.String | 
val `value` : kotlin.String = `value`_example // kotlin.String | 
try {
    val result : GetWeb3CollectionTraitTokenResponse = apiInstance.getWeb3CollectionTraitToken(chain, contract, type, `value`)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3CollectionTraitToken")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3CollectionTraitToken")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |
 **type** | **kotlin.String**|  |
 **&#x60;value&#x60;** | **kotlin.String**|  |

### Return type

**GetWeb3CollectionTraitTokenResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Collector"></a>
# **getWeb3Collector**
> GetWeb3CollectorResponse getWeb3Collector()

Your collector perks: how many different NFTs you bought through Crossly, your Collector pin tier, relist rewards paid, and each NFT you still hold with the Bought on Crossly mark.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : GetWeb3CollectorResponse = apiInstance.getWeb3Collector()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Collector")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Collector")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetWeb3CollectorResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Creator"></a>
# **getWeb3Creator**
> GetWeb3CreatorResponse getWeb3Creator(chain, contract)

A collection’s creator dashboard: sales by marketplace and day, estimated royalties, holders, and for a launch the mint revenue and what is waiting to be withdrawn (wei of the chain’s native currency).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
try {
    val result : GetWeb3CreatorResponse = apiInstance.getWeb3Creator(chain, contract)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Creator")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Creator")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |

### Return type

**GetWeb3CreatorResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3CrosslistQuote"></a>
# **getWeb3CrosslistQuote**
> GetWeb3CrosslistQuoteResponse getWeb3CrosslistQuote(chain, contract, tokenId)

Each marketplace&#39;s terms for listing a token: Crossly fee, OpenSea required fees and zone, Tensor availability.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val tokenId : kotlin.String = tokenId_example // kotlin.String | 
try {
    val result : GetWeb3CrosslistQuoteResponse = apiInstance.getWeb3CrosslistQuote(chain, contract, tokenId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3CrosslistQuote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3CrosslistQuote")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  | [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **contract** | **kotlin.String**|  |
 **tokenId** | **kotlin.String**|  |

### Return type

**GetWeb3CrosslistQuoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Featured"></a>
# **getWeb3Featured**
> GetWeb3FeaturedResponse getWeb3Featured()

The NFT home&#39;s featured collections: chosen by Crossly, else the hottest.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : GetWeb3FeaturedResponse = apiInstance.getWeb3Featured()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Featured")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Featured")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetWeb3FeaturedResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Inventory"></a>
# **getWeb3Inventory**
> GetWeb3InventoryResponse getWeb3Inventory(itemId)

The NFT behind an inventory item: its token, wallet, and open listings on every marketplace (null if it is not an NFT).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val itemId : kotlin.String = itemId_example // kotlin.String | 
try {
    val result : GetWeb3InventoryResponse = apiInstance.getWeb3Inventory(itemId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Inventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Inventory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **itemId** | **kotlin.String**|  |

### Return type

**GetWeb3InventoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3LaunchAllowlistRootTx"></a>
# **getWeb3LaunchAllowlistRootTx**
> GetWeb3LaunchAllowlistRootTxResponse getWeb3LaunchAllowlistRootTx(id)

The setAllowlistRoot transaction for the allowlist Crossly holds (EVM, live): &#x60;{ chain, from, to, data }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetWeb3LaunchAllowlistRootTxResponse = apiInstance.getWeb3LaunchAllowlistRootTx(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3LaunchAllowlistRootTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3LaunchAllowlistRootTx")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetWeb3LaunchAllowlistRootTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3LaunchDeployTx"></a>
# **getWeb3LaunchDeployTx**
> GetWeb3LaunchDeployTxResponse getWeb3LaunchDeployTx(id)

The contract-creation transaction for the draft: send it from the owner wallet, then confirm it. Returns &#x60;{ chain, from, data }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetWeb3LaunchDeployTxResponse = apiInstance.getWeb3LaunchDeployTx(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3LaunchDeployTx")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3LaunchDeployTx")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetWeb3LaunchDeployTxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3LaunchStat"></a>
# **getWeb3LaunchStat**
> GetWeb3LaunchStatResponse getWeb3LaunchStat(id)

A launch’s phase timeline, mint progress, proceeds (gross, Crossly’s cut, yours; airdrops excluded), allowlist and art counts, and recent mints.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetWeb3LaunchStatResponse = apiInstance.getWeb3LaunchStat(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3LaunchStat")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3LaunchStat")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetWeb3LaunchStatResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3LaunchTool"></a>
# **getWeb3LaunchTool**
> GetWeb3LaunchToolResponse getWeb3LaunchTool(id)

A launch’s creator tools: allowlist size and root (and whether the contract has it yet), uploaded art and reveal, supply minted.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetWeb3LaunchToolResponse = apiInstance.getWeb3LaunchTool(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3LaunchTool")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3LaunchTool")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetWeb3LaunchToolResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3OrderFulfillment"></a>
# **getWeb3OrderFulfillment**
> GetWeb3OrderFulfillmentResponse getWeb3OrderFulfillment(chain, hash, tokenId)

The signed order a taker passes to Seaport, after re-checking it can still fill.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val hash : kotlin.String = hash_example // kotlin.String | 
val tokenId : kotlin.String = tokenId_example // kotlin.String | 
try {
    val result : GetWeb3OrderFulfillmentResponse = apiInstance.getWeb3OrderFulfillment(chain, hash, tokenId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3OrderFulfillment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3OrderFulfillment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **hash** | **kotlin.String**|  |
 **tokenId** | **kotlin.String**|  | [optional]

### Return type

**GetWeb3OrderFulfillmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Phygital"></a>
# **getWeb3Phygital**
> GetWeb3PhygitalResponse getWeb3Phygital(chain, contract, tokenId)

A token&#39;s phygital: the physical item it can be redeemed for, and whether it has been.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val tokenId : kotlin.String = tokenId_example // kotlin.String | 
try {
    val result : GetWeb3PhygitalResponse = apiInstance.getWeb3Phygital(chain, contract, tokenId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Phygital")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Phygital")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |
 **tokenId** | **kotlin.String**|  |

### Return type

**GetWeb3PhygitalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Phygital2"></a>
# **getWeb3Phygital2**
> GetWeb3Phygital2Response getWeb3Phygital2()

Phygitals you linked (with each redemption and its shipping address) and ones you redeemed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : GetWeb3Phygital2Response = apiInstance.getWeb3Phygital2()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Phygital2")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Phygital2")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetWeb3Phygital2Response**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Portfolio"></a>
# **getWeb3Portfolio**
> GetWeb3PortfolioResponse getWeb3Portfolio()

Your NFTs with value (Crossly floor, else recent sales) and cost (what a linked wallet paid), realised sales, and USD totals at each day’s coin price.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : GetWeb3PortfolioResponse = apiInstance.getWeb3Portfolio()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Portfolio")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Portfolio")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetWeb3PortfolioResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3PortfolioTax"></a>
# **getWeb3PortfolioTax**
> GetWeb3PortfolioTaxResponse getWeb3PortfolioTax(year)

One calendar year of NFT disposals from your linked wallets as CSV text: acquired, sold, proceeds, cost basis, gain (coin and USD).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val year : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : GetWeb3PortfolioTaxResponse = apiInstance.getWeb3PortfolioTax(year)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3PortfolioTax")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3PortfolioTax")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **java.math.BigDecimal**|  |

### Return type

**GetWeb3PortfolioTaxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Profile"></a>
# **getWeb3Profile**
> GetWeb3ProfileResponse getWeb3Profile(address)

A wallet&#39;s public profile: NFTs held, open Crossly listings, and activity.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val address : kotlin.String = address_example // kotlin.String | 
try {
    val result : GetWeb3ProfileResponse = apiInstance.getWeb3Profile(address)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Profile")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Profile")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **address** | **kotlin.String**|  |

### Return type

**GetWeb3ProfileResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Resolve"></a>
# **getWeb3Resolve**
> GetWeb3ResolveResponse getWeb3Resolve(chain, slug)

A collection&#39;s chain and contract from its readable URL slug (e.g. eth / boredapeyachtclub).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val slug : kotlin.String = slug_example // kotlin.String | 
try {
    val result : GetWeb3ResolveResponse = apiInstance.getWeb3Resolve(chain, slug)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Resolve")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Resolve")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **slug** | **kotlin.String**|  |

### Return type

**GetWeb3ResolveResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3SolanaCollectionTensorBid"></a>
# **getWeb3SolanaCollectionTensorBid**
> GetWeb3SolanaCollectionTensorBidResponse getWeb3SolanaCollectionTensorBid(collection)

A Solana collection’s Tensor bids (collection-wide and by trait), best first; price in lamports. Needs your Tensor key.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val collection : kotlin.String = collection_example // kotlin.String | 
try {
    val result : GetWeb3SolanaCollectionTensorBidResponse = apiInstance.getWeb3SolanaCollectionTensorBid(collection)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3SolanaCollectionTensorBid")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3SolanaCollectionTensorBid")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **collection** | **kotlin.String**|  |

### Return type

**GetWeb3SolanaCollectionTensorBidResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Staking"></a>
# **getWeb3Staking**
> GetWeb3StakingResponse getWeb3Staking()

Your CBX stake: what is locked, its tier, the tier ladder and your past positions.

A stake locks EARNED CBX; it moves nothing and pays no yield. Each tier buys a withdrawal-fee discount and an earn-rate boost on future purchases, and has a cooldown before an unstake releases.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : GetWeb3StakingResponse = apiInstance.getWeb3Staking()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Staking")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Staking")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetWeb3StakingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3StoreWalletHolding"></a>
# **getWeb3StoreWalletHolding**
> GetWeb3WalletHoldingResponse getWeb3StoreWalletHolding(walletId)

What a store wallet holds (chain + contract + token id), each marked in-inventory or not.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val walletId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetWeb3WalletHoldingResponse = apiInstance.getWeb3StoreWalletHolding(walletId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3StoreWalletHolding")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3StoreWalletHolding")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **walletId** | **java.util.UUID**|  |

### Return type

**GetWeb3WalletHoldingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3StoreWalletNft"></a>
# **getWeb3StoreWalletNft**
> GetWeb3StoreWalletNftResponse getWeb3StoreWalletNft()

The store&#39;s Crossly NFTs: plots (deeds and leases), streets its owner founded and vault receipt tokens in its wallets, with the wallets a plot purchase and a receipt export use.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : GetWeb3StoreWalletNftResponse = apiInstance.getWeb3StoreWalletNft()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3StoreWalletNft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3StoreWalletNft")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetWeb3StoreWalletNftResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3Token"></a>
# **getWeb3Token**
> GetWeb3TokenResponse getWeb3Token(chain, contract, tokenId)

One NFT: metadata, traits, owner, open listings and offers, activity.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val tokenId : kotlin.String = tokenId_example // kotlin.String | 
try {
    val result : GetWeb3TokenResponse = apiInstance.getWeb3Token(chain, contract, tokenId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3Token")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3Token")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |
 **tokenId** | **kotlin.String**|  |

### Return type

**GetWeb3TokenResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getWeb3WalletHolding"></a>
# **getWeb3WalletHolding**
> GetWeb3WalletHoldingResponse getWeb3WalletHolding(id)

What a linked wallet holds right now, each NFT marked &#x60;inInventory&#x60; or not. Reads the chain; writes nothing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetWeb3WalletHoldingResponse = apiInstance.getWeb3WalletHolding(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#getWeb3WalletHolding")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#getWeb3WalletHolding")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetWeb3WalletHoldingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Activity"></a>
# **listWeb3Activity**
> ListWeb3ActivityResponse listWeb3Activity(chain, contract, tokenId, limit)

Listings, offers, sales and cancels in the Crossly book, newest first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val tokenId : kotlin.String = tokenId_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListWeb3ActivityResponse = apiInstance.listWeb3Activity(chain, contract, tokenId, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Activity")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Activity")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **contract** | **kotlin.String**|  | [optional]
 **tokenId** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListWeb3ActivityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Alerts"></a>
# **listWeb3Alerts**
> ListWeb3AlertsResponse listWeb3Alerts()

Your NFT price alerts, with the cheapest open Crossly listing each one covers now.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3AlertsResponse = apiInstance.listWeb3Alerts()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Alerts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Alerts")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3AlertsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Approvals"></a>
# **listWeb3Approvals**
> ListWeb3ApprovalsResponse listWeb3Approvals()

Your collections the OpenSea conduit is approved to move, per linked wallet.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3ApprovalsResponse = apiInstance.listWeb3Approvals()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Approvals")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Approvals")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3ApprovalsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Auctions"></a>
# **listWeb3Auctions**
> ListWeb3AuctionsResponse listWeb3Auctions(chain, limit)

Live English auctions on the Crossly book, ending soonest first, each with its top bid and the least the next bid can be.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListWeb3AuctionsResponse = apiInstance.listWeb3Auctions(chain, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Auctions")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Auctions")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListWeb3AuctionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3BrowseCollections"></a>
# **listWeb3BrowseCollections**
> ListWeb3BrowseCollectionsResponse listWeb3BrowseCollections(chain, category, q, sort, listed, verified, floorMin, floorMax, limit, offset)

Browse NFT collections by chain, category and name; sort hot (Crossly sales, listings, favourites), new, volume, floor or name.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val category : kotlin.String = category_example // kotlin.String | 
val q : kotlin.String = q_example // kotlin.String | 
val sort : kotlin.String = sort_example // kotlin.String | 
val listed : kotlin.Boolean = true // kotlin.Boolean | 
val verified : kotlin.Boolean = true // kotlin.Boolean | 
val floorMin : kotlin.String = floorMin_example // kotlin.String | Floor range in the chosen chain's native coin, e.g. 0.5 (ETH); ignored without a chain.
val floorMax : kotlin.String = floorMax_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val offset : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListWeb3BrowseCollectionsResponse = apiInstance.listWeb3BrowseCollections(chain, category, q, sort, listed, verified, floorMin, floorMax, limit, offset)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3BrowseCollections")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3BrowseCollections")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **category** | **kotlin.String**|  | [optional] [enum: pfps, art, gaming, memberships, music, photography, sports-collectibles, physical-collectibles, virtual-worlds, domains]
 **q** | **kotlin.String**|  | [optional]
 **sort** | **kotlin.String**|  | [optional] [enum: name, new, hot, floor, volume]
 **listed** | **kotlin.Boolean**|  | [optional]
 **verified** | **kotlin.Boolean**|  | [optional]
 **floorMin** | **kotlin.String**| Floor range in the chosen chain&#39;s native coin, e.g. 0.5 (ETH); ignored without a chain. | [optional]
 **floorMax** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **offset** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListWeb3BrowseCollectionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3BrowseTokens"></a>
# **listWeb3BrowseTokens**
> ListWeb3BrowseTokensResponse listWeb3BrowseTokens(chain, category, limit)

Hot NFTs: what is for sale on Crossly first, then tokens from the hottest collections.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val category : kotlin.String = category_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListWeb3BrowseTokensResponse = apiInstance.listWeb3BrowseTokens(chain, category, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3BrowseTokens")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3BrowseTokens")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **category** | **kotlin.String**|  | [optional] [enum: pfps, art, gaming, memberships, music, photography, sports-collectibles, physical-collectibles, virtual-worlds, domains]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListWeb3BrowseTokensResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Bundles"></a>
# **listWeb3Bundles**
> ListWeb3BundlesResponse listWeb3Bundles(chain, contract, limit)

Open bundle listings (2–30 NFTs for one price), newest first, by chain or by a contract any item is from.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListWeb3BundlesResponse = apiInstance.listWeb3Bundles(chain, contract, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Bundles")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Bundles")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **contract** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListWeb3BundlesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3CollectionHistory"></a>
# **listWeb3CollectionHistory**
> ListWeb3CollectionHistoryResponse listWeb3CollectionHistory(chain, contract, days)

Daily floor, sales, volume, holders and listed count for a collection, oldest first (up to 365 days).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val days : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListWeb3CollectionHistoryResponse = apiInstance.listWeb3CollectionHistory(chain, contract, days)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3CollectionHistory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3CollectionHistory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  |
 **contract** | **kotlin.String**|  |
 **days** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListWeb3CollectionHistoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Collections"></a>
# **listWeb3Collections**
> ListWeb3CollectionsResponse listWeb3Collections(chain, limit)

Collections ranked by 30-day Crossly volume, with floor and listed count.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListWeb3CollectionsResponse = apiInstance.listWeb3Collections(chain, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Collections")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Collections")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListWeb3CollectionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3CreatorCollections"></a>
# **listWeb3CreatorCollections**
> ListWeb3CreatorCollectionsResponse listWeb3CreatorCollections()

Collections you are the creator of: your launches, and contracts you claimed by owning them.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3CreatorCollectionsResponse = apiInstance.listWeb3CreatorCollections()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3CreatorCollections")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3CreatorCollections")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3CreatorCollectionsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Drops"></a>
# **listWeb3Drops**
> ListWeb3DropsResponse listWeb3Drops()

Upcoming and live NFT drops (curated mints on the creator&#39;s own page), soonest first, with whether you asked to be reminded.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3DropsResponse = apiInstance.listWeb3Drops()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Drops")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Drops")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3DropsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3HolderPerks"></a>
# **listWeb3HolderPerks**
> ListWeb3HolderPerksResponse listWeb3HolderPerks()

DEPRECATED: use /api/v1/discounts/holders. Your Collection holders deals in the old holder-perk shape, best first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3HolderPerksResponse = apiInstance.listWeb3HolderPerks()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3HolderPerks")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3HolderPerks")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3HolderPerksResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3LaunchPerks"></a>
# **listWeb3LaunchPerks**
> ListWeb3LaunchPerksResponse listWeb3LaunchPerks(id)

The perks holders of this launch’s collection get (percent off your shop, early drop access, a World item, a loyalty tier, live early entry, an event ticket).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListWeb3LaunchPerksResponse = apiInstance.listWeb3LaunchPerks(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3LaunchPerks")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3LaunchPerks")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListWeb3LaunchPerksResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Launches"></a>
# **listWeb3Launches**
> ListWeb3LaunchesResponse listWeb3Launches()

Your launchpad collections (drafts and live), newest first, with minted count and phase.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3LaunchesResponse = apiInstance.listWeb3Launches()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Launches")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Launches")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3LaunchesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Listings"></a>
# **listWeb3Listings**
> ListWeb3ListingsResponse listWeb3Listings(page, limit, chain, contract, sort)

Open NFT listings in the Crossly book — the cheapest per token.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val page : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val chain : kotlin.String = chain_example // kotlin.String | 
val contract : kotlin.String = contract_example // kotlin.String | 
val sort : kotlin.String = sort_example // kotlin.String | 
try {
    val result : ListWeb3ListingsResponse = apiInstance.listWeb3Listings(page, limit, chain, contract, sort)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Listings")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Listings")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **java.math.BigDecimal**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **contract** | **kotlin.String**|  | [optional]
 **sort** | **kotlin.String**|  | [optional] [enum: price_asc, price_desc, recent]

### Return type

**ListWeb3ListingsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3MarketplaceKeys"></a>
# **listWeb3MarketplaceKeys**
> ListWeb3MarketplaceKeysResponse listWeb3MarketplaceKeys()

Your own marketplace API keys (last four characters only) and whether Crossly&#39;s key covers each marketplace.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3MarketplaceKeysResponse = apiInstance.listWeb3MarketplaceKeys()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3MarketplaceKeys")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3MarketplaceKeys")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3MarketplaceKeysResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Nfts"></a>
# **listWeb3Nfts**
> ListWeb3NftsResponse listWeb3Nfts(chain, walletId, page, limit)

List the NFTs in your inventory, imported from your linked wallets.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val walletId : kotlin.String = walletId_example // kotlin.String | 
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ListWeb3NftsResponse = apiInstance.listWeb3Nfts(chain, walletId, page, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Nfts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Nfts")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **walletId** | **kotlin.String**|  | [optional]
 **page** | **kotlin.Int**|  | [optional]
 **limit** | **kotlin.Int**|  | [optional]

### Return type

**ListWeb3NftsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Orders"></a>
# **listWeb3Orders**
> ListWeb3OrdersResponse listWeb3Orders()

Your orders in the Crossly book (listings and offers), any status. With X-Storefront-Id: that store&#39;s listings (offers always).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3OrdersResponse = apiInstance.listWeb3Orders()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Orders")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Orders")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3OrdersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Purchases"></a>
# **listWeb3Purchases**
> ListWeb3PurchasesResponse listWeb3Purchases()

NFTs your linked wallets bought — on Crossly or any marketplace the chain feed saw — newest first, with price and whether you still hold each.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3PurchasesResponse = apiInstance.listWeb3Purchases()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Purchases")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Purchases")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3PurchasesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Rankings"></a>
# **listWeb3Rankings**
> ListWeb3RankingsResponse listWeb3Rankings(window, chain, category, limit)

Collections by sales volume over 24h, 7d or 30d, in one coin: the ETH chains together, or Polygon / Solana on their own.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val window : kotlin.String = window_example // kotlin.String | 
val chain : kotlin.String = chain_example // kotlin.String | 
val category : kotlin.String = category_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListWeb3RankingsResponse = apiInstance.listWeb3Rankings(window, chain, category, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Rankings")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Rankings")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **window** | **kotlin.String**|  | [optional] [enum: 24h, 7d, 30d]
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **category** | **kotlin.String**|  | [optional] [enum: pfps, art, gaming, memberships, music, photography, sports-collectibles, physical-collectibles, virtual-worlds, domains]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListWeb3RankingsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Reserved"></a>
# **listWeb3Reserved**
> ListWeb3BundlesResponse listWeb3Reserved()

Private listings reserved for one of your linked wallets — only you can see or buy them.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3BundlesResponse = apiInstance.listWeb3Reserved()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Reserved")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Reserved")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3BundlesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Sales"></a>
# **listWeb3Sales**
> ListWeb3SalesResponse listWeb3Sales(chain, category, limit, before)

The latest NFT sales across the directory, from the chain (Seaport and Blur) and the Crossly book, newest first; page with &#x60;before&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val chain : kotlin.String = chain_example // kotlin.String | 
val category : kotlin.String = category_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val before : kotlin.String = before_example // kotlin.String | 
try {
    val result : ListWeb3SalesResponse = apiInstance.listWeb3Sales(chain, category, limit, before)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Sales")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Sales")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **kotlin.String**|  | [optional] [enum: ethereum, base, polygon, arbitrum, optimism, solana]
 **category** | **kotlin.String**|  | [optional] [enum: pfps, art, gaming, memberships, music, photography, sports-collectibles, physical-collectibles, virtual-worlds, domains]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **before** | **kotlin.String**|  | [optional]

### Return type

**ListWeb3SalesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Search"></a>
# **listWeb3Search**
> ListWeb3SearchResponse listWeb3Search(q)

Find collections by contract address (every chain) or by name.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val q : kotlin.String = q_example // kotlin.String | 
try {
    val result : ListWeb3SearchResponse = apiInstance.listWeb3Search(q)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Search")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Search")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  |

### Return type

**ListWeb3SearchResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3SearchTokens"></a>
# **listWeb3SearchTokens**
> ListWeb3SearchTokensResponse listWeb3SearchTokens(q)

Find tokens by collection name and number: &#39;pudgy 42&#39;, &#39;Bored Ape #1234&#39;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val q : kotlin.String = q_example // kotlin.String | 
try {
    val result : ListWeb3SearchTokensResponse = apiInstance.listWeb3SearchTokens(q)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3SearchTokens")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3SearchTokens")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **kotlin.String**|  |

### Return type

**ListWeb3SearchTokensResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3StoreWalletBalances"></a>
# **listWeb3StoreWalletBalances**
> ListWeb3StoreWalletBalancesResponse listWeb3StoreWalletBalances()

The native-coin balance (SOL, ETH, POL, …) of each of the store&#39;s selling wallets, read on chain.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3StoreWalletBalancesResponse = apiInstance.listWeb3StoreWalletBalances()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3StoreWalletBalances")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3StoreWalletBalances")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3StoreWalletBalancesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3StoreWalletMarketplaces"></a>
# **listWeb3StoreWalletMarketplaces**
> ListWeb3StoreWalletMarketplacesResponse listWeb3StoreWalletMarketplaces()

Each NFT marketplace&#39;s status for this store: Live only with a usable API key AND a verified store wallet of its network switched on for it. &#x60;keyMode&#x60; is &#x60;crossly&#x60; (Crossly&#39;s key, nothing to set up) or &#x60;own_key&#x60; (connect your own key).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3StoreWalletMarketplacesResponse = apiInstance.listWeb3StoreWalletMarketplaces()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3StoreWalletMarketplaces")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3StoreWalletMarketplaces")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3StoreWalletMarketplacesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3StoreWallets"></a>
# **listWeb3StoreWallets**
> ListWeb3StoreWalletsResponse listWeb3StoreWallets()

List the store&#39;s selling wallets (X-Storefront-Id; default store when omitted).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3StoreWalletsResponse = apiInstance.listWeb3StoreWallets()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3StoreWallets")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3StoreWallets")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3StoreWalletsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Wallets"></a>
# **listWeb3Wallets**
> ListWeb3WalletsResponse listWeb3Wallets()

List your verified, linked wallets (EVM and Solana).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3WalletsResponse = apiInstance.listWeb3Wallets()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Wallets")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Wallets")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3WalletsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listWeb3Watchlist"></a>
# **listWeb3Watchlist**
> ListWeb3WatchlistResponse listWeb3Watchlist()

Your favourited NFTs, with the cheapest open Crossly listing and the last sale of each.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
try {
    val result : ListWeb3WatchlistResponse = apiInstance.listWeb3Watchlist()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#listWeb3Watchlist")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#listWeb3Watchlist")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListWeb3WatchlistResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateWeb3HolderPerk"></a>
# **updateWeb3HolderPerk**
> UpdateWeb3HolderPerkResponse updateWeb3HolderPerk(updateWeb3HolderPerkRequest)

DEPRECATED: use /api/v1/discounts/holders. Set the percent off (100–5000 bps) holders of a collection get in your store (the key’s store, else the default); one per collection.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val updateWeb3HolderPerkRequest : UpdateWeb3HolderPerkRequest =  // UpdateWeb3HolderPerkRequest | 
try {
    val result : UpdateWeb3HolderPerkResponse = apiInstance.updateWeb3HolderPerk(updateWeb3HolderPerkRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#updateWeb3HolderPerk")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#updateWeb3HolderPerk")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateWeb3HolderPerkRequest** | **UpdateWeb3HolderPerkRequest**|  |

### Return type

**UpdateWeb3HolderPerkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateWeb3Launch"></a>
# **updateWeb3Launch**
> UpdateWeb3LaunchResponse updateWeb3Launch(id)

Edit a launch draft (or a failed deploy) before it deploys: any creation field except chain and owner. The schedule is re-checked; 409 once live.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : UpdateWeb3LaunchResponse = apiInstance.updateWeb3Launch(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#updateWeb3Launch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#updateWeb3Launch")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**UpdateWeb3LaunchResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateWeb3LaunchAllowlist"></a>
# **updateWeb3LaunchAllowlist**
> UpdateWeb3LaunchAllowlistResponse updateWeb3LaunchAllowlist(id)

Replace the early-phase allowlist (up to 10,000 wallets). EVM live launches get back &#x60;rootTx&#x60;, the setAllowlistRoot transaction for the owner wallet.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : UpdateWeb3LaunchAllowlistResponse = apiInstance.updateWeb3LaunchAllowlist(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#updateWeb3LaunchAllowlist")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#updateWeb3LaunchAllowlist")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**UpdateWeb3LaunchAllowlistResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateWeb3LaunchPerk"></a>
# **updateWeb3LaunchPerk**
> ListWeb3LaunchPerksResponse updateWeb3LaunchPerk(id)

Replace a launch’s collection perks: &#x60;{ perks: [{ config: { type, ... }, active }] }&#x60;, one per type; a type left out is removed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListWeb3LaunchPerksResponse = apiInstance.updateWeb3LaunchPerk(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#updateWeb3LaunchPerk")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#updateWeb3LaunchPerk")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListWeb3LaunchPerksResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateWeb3MarketplaceKey"></a>
# **updateWeb3MarketplaceKey**
> ListWeb3MarketplaceKeysItem updateWeb3MarketplaceKey(marketplace, updateWeb3MarketplaceKeyRequest)

Save your own API key for a marketplace (checked against the marketplace first where it can be); stored encrypted.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val marketplace : kotlin.String = marketplace_example // kotlin.String | 
val updateWeb3MarketplaceKeyRequest : UpdateWeb3MarketplaceKeyRequest =  // UpdateWeb3MarketplaceKeyRequest | 
try {
    val result : ListWeb3MarketplaceKeysItem = apiInstance.updateWeb3MarketplaceKey(marketplace, updateWeb3MarketplaceKeyRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#updateWeb3MarketplaceKey")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#updateWeb3MarketplaceKey")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketplace** | **kotlin.String**|  | [enum: opensea, tensor, magic_eden, rarible]
 **updateWeb3MarketplaceKeyRequest** | **UpdateWeb3MarketplaceKeyRequest**|  |

### Return type

**ListWeb3MarketplaceKeysItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateWeb3StoreWallet"></a>
# **updateWeb3StoreWallet**
> UpdateWeb3StoreWalletResponse updateWeb3StoreWallet(walletId, updateWeb3StoreWalletRequest)

Turn on or off whether syncing this store wallet adds new NFTs to the store’s inventory (X-Storefront-Id).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val walletId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateWeb3StoreWalletRequest : UpdateWeb3StoreWalletRequest =  // UpdateWeb3StoreWalletRequest | 
try {
    val result : UpdateWeb3StoreWalletResponse = apiInstance.updateWeb3StoreWallet(walletId, updateWeb3StoreWalletRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#updateWeb3StoreWallet")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#updateWeb3StoreWallet")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **walletId** | **java.util.UUID**|  |
 **updateWeb3StoreWalletRequest** | **UpdateWeb3StoreWalletRequest**|  |

### Return type

**UpdateWeb3StoreWalletResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateWeb3StoreWalletDefault"></a>
# **updateWeb3StoreWalletDefault**
> ListWeb3StoreWalletsResponse updateWeb3StoreWalletDefault(walletId)

Make a linked wallet the store&#39;s default selling wallet on its network (EVM or Solana).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val walletId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListWeb3StoreWalletsResponse = apiInstance.updateWeb3StoreWalletDefault(walletId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#updateWeb3StoreWalletDefault")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#updateWeb3StoreWalletDefault")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **walletId** | **java.util.UUID**|  |

### Return type

**ListWeb3StoreWalletsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateWeb3StoreWalletMarketplace"></a>
# **updateWeb3StoreWalletMarketplace**
> UpdateWeb3StoreWalletResponse updateWeb3StoreWalletMarketplace(walletId, marketplace, enabledRequest)

Switch one NFT marketplace (opensea, rarible on EVM; magic_eden, tensor on Solana) on or off for a store wallet: &#x60;{ enabled }&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val walletId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val marketplace : kotlin.String = marketplace_example // kotlin.String | 
val enabledRequest : EnabledRequest =  // EnabledRequest | 
try {
    val result : UpdateWeb3StoreWalletResponse = apiInstance.updateWeb3StoreWalletMarketplace(walletId, marketplace, enabledRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#updateWeb3StoreWalletMarketplace")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#updateWeb3StoreWalletMarketplace")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **walletId** | **java.util.UUID**|  |
 **marketplace** | **kotlin.String**|  | [enum: opensea, rarible, magic_eden, tensor]
 **enabledRequest** | **EnabledRequest**|  |

### Return type

**UpdateWeb3StoreWalletResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateWeb3Wallet"></a>
# **updateWeb3Wallet**
> UpdateWeb3WalletResponse updateWeb3Wallet(id)

Change a linked wallet: &#x60;autoImport&#x60; (a sync adds new NFTs to inventory; off, it only refreshes the ones there) and &#x60;label&#x60;.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = Web3Api()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : UpdateWeb3WalletResponse = apiInstance.updateWeb3Wallet(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling Web3Api#updateWeb3Wallet")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling Web3Api#updateWeb3Wallet")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**UpdateWeb3WalletResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


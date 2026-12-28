# OrdersApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAppointmentBooking**](OrdersApi.md#createAppointmentBooking) | **POST** /v1/appointments/bookings | Book an open time for someone: typeId, startAt (one of the slots), timeZone, name, email, note. 409 when the time was taken.
[**createAppointmentBookingCancel**](OrdersApi.md#createAppointmentBookingCancel) | **POST** /v1/appointments/bookings/{id}/cancel | Cancel a booked appointment (&#x60;reason&#x60; is sent to the buyer).
[**createAppointmentBookingNoShow**](OrdersApi.md#createAppointmentBookingNoShow) | **POST** /v1/appointments/bookings/{id}/no-show | Mark that the buyer did not come to a booked appointment.
[**createAppointmentBookingReschedule**](OrdersApi.md#createAppointmentBookingReschedule) | **POST** /v1/appointments/bookings/{id}/reschedule | Move a booked appointment to another open time (&#x60;startAt&#x60;).
[**createAppointmentType**](OrdersApi.md#createAppointmentType) | **POST** /v1/appointments/types | Create an appointment type buyers can book on your store page: title, purpose, durationMinutes, location and limits.
[**createLiveShipmentLabel**](OrdersApi.md#createLiveShipmentLabel) | **POST** /v1/live-shipments/{id}/label | Buy ONE label for a show box, rated for all its orders packed together; every order takes its tracking and the buyer’s extra postage is refunded.
[**createLiveShipmentShip**](OrdersApi.md#createLiveShipmentShip) | **POST** /v1/live-shipments/{id}/ship | Ship a show box with your own label: every order is marked shipped with this tracking and the buyer’s extra postage is refunded.
[**createOrderBulkCancel**](OrdersApi.md#createOrderBulkCancel) | **POST** /v1/orders/bulk-cancel | Check (confirm false, the default) or cancel (confirm true) up to 100 orders. Answers eligible and ineligible orders with the reason; on confirm only the eligible ones are cancelled. Crossly-marketplace orders refund the buyer and also need orders:refund.
[**createOrderBulkDelete**](OrdersApi.md#createOrderBulkDelete) | **POST** /v1/orders/bulk-delete | Bulk soft- or hard-delete orders by id.
[**createOrderBulkExport**](OrdersApi.md#createOrderBulkExport) | **POST** /v1/orders/bulk-export | Bulk export selected orders as CSV.
[**createOrderBulkMarkCompleted**](OrdersApi.md#createOrderBulkMarkCompleted) | **POST** /v1/orders/bulk-mark-completed | Mark orders completed. Per-order results; closed or unshipped orders (other than local pickup) are skipped with the reason.
[**createOrderBulkMarkDelivered**](OrdersApi.md#createOrderBulkMarkDelivered) | **POST** /v1/orders/bulk-mark-delivered | Mark shipped orders delivered (fires order.delivered once each). Per-order results; closed or unshipped orders are skipped with the reason.
[**createOrderBulkMarkDisputed**](OrdersApi.md#createOrderBulkMarkDisputed) | **POST** /v1/orders/bulk-mark-disputed | Bulk mark orders as disputed with a shared reason.
[**createOrderBulkMarkShipped**](OrdersApi.md#createOrderBulkMarkShipped) | **POST** /v1/orders/bulk-mark-shipped | Bulk flip status&#x3D;shipped, clear the reserved-stock marker, and notify each platform.
[**createOrderBulkMessage**](OrdersApi.md#createOrderBulkMessage) | **POST** /v1/orders/bulk-message | Message the buyers of up to 100 orders: one body or saved reply (templateId), {buyer} {item} {price} {tracking} filled per order, sent on each order&#39;s channel or its existing conversation. Per-order results.
[**createOrderBulkPackingSlip**](OrdersApi.md#createOrderBulkPackingSlip) | **POST** /v1/orders/bulk-packing-slips | Bulk packing slips PDF.
[**createOrderBulkReprintLabel**](OrdersApi.md#createOrderBulkReprintLabel) | **POST** /v1/orders/bulk-reprint-labels | One PDF of the selected orders&#39; existing shipping labels in one paper size (4x6, letter, a4, native). Buys nothing.
[**createOrderCancel**](OrdersApi.md#createOrderCancel) | **POST** /v1/orders/{id}/cancel | Cancel an order before it ships. Crossly-marketplace orders refund the buyer (also needs orders:refund) and restock; crossposted orders go to the marketplace, or fail not_supported_on_platform (recordOnly: true records a cancel made on the marketplace). Fires order.cancelled.
[**createOrderCancelRequestRespond**](OrdersApi.md#createOrderCancelRequestRespond) | **POST** /v1/orders/{id}/cancel-request/respond | Approve or decline the buyer&#39;s cancel request. Approve cancels the order on the marketplace (Crossly-marketplace orders refund the buyer: also needs orders:refund) and restocks; decline is recorded and nextStep says to decline it on the marketplace, which Crossly cannot do there yet.
[**createOrderCorrectTracking**](OrdersApi.md#createOrderCorrectTracking) | **POST** /v1/orders/{id}/correct-tracking | Correct a wrong tracking number the marketplace already holds.
[**createOrderDispute**](OrdersApi.md#createOrderDispute) | **POST** /v1/orders/{id}/dispute | Flag an order as disputed.
[**createOrderImport**](OrdersApi.md#createOrderImport) | **POST** /v1/orders/import | Manually (re-)pull one or more connected platforms&#39; order history for a day-window.
[**createOrderLabel**](OrdersApi.md#createOrderLabel) | **POST** /v1/orders/{id}/label | Purchase a Crossly Shipping label. An order that already has a label answers 409 label_exists unless allowSecondLabel is true.
[**createOrderLabelPrint**](OrdersApi.md#createOrderLabelPrint) | **POST** /v1/orders/{id}/label/print | Send the label to your print agent: mode agent (jobId), pdf (url, reason no_agent | offline | not_capable) or skipped (already_printed; pass reprint true to print again).
[**createOrderLabelVoid**](OrdersApi.md#createOrderLabelVoid) | **POST** /v1/orders/{id}/label/void | Void a Crossly Shipping label and refund it to the shipping wallet.
[**createOrderLinkListing**](OrdersApi.md#createOrderLinkListing) | **POST** /v1/orders/{id}/link-listing | Link an unmatched sale to one of your listings (marks it sold, delists it elsewhere).
[**createOrderMessage**](OrdersApi.md#createOrderMessage) | **POST** /v1/orders/{id}/message | Message the order&#39;s buyer on the marketplace.
[**createOrderOrderChat**](OrdersApi.md#createOrderOrderChat) | **POST** /v1/orders/{id}/order-chat | Send a message to the order&#39;s buyer chat on the marketplace. Mirrored into the Crossly inbox.
[**createOrderPackScan**](OrdersApi.md#createOrderPackScan) | **POST** /v1/orders/{id}/pack-scan | Check a scanned item against the order being packed (a SKU, custom label, item id, unit serial or passport code; a matching unit is attached to the order): ok true with matchedBy (sku | custom_label | item_id | serial | passport), expectedQuantity and, for a unit, unit { unitId, serial, passportCode, unitsPacked }; or ok false, a blocking refusal, with reason (wrong_item | no_item | unit_unavailable | order_complete) and the expected item.
[**createOrderPickup**](OrdersApi.md#createOrderPickup) | **POST** /v1/orders/pickups | Book a carrier pickup for labelled orders (one carrier per pickup; window at least an hour, up to 14 days ahead).
[**createOrderPickupLabel**](OrdersApi.md#createOrderPickupLabel) | **POST** /v1/orders/{id}/pickup-label | Buy the carrier label for a Crossly order the buyer collects from a pickup point (debits your shipping wallet). 402 when the wallet is short. An order that already has a label answers 409 label_exists unless allowSecondLabel is true.
[**createOrderPlatformLabelPackage**](OrdersApi.md#createOrderPlatformLabelPackage) | **POST** /v1/orders/{id}/platform-label/package | Save the package (weight oz, box inches) the marketplace prices the label from.
[**createOrderPlatformLabelPackageQuote**](OrdersApi.md#createOrderPlatformLabelPackageQuote) | **POST** /v1/orders/{id}/platform-label/package/quote | Quote what a change to the marketplace shipment&#39;s package costs (cents).
[**createOrderPlatformLabelPull**](OrdersApi.md#createOrderPlatformLabelPull) | **POST** /v1/orders/{id}/platform-label/pull | Pull the marketplace&#39;s prepaid label into Crossly (every platform with a label descriptor).
[**createOrderPlatformLabelPurchase**](OrdersApi.md#createOrderPlatformLabelPurchase) | **POST** /v1/orders/{id}/platform-label/purchase | Buy a replacement / extra marketplace label, or have the marketplace generate it, and record it.
[**createOrderPlatformLabelQuote**](OrdersApi.md#createOrderPlatformLabelQuote) | **POST** /v1/orders/{id}/platform-label/quote | Quote what buying a marketplace label costs, before you are charged.
[**createOrderPrintQueuePrint**](OrdersApi.md#createOrderPrintQueuePrint) | **POST** /v1/orders/print-queue/print | Print the queue on your print agent: results per order (printed | already_printed | no_label | pull_failed | no_agent | failed, reason). Each parcel prints once; with no agent online it stops and queues nothing.
[**createOrderPullPlatformLabel**](OrdersApi.md#createOrderPullPlatformLabel) | **POST** /v1/orders/{id}/pull-platform-label | Pull a pre-paid label from cookie platforms (Poshmark/Mercari).
[**createOrderRate**](OrdersApi.md#createOrderRate) | **POST** /v1/orders/{id}/rates | Crossly Shipping rate quote for an order.
[**createOrderRefund**](OrdersApi.md#createOrderRefund) | **POST** /v1/orders/{id}/refund | DEPRECATED: use POST /v1/orders/{id}/refunds. Full or partial refund (amount in dollars). Same idempotency and cap as /refunds: the same request twice refunds once (Idempotency-Key, else the body), never past what the buyer paid.
[**createOrderRefundById**](OrdersApi.md#createOrderRefundById) | **POST** /v1/orders/{id}/refunds | Refund an order, in full or in part. &#x60;amount&#x60; is dollars; omit it for everything left (or the line items&#39; value). Crossly-marketplace orders refund the buyer&#39;s card; crossposted orders refund through the marketplace, or fail not_supported_on_platform. Never refunds past the order (refund_exceeds_remaining). The same request twice refunds once: send an Idempotency-Key (without one, the body is the key). A partial refund keeps the order&#39;s status. What the platform takes (full/partial, its own reason keys, a comment) is GET /v1/orders/{id}/refund-options; a request outside it fails partial_refund_unsupported, invalid_refund_reason or refund_exceeds_item_amount. Fires order.refunded.
[**createOrderRefundResolve**](OrdersApi.md#createOrderRefundResolve) | **POST** /v1/orders/{id}/refunds/{refundId}/resolve | Settle an &#x60;unverified&#x60; refund (one Crossly could not confirm with the marketplace after its request was interrupted) once you have checked the marketplace: succeeded (with the amount actually refunded, dollars) or failed (nothing moved; the same Idempotency-Key can then try again). Crossly-marketplace refunds are confirmed by support instead.
[**createOrderScanForm**](OrdersApi.md#createOrderScanForm) | **POST** /v1/orders/scan-forms | Create SCAN forms (one per carrier account and ship-from address) for labels the carrier has not scanned yet.
[**createOrderShipGroupLabel**](OrdersApi.md#createOrderShipGroupLabel) | **POST** /v1/orders/ship-groups/{key}/label | Buy ONE label for a ship-together group (rateId from POST /v1/orders/{leadOrderId}/rates) and put its tracking on every member, telling each member&#39;s marketplace. refundShipping refunds Crossly buyers the shipping the combined label did not use (needs orders:refund).
[**createOrderTracking**](OrdersApi.md#createOrderTracking) | **POST** /v1/orders/{id}/tracking | Submit tracking number + carrier and notify the platform.
[**createOrderWhatnotLabel**](OrdersApi.md#createOrderWhatnotLabel) | **POST** /v1/orders/{id}/whatnot/label | Generate the Whatnot shipping label and record it on the order.
[**createOrderWhatnotPackage**](OrdersApi.md#createOrderWhatnotPackage) | **POST** /v1/orders/{id}/whatnot/package | Save a Whatnot shipment package (weight oz, box inches).
[**createOrderWhatnotPackageQuote**](OrdersApi.md#createOrderWhatnotPackageQuote) | **POST** /v1/orders/{id}/whatnot/package/quote | Quote what a Whatnot package change costs (cents).
[**createRentalApprove**](OrdersApi.md#createRentalApprove) | **POST** /v1/rentals/{id}/approve | Approve a requested rental (offers with requireApproval): the renter’s held card is charged.
[**createRentalCancel**](OrdersApi.md#createRentalCancel) | **POST** /v1/rentals/{id}/cancel | Cancel a booked rental that has not shipped: the renter is refunded in full.
[**createRentalClaim**](OrdersApi.md#createRentalClaim) | **POST** /v1/rentals/{id}/claim | Claim part or all of the deposit (cents, a note, photo URLs): within 3 days of the return, or 14 days after the end if it never came back.
[**createRentalDecline**](OrdersApi.md#createRentalDecline) | **POST** /v1/rentals/{id}/decline | Decline a requested rental: the hold on the renter’s card is released.
[**createRentalDelivered**](OrdersApi.md#createRentalDelivered) | **POST** /v1/rentals/{id}/delivered | Mark a rental delivered to the renter.
[**createRentalExtensionDecide**](OrdersApi.md#createRentalExtensionDecide) | **POST** /v1/rentals/{id}/extensions/{extensionId}/decide | Approve or decline a renter’s request for more days.
[**createRentalInspect**](OrdersApi.md#createRentalInspect) | **POST** /v1/rentals/{id}/inspect | Record the return inspection: the checklist, photos, and optionally release the deposit.
[**createRentalLabel**](OrdersApi.md#createRentalLabel) | **POST** /v1/rentals/{id}/labels | Buy both labels for a booked rental: outbound to the renter, and the return label they use.
[**createRentalNotReturned**](OrdersApi.md#createRentalNotReturned) | **POST** /v1/rentals/{id}/not-returned | Report a rental not returned (14 days past due): the deposit goes to you.
[**createRentalReleaseDeposit**](OrdersApi.md#createRentalReleaseDeposit) | **POST** /v1/rentals/{id}/release-deposit | Release the deposit now, without a claim.
[**createRentalReturned**](OrdersApi.md#createRentalReturned) | **POST** /v1/rentals/{id}/returned | Mark a rental back with you. You then have 3 days to claim damage before the deposit goes back.
[**createRentalShipped**](OrdersApi.md#createRentalShipped) | **POST** /v1/rentals/{id}/shipped | Mark a booked rental shipped, with at least 2 photos of its condition as it leaves (URLs you uploaded) — the evidence any later claim is judged against.
[**getAppointmentAvailability**](OrdersApi.md#getAppointmentAvailability) | **GET** /v1/appointments/availability | Your weekly appointment hours: timeZone, weekly ranges per ISO weekday (1 &#x3D; Monday) and date overrides.
[**getAppointmentTypeSlot**](OrdersApi.md#getAppointmentTypeSlot) | **GET** /v1/appointments/types/{id}/slots | Open times of an appointment type between two dates (&#x60;start&#x60;, &#x60;end&#x60;: YYYY-MM-DD; &#x60;timeZone&#x60;: IANA).
[**getDeviceScale**](OrdersApi.md#getDeviceScale) | **GET** /v1/devices/scale | Read your USB postal scale: ok true with weightOz and stable, or ok false with reason (no_agent | not_capable | offline | failed | timeout).
[**getOrder**](OrdersApi.md#getOrder) | **GET** /v1/orders/{id} | Get one order, with its sale price, fees, SKU and line items.
[**getOrderCancelEligibility**](OrdersApi.md#getOrderCancelEligibility) | **GET** /v1/orders/{id}/cancel-eligibility | Whether this order can be cancelled, and which reason codes the marketplace accepts.
[**getOrderCancelRequest**](OrdersApi.md#getOrderCancelRequest) | **GET** /v1/orders/{id}/cancel-request | The buyer&#39;s cancel request on this order (state, deadline to answer, what the buyer gets back), or null.
[**getOrderCount**](OrdersApi.md#getOrderCount) | **GET** /v1/orders/counts | Tab badge counts by status.
[**getOrderDeliveryPhoto**](OrdersApi.md#getOrderDeliveryPhoto) | **GET** /v1/orders/{id}/delivery-photo | The courier&#39;s delivery photo for this order, pulled automatically, with where it came from.
[**getOrderEvidence**](OrdersApi.md#getOrderEvidence) | **GET** /v1/orders/{id}/evidence | Everything recorded about how this order was packed and how it arrived.
[**getOrderLabelPrint**](OrdersApi.md#getOrderLabelPrint) | **GET** /v1/orders/{id}/label/print | The order&#39;s shipping label as a PDF sized for printing (cropped, upright, fitted).
[**getOrderOrderChat**](OrdersApi.md#getOrderOrderChat) | **GET** /v1/orders/{id}/order-chat | The order&#39;s buyer chat thread on the marketplace (separate from listing comments): { orderId, platform, messages: [{ id, sender (buyer|seller|platform), body, sentAt, attachments? }], canSend }, oldest message first.
[**getOrderPackingSlip**](OrdersApi.md#getOrderPackingSlip) | **GET** /v1/orders/{id}/packing-slip | Single-order packing slip PDF.
[**getOrderPickList**](OrdersApi.md#getOrderPickList) | **GET** /v1/orders/pick-list | The items to pull for a batch of orders, grouped by storage bin: groups[{bin, lines[{orderId, orderNumber, platform, title, sku, quantity, buyer}]}], orderCount, itemCount. orderIds (comma list, at most 500) or every order still to ship; storefrontId for one store; format&#x3D;pdf for the printable list.
[**getOrderPlatformLabelOption**](OrdersApi.md#getOrderPlatformLabelOption) | **GET** /v1/orders/{id}/platform-label/options | What buying a marketplace label offers for this order (weight tiers, mailbox state).
[**getOrderPlatformLabelPackingSlip**](OrdersApi.md#getOrderPlatformLabelPackingSlip) | **GET** /v1/orders/{id}/platform-label/packing-slip | A fresh link to the marketplace&#39;s own packing slip PDF.
[**getOrderPlatformLabelState**](OrdersApi.md#getOrderPlatformLabelState) | **GET** /v1/orders/{id}/platform-label/state | The marketplace&#39;s shipment for an order (package, label, tracking). Records a label found on it.
[**getOrderPlatformLabelUrl**](OrdersApi.md#getOrderPlatformLabelUrl) | **GET** /v1/orders/{id}/platform-label/url | A fresh, short-lived link to the marketplace&#39;s label sheet. Never stored.
[**getOrderPrintQueue**](OrdersApi.md#getOrderPrintQueue) | **GET** /v1/orders/print-queue | The labels waiting to print: items (orderId, parcelId, platform, buyerName, itemTitle, labelReady, canPull, weightOz, ageMinutes) and agent (online, agentId, printerName, media; null when none is paired).
[**getOrderProofOfDelivery**](OrdersApi.md#getOrderProofOfDelivery) | **GET** /v1/orders/{id}/proof-of-delivery | Proof-of-delivery evidence from the carrier&#39;s scan record (PDF, or JSON).
[**getOrderRefundOption**](OrdersApi.md#getOrderRefundOption) | **GET** /v1/orders/{id}/refund-options | What a refund on this order may be, from the platform&#39;s declared capability: whether Crossly can refund it at all, full and/or partial, what a partial is measured against (total &#x3D; what the buyer paid, item &#x3D; the item price only), whether it may precede shipment, the platform&#39;s own reason keys (when listed, a refund&#39;s reason must be one of them), whether a comment is sent, whether the refund IS cancelling the sale (cancelsSale: Mercari, full only), whether the window closes when the order completes (untilCompleted; windowClosed &#x3D; it has) and a one-line note on what the platform does not allow.
[**getOrderSalesTax**](OrdersApi.md#getOrderSalesTax) | **GET** /v1/orders/{id}/sales-tax | Who collected sales tax on one Crossly marketplace order, where, and the seller notice.
[**getOrderScanForm**](OrdersApi.md#getOrderScanForm) | **GET** /v1/orders/scan-forms/{id} | One SCAN form; a queued form is re-read from the carrier and its PDF appears once built.
[**getOrderShipGroup**](OrdersApi.md#getOrderShipGroup) | **GET** /v1/orders/ship-groups/{key} | One ship-together group. 404 once a member shipped or was cancelled.
[**getOrderShipment**](OrdersApi.md#getOrderShipment) | **GET** /v1/orders/{id}/shipments | List the parcels an order shipped in.
[**getOrderShippingProtection**](OrdersApi.md#getOrderShippingProtection) | **GET** /v1/orders/{id}/shipping-protection | Insurance, signature and customs starting values for a Crossly Shipping label.
[**getOrderSuggestedParcel**](OrdersApi.md#getOrderSuggestedParcel) | **GET** /v1/orders/{id}/suggested-parcel | The suggested parcel for this order: source (learned | box | item | none), presetId, presetName, lengthIn, widthIn, heightIn, weightOz, sampleSize.
[**getOrderWhatnotPackingSlip**](OrdersApi.md#getOrderWhatnotPackingSlip) | **GET** /v1/orders/{id}/whatnot/packing-slip | A fresh link to Whatnot&#39;s packing slip PDF.
[**getOrderWhatnotShipment**](OrdersApi.md#getOrderWhatnotShipment) | **GET** /v1/orders/{id}/whatnot/shipment | Whatnot shipment for an order (package, label, tracking). Records a label found on it.
[**getRental**](OrdersApi.md#getRental) | **GET** /v1/rentals/{id} | One rental: its timeline, both sides’ condition photos, payments, extensions and what can be done next.
[**getRentalCalendar**](OrdersApi.md#getRentalCalendar) | **GET** /v1/rentals/calendar | Every rentable item’s bookings (per unit), turnaround buffers and blackouts between two dates (≤ 93 days).
[**getRentalInventory**](OrdersApi.md#getRentalInventory) | **GET** /v1/rentals/inventory/{inventoryItemId} | An inventory item’s rentals: units out with a renter now (reserved on the item), upcoming bookings and returns waiting for inspection.
[**listAppointmentBookings**](OrdersApi.md#listAppointmentBookings) | **GET** /v1/appointments/bookings | Booked appointments: &#x60;when&#x3D;upcoming&#x60; (default, soonest first) or &#x60;past&#x60; (latest first); page with &#x60;cursor&#x60;.
[**listAppointmentTypes**](OrdersApi.md#listAppointmentTypes) | **GET** /v1/appointments/types | Your appointment types (viewings, consignment intake, authentication checks, calls), disabled ones too.
[**listLayaways**](OrdersApi.md#listLayaways) | **GET** /v1/layaways | Your items on layaway (active and paid off). Do not ship an active one: its order moves to needs_fulfillment when paid in full.
[**listLiveShipments**](OrdersApi.md#listLiveShipments) | **GET** /v1/live-shipments | Your show boxes: every buyer’s orders from one live show, to ship together.
[**listLiveStreamVaultFulfilment**](OrdersApi.md#listLiveStreamVaultFulfilment) | **GET** /v1/live-streams/{id}/vault-fulfilment | A show’s sales the Crossly vault ships, oldest first: each order, whether the vault is shipping it, waits for its ship fee or shipped it, and the tracking.
[**listOrderCancelRequests**](OrdersApi.md#listOrderCancelRequests) | **GET** /v1/orders/cancel-requests | Buyer cancel requests still waiting on you, newest first.
[**listOrderPickupReady**](OrdersApi.md#listOrderPickupReady) | **GET** /v1/orders/pickup-ready | Orders with a purchased Crossly Shipping label a courier can collect or a SCAN form can cover, grouped by carrier.
[**listOrderPickups**](OrdersApi.md#listOrderPickups) | **GET** /v1/orders/pickups | Booked carrier pickups, newest first.
[**listOrderRefunds**](OrdersApi.md#listOrderRefunds) | **GET** /v1/orders/{id}/refunds | Every refund requested on this order through the API or a cancel, newest first (amounts in dollars).
[**listOrderScanForms**](OrdersApi.md#listOrderScanForms) | **GET** /v1/orders/scan-forms | SCAN forms, newest first.
[**listOrderShipGroups**](OrdersApi.md#listOrderShipGroups) | **GET** /v1/orders/ship-groups | Unshipped orders that go to the same buyer at the same address (any marketplace), grouped so they can ship as one parcel with one label. Biggest group first.
[**listOrderUnits**](OrdersApi.md#listOrderUnits) | **GET** /v1/orders/{id}/units | List the identified units that shipped on an order.
[**listOrders**](OrdersApi.md#listOrders) | **GET** /v1/orders | List orders, each with its sale price, fees, SKU and line items.
[**listRentalHistory**](OrdersApi.md#listRentalHistory) | **GET** /v1/rentals/history | Active rentals and history, filtered by view, status, dates, item or a search.
[**listRentals**](OrdersApi.md#listRentals) | **GET** /v1/rentals | Rentals of your items, with the ship-to and the outbound label.
[**updateAppointmentAvailability**](OrdersApi.md#updateAppointmentAvailability) | **PUT** /v1/appointments/availability | Replace your weekly appointment hours (a missing or empty day is closed).
[**updateAppointmentType**](OrdersApi.md#updateAppointmentType) | **PATCH** /v1/appointments/types/{id} | Change an appointment type; &#x60;active: false&#x60; disables it (booked appointments stand).
[**updateOrder**](OrdersApi.md#updateOrder) | **PATCH** /v1/orders/{id} | Update order (status, notes, tracking).
[**updateOrderAssignee**](OrdersApi.md#updateOrderAssignee) | **PATCH** /v1/orders/assignee | Assign many orders to a teammate, round robin across several, or unassign them (null).
[**updateOrderAssigneeById**](OrdersApi.md#updateOrderAssigneeById) | **PATCH** /v1/orders/{id}/assignee | Assign one order to a teammate, or unassign it (null).


<a name="createAppointmentBooking"></a>
# **createAppointmentBooking**
> AppointmentBookingResponse createAppointmentBooking(createAppointmentBookingRequest)

Book an open time for someone: typeId, startAt (one of the slots), timeZone, name, email, note. 409 when the time was taken.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createAppointmentBookingRequest : CreateAppointmentBookingRequest =  // CreateAppointmentBookingRequest | 
try {
    val result : AppointmentBookingResponse = apiInstance.createAppointmentBooking(createAppointmentBookingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createAppointmentBooking")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createAppointmentBooking")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAppointmentBookingRequest** | **CreateAppointmentBookingRequest**|  | [optional]

### Return type

**AppointmentBookingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAppointmentBookingCancel"></a>
# **createAppointmentBookingCancel**
> AppointmentBookingResponse createAppointmentBookingCancel(id, reasonRequest)

Cancel a booked appointment (&#x60;reason&#x60; is sent to the buyer).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
val reasonRequest : ReasonRequest =  // ReasonRequest | 
try {
    val result : AppointmentBookingResponse = apiInstance.createAppointmentBookingCancel(id, reasonRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createAppointmentBookingCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createAppointmentBookingCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **reasonRequest** | **ReasonRequest**|  | [optional]

### Return type

**AppointmentBookingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAppointmentBookingNoShow"></a>
# **createAppointmentBookingNoShow**
> AppointmentBookingResponse createAppointmentBookingNoShow(id)

Mark that the buyer did not come to a booked appointment.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : AppointmentBookingResponse = apiInstance.createAppointmentBookingNoShow(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createAppointmentBookingNoShow")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createAppointmentBookingNoShow")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**AppointmentBookingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createAppointmentBookingReschedule"></a>
# **createAppointmentBookingReschedule**
> AppointmentBookingResponse createAppointmentBookingReschedule(id, createAppointmentBookingRescheduleRequest)

Move a booked appointment to another open time (&#x60;startAt&#x60;).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
val createAppointmentBookingRescheduleRequest : CreateAppointmentBookingRescheduleRequest =  // CreateAppointmentBookingRescheduleRequest | 
try {
    val result : AppointmentBookingResponse = apiInstance.createAppointmentBookingReschedule(id, createAppointmentBookingRescheduleRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createAppointmentBookingReschedule")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createAppointmentBookingReschedule")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createAppointmentBookingRescheduleRequest** | **CreateAppointmentBookingRescheduleRequest**|  | [optional]

### Return type

**AppointmentBookingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createAppointmentType"></a>
# **createAppointmentType**
> CreateAppointmentTypeResponse createAppointmentType(createAppointmentTypeRequest)

Create an appointment type buyers can book on your store page: title, purpose, durationMinutes, location and limits.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createAppointmentTypeRequest : CreateAppointmentTypeRequest =  // CreateAppointmentTypeRequest | 
try {
    val result : CreateAppointmentTypeResponse = apiInstance.createAppointmentType(createAppointmentTypeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createAppointmentType")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createAppointmentType")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAppointmentTypeRequest** | **CreateAppointmentTypeRequest**|  | [optional]

### Return type

**CreateAppointmentTypeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createLiveShipmentLabel"></a>
# **createLiveShipmentLabel**
> CreateLiveShipmentShipResponse createLiveShipmentLabel(id)

Buy ONE label for a show box, rated for all its orders packed together; every order takes its tracking and the buyer’s extra postage is refunded.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : CreateLiveShipmentShipResponse = apiInstance.createLiveShipmentLabel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createLiveShipmentLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createLiveShipmentLabel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**CreateLiveShipmentShipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createLiveShipmentShip"></a>
# **createLiveShipmentShip**
> CreateLiveShipmentShipResponse createLiveShipmentShip(id, createLiveShipmentShipRequest)

Ship a show box with your own label: every order is marked shipped with this tracking and the buyer’s extra postage is refunded.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
val createLiveShipmentShipRequest : CreateLiveShipmentShipRequest =  // CreateLiveShipmentShipRequest | 
try {
    val result : CreateLiveShipmentShipResponse = apiInstance.createLiveShipmentShip(id, createLiveShipmentShipRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createLiveShipmentShip")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createLiveShipmentShip")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createLiveShipmentShipRequest** | **CreateLiveShipmentShipRequest**|  |

### Return type

**CreateLiveShipmentShipResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderBulkCancel"></a>
# **createOrderBulkCancel**
> CreateOrderBulkCancelResponse createOrderBulkCancel(createOrderBulkCancelRequest)

Check (confirm false, the default) or cancel (confirm true) up to 100 orders. Answers eligible and ineligible orders with the reason; on confirm only the eligible ones are cancelled. Crossly-marketplace orders refund the buyer and also need orders:refund.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderBulkCancelRequest : CreateOrderBulkCancelRequest =  // CreateOrderBulkCancelRequest | 
try {
    val result : CreateOrderBulkCancelResponse = apiInstance.createOrderBulkCancel(createOrderBulkCancelRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderBulkCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderBulkCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderBulkCancelRequest** | **CreateOrderBulkCancelRequest**|  |

### Return type

**CreateOrderBulkCancelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderBulkDelete"></a>
# **createOrderBulkDelete**
> CreateOrderBulkDeleteResponse createOrderBulkDelete(createOrderBulkDeleteRequest)

Bulk soft- or hard-delete orders by id.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderBulkDeleteRequest : CreateOrderBulkDeleteRequest =  // CreateOrderBulkDeleteRequest | 
try {
    val result : CreateOrderBulkDeleteResponse = apiInstance.createOrderBulkDelete(createOrderBulkDeleteRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderBulkDelete")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderBulkDelete")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderBulkDeleteRequest** | **CreateOrderBulkDeleteRequest**|  |

### Return type

**CreateOrderBulkDeleteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderBulkExport"></a>
# **createOrderBulkExport**
> kotlin.String createOrderBulkExport(createOrderBulkExportRequest)

Bulk export selected orders as CSV.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderBulkExportRequest : CreateOrderBulkExportRequest =  // CreateOrderBulkExportRequest | 
try {
    val result : kotlin.String = apiInstance.createOrderBulkExport(createOrderBulkExportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderBulkExport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderBulkExport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderBulkExportRequest** | **CreateOrderBulkExportRequest**|  |

### Return type

**kotlin.String**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderBulkMarkCompleted"></a>
# **createOrderBulkMarkCompleted**
> CreateOrderBulkMarkCompletedResponse createOrderBulkMarkCompleted(createOrderBulkExportRequest)

Mark orders completed. Per-order results; closed or unshipped orders (other than local pickup) are skipped with the reason.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderBulkExportRequest : CreateOrderBulkExportRequest =  // CreateOrderBulkExportRequest | 
try {
    val result : CreateOrderBulkMarkCompletedResponse = apiInstance.createOrderBulkMarkCompleted(createOrderBulkExportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderBulkMarkCompleted")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderBulkMarkCompleted")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderBulkExportRequest** | **CreateOrderBulkExportRequest**|  |

### Return type

**CreateOrderBulkMarkCompletedResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderBulkMarkDelivered"></a>
# **createOrderBulkMarkDelivered**
> CreateOrderBulkMarkCompletedResponse createOrderBulkMarkDelivered(createOrderBulkExportRequest)

Mark shipped orders delivered (fires order.delivered once each). Per-order results; closed or unshipped orders are skipped with the reason.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderBulkExportRequest : CreateOrderBulkExportRequest =  // CreateOrderBulkExportRequest | 
try {
    val result : CreateOrderBulkMarkCompletedResponse = apiInstance.createOrderBulkMarkDelivered(createOrderBulkExportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderBulkMarkDelivered")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderBulkMarkDelivered")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderBulkExportRequest** | **CreateOrderBulkExportRequest**|  |

### Return type

**CreateOrderBulkMarkCompletedResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderBulkMarkDisputed"></a>
# **createOrderBulkMarkDisputed**
> UpdatedResponse createOrderBulkMarkDisputed(createOrderBulkMarkDisputedRequest)

Bulk mark orders as disputed with a shared reason.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderBulkMarkDisputedRequest : CreateOrderBulkMarkDisputedRequest =  // CreateOrderBulkMarkDisputedRequest | 
try {
    val result : UpdatedResponse = apiInstance.createOrderBulkMarkDisputed(createOrderBulkMarkDisputedRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderBulkMarkDisputed")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderBulkMarkDisputed")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderBulkMarkDisputedRequest** | **CreateOrderBulkMarkDisputedRequest**|  |

### Return type

**UpdatedResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderBulkMarkShipped"></a>
# **createOrderBulkMarkShipped**
> CreateOrderBulkMarkShippedResponse createOrderBulkMarkShipped(createOrderBulkMarkShippedRequest)

Bulk flip status&#x3D;shipped, clear the reserved-stock marker, and notify each platform.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderBulkMarkShippedRequest : CreateOrderBulkMarkShippedRequest =  // CreateOrderBulkMarkShippedRequest | 
try {
    val result : CreateOrderBulkMarkShippedResponse = apiInstance.createOrderBulkMarkShipped(createOrderBulkMarkShippedRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderBulkMarkShipped")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderBulkMarkShipped")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderBulkMarkShippedRequest** | **CreateOrderBulkMarkShippedRequest**|  |

### Return type

**CreateOrderBulkMarkShippedResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderBulkMessage"></a>
# **createOrderBulkMessage**
> CreateOrderBulkMessageResponse createOrderBulkMessage(createOrderBulkMessageRequest)

Message the buyers of up to 100 orders: one body or saved reply (templateId), {buyer} {item} {price} {tracking} filled per order, sent on each order&#39;s channel or its existing conversation. Per-order results.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderBulkMessageRequest : CreateOrderBulkMessageRequest =  // CreateOrderBulkMessageRequest | 
try {
    val result : CreateOrderBulkMessageResponse = apiInstance.createOrderBulkMessage(createOrderBulkMessageRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderBulkMessage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderBulkMessage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderBulkMessageRequest** | **CreateOrderBulkMessageRequest**|  |

### Return type

**CreateOrderBulkMessageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderBulkPackingSlip"></a>
# **createOrderBulkPackingSlip**
> java.io.File createOrderBulkPackingSlip(createOrderBulkExportRequest)

Bulk packing slips PDF.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderBulkExportRequest : CreateOrderBulkExportRequest =  // CreateOrderBulkExportRequest | 
try {
    val result : java.io.File = apiInstance.createOrderBulkPackingSlip(createOrderBulkExportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderBulkPackingSlip")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderBulkPackingSlip")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderBulkExportRequest** | **CreateOrderBulkExportRequest**|  |

### Return type

**java.io.File**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderBulkReprintLabel"></a>
# **createOrderBulkReprintLabel**
> java.io.File createOrderBulkReprintLabel(createOrderBulkReprintLabelRequest)

One PDF of the selected orders&#39; existing shipping labels in one paper size (4x6, letter, a4, native). Buys nothing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderBulkReprintLabelRequest : CreateOrderBulkReprintLabelRequest =  // CreateOrderBulkReprintLabelRequest | 
try {
    val result : java.io.File = apiInstance.createOrderBulkReprintLabel(createOrderBulkReprintLabelRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderBulkReprintLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderBulkReprintLabel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderBulkReprintLabelRequest** | **CreateOrderBulkReprintLabelRequest**|  |

### Return type

**java.io.File**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderCancel"></a>
# **createOrderCancel**
> CreateOrderCancelResponse createOrderCancel(id, createOrderCancelRequest)

Cancel an order before it ships. Crossly-marketplace orders refund the buyer (also needs orders:refund) and restock; crossposted orders go to the marketplace, or fail not_supported_on_platform (recordOnly: true records a cancel made on the marketplace). Fires order.cancelled.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderCancelRequest : CreateOrderCancelRequest =  // CreateOrderCancelRequest | 
try {
    val result : CreateOrderCancelResponse = apiInstance.createOrderCancel(id, createOrderCancelRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderCancelRequest** | **CreateOrderCancelRequest**|  | [optional]

### Return type

**CreateOrderCancelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderCancelRequestRespond"></a>
# **createOrderCancelRequestRespond**
> CreateOrderCancelRequestRespondResponse createOrderCancelRequestRespond(id, createOrderCancelRequestRespondRequest)

Approve or decline the buyer&#39;s cancel request. Approve cancels the order on the marketplace (Crossly-marketplace orders refund the buyer: also needs orders:refund) and restocks; decline is recorded and nextStep says to decline it on the marketplace, which Crossly cannot do there yet.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderCancelRequestRespondRequest : CreateOrderCancelRequestRespondRequest =  // CreateOrderCancelRequestRespondRequest | 
try {
    val result : CreateOrderCancelRequestRespondResponse = apiInstance.createOrderCancelRequestRespond(id, createOrderCancelRequestRespondRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderCancelRequestRespond")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderCancelRequestRespond")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderCancelRequestRespondRequest** | **CreateOrderCancelRequestRespondRequest**|  | [optional]

### Return type

**CreateOrderCancelRequestRespondResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderCorrectTracking"></a>
# **createOrderCorrectTracking**
> CreateOrderCorrectTrackingResponse createOrderCorrectTracking(id, createOrderCorrectTrackingRequest)

Correct a wrong tracking number the marketplace already holds.

Replaces the order&#39;s tracking number with &#x60;trackingNumber&#x60;, on Crossly and on the marketplace, where the platform can change tracking it already has (its trackingCorrection capability): &#x60;correction&#x60; is replace (overwritten), remove_then_submit (the old number removed, then the new one sent) or submit (the platform held none). Refused with validation_error where the platform cannot change it (update it there), when the order has no tracking, its tracking came with a label (void the label instead), or it is closed or delivered; conflict while the previous tracking update is still in flight.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderCorrectTrackingRequest : CreateOrderCorrectTrackingRequest =  // CreateOrderCorrectTrackingRequest | 
try {
    val result : CreateOrderCorrectTrackingResponse = apiInstance.createOrderCorrectTracking(id, createOrderCorrectTrackingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderCorrectTracking")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderCorrectTracking")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderCorrectTrackingRequest** | **CreateOrderCorrectTrackingRequest**|  | [optional]

### Return type

**CreateOrderCorrectTrackingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderDispute"></a>
# **createOrderDispute**
> CreateOrderDisputeResponse createOrderDispute(id, createOrderDisputeRequest)

Flag an order as disputed.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderDisputeRequest : CreateOrderDisputeRequest =  // CreateOrderDisputeRequest | 
try {
    val result : CreateOrderDisputeResponse = apiInstance.createOrderDispute(id, createOrderDisputeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderDispute")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderDispute")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderDisputeRequest** | **CreateOrderDisputeRequest**|  |

### Return type

**CreateOrderDisputeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderImport"></a>
# **createOrderImport**
> CreateOrderImportResponse createOrderImport(createOrderImportRequest)

Manually (re-)pull one or more connected platforms&#39; order history for a day-window.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderImportRequest : CreateOrderImportRequest =  // CreateOrderImportRequest | 
try {
    val result : CreateOrderImportResponse = apiInstance.createOrderImport(createOrderImportRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderImport")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderImport")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderImportRequest** | **CreateOrderImportRequest**|  |

### Return type

**CreateOrderImportResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderLabel"></a>
# **createOrderLabel**
> CreateOrderLabelResponse createOrderLabel(id, createOrderLabelRequest)

Purchase a Crossly Shipping label. An order that already has a label answers 409 label_exists unless allowSecondLabel is true.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderLabelRequest : CreateOrderLabelRequest =  // CreateOrderLabelRequest | 
try {
    val result : CreateOrderLabelResponse = apiInstance.createOrderLabel(id, createOrderLabelRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderLabel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderLabelRequest** | **CreateOrderLabelRequest**|  |

### Return type

**CreateOrderLabelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderLabelPrint"></a>
# **createOrderLabelPrint**
> CreateOrderLabelPrintResponse createOrderLabelPrint(id, createOrderLabelPrintRequest)

Send the label to your print agent: mode agent (jobId), pdf (url, reason no_agent | offline | not_capable) or skipped (already_printed; pass reprint true to print again).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderLabelPrintRequest : CreateOrderLabelPrintRequest =  // CreateOrderLabelPrintRequest | 
try {
    val result : CreateOrderLabelPrintResponse = apiInstance.createOrderLabelPrint(id, createOrderLabelPrintRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderLabelPrint")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderLabelPrint")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderLabelPrintRequest** | **CreateOrderLabelPrintRequest**|  | [optional]

### Return type

**CreateOrderLabelPrintResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderLabelVoid"></a>
# **createOrderLabelVoid**
> CreateOrderLabelVoidResponse createOrderLabelVoid(id)

Void a Crossly Shipping label and refund it to the shipping wallet.

Voids the order&#39;s unused label, owes the wallet charge back in full (markup included) and sets the order back to needs_fulfillment. The refund is held as pending (&#x60;refundPendingCents&#x60;; &#x60;refundedCents&#x60; stays 0) and is credited to the shipping wallet when Crossly releases held credits. Only while the carrier has not scanned the parcel and within 30 days of purchase. &#x60;tracking.outcome&#x60; says what happens to tracking already sent to the marketplace: not_submitted, removal_queued, replace_on_next_label, or update_manually (with &#x60;platformOrderUrl&#x60;). Repeating the call returns the same result with &#x60;alreadyVoided: true&#x60; and refunds nothing again.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateOrderLabelVoidResponse = apiInstance.createOrderLabelVoid(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderLabelVoid")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderLabelVoid")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateOrderLabelVoidResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createOrderLinkListing"></a>
# **createOrderLinkListing**
> CreateOrderLinkListingResponse createOrderLinkListing(id, createOrderLinkListingRequest)

Link an unmatched sale to one of your listings (marks it sold, delists it elsewhere).

For an order whose listing is an auto-created external-sale stub. Body: { listingId, platformListingId? }. Moves the sale onto the listing&#39;s row on the order&#39;s platform (or moves the stub&#39;s row under the listing when it has none), decrements its stock like a detected sale, archives the stub, and delists the item from every other marketplace once no unit is left. 409 when the order is already linked.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderLinkListingRequest : CreateOrderLinkListingRequest =  // CreateOrderLinkListingRequest | 
try {
    val result : CreateOrderLinkListingResponse = apiInstance.createOrderLinkListing(id, createOrderLinkListingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderLinkListing")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderLinkListing")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderLinkListingRequest** | **CreateOrderLinkListingRequest**|  |

### Return type

**CreateOrderLinkListingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderMessage"></a>
# **createOrderMessage**
> CreateOrderMessageResponse createOrderMessage(id, createOrderMessageRequest)

Message the order&#39;s buyer on the marketplace.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderMessageRequest : CreateOrderMessageRequest =  // CreateOrderMessageRequest | 
try {
    val result : CreateOrderMessageResponse = apiInstance.createOrderMessage(id, createOrderMessageRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderMessage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderMessage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderMessageRequest** | **CreateOrderMessageRequest**|  |

### Return type

**CreateOrderMessageResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderOrderChat"></a>
# **createOrderOrderChat**
> OkResponse createOrderOrderChat(id, createOrderOrderChatRequest)

Send a message to the order&#39;s buyer chat on the marketplace. Mirrored into the Crossly inbox.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderOrderChatRequest : CreateOrderOrderChatRequest =  // CreateOrderOrderChatRequest | 
try {
    val result : OkResponse = apiInstance.createOrderOrderChat(id, createOrderOrderChatRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderOrderChat")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderOrderChat")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderOrderChatRequest** | **CreateOrderOrderChatRequest**|  |

### Return type

**OkResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderPackScan"></a>
# **createOrderPackScan**
> CreateOrderPackScanResponse createOrderPackScan(id, createOrderPackScanRequest)

Check a scanned item against the order being packed (a SKU, custom label, item id, unit serial or passport code; a matching unit is attached to the order): ok true with matchedBy (sku | custom_label | item_id | serial | passport), expectedQuantity and, for a unit, unit { unitId, serial, passportCode, unitsPacked }; or ok false, a blocking refusal, with reason (wrong_item | no_item | unit_unavailable | order_complete) and the expected item.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderPackScanRequest : CreateOrderPackScanRequest =  // CreateOrderPackScanRequest | 
try {
    val result : CreateOrderPackScanResponse = apiInstance.createOrderPackScan(id, createOrderPackScanRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderPackScan")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderPackScan")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderPackScanRequest** | **CreateOrderPackScanRequest**|  | [optional]

### Return type

**CreateOrderPackScanResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderPickup"></a>
# **createOrderPickup**
> CreateOrderPickupResponse createOrderPickup(createOrderPickupRequest)

Book a carrier pickup for labelled orders (one carrier per pickup; window at least an hour, up to 14 days ahead).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderPickupRequest : CreateOrderPickupRequest =  // CreateOrderPickupRequest | 
try {
    val result : CreateOrderPickupResponse = apiInstance.createOrderPickup(createOrderPickupRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderPickup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderPickup")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderPickupRequest** | **CreateOrderPickupRequest**|  |

### Return type

**CreateOrderPickupResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderPickupLabel"></a>
# **createOrderPickupLabel**
> CreateOrderPickupLabelResponse createOrderPickupLabel(id, createOrderPickupLabelRequest)

Buy the carrier label for a Crossly order the buyer collects from a pickup point (debits your shipping wallet). 402 when the wallet is short. An order that already has a label answers 409 label_exists unless allowSecondLabel is true.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
val createOrderPickupLabelRequest : CreateOrderPickupLabelRequest =  // CreateOrderPickupLabelRequest | 
try {
    val result : CreateOrderPickupLabelResponse = apiInstance.createOrderPickupLabel(id, createOrderPickupLabelRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderPickupLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderPickupLabel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createOrderPickupLabelRequest** | **CreateOrderPickupLabelRequest**|  | [optional]

### Return type

**CreateOrderPickupLabelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderPlatformLabelPackage"></a>
# **createOrderPlatformLabelPackage**
> GetOrderWhatnotShipmentResponse createOrderPlatformLabelPackage(id)

Save the package (weight oz, box inches) the marketplace prices the label from.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderWhatnotShipmentResponse = apiInstance.createOrderPlatformLabelPackage(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderPlatformLabelPackage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderPlatformLabelPackage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderWhatnotShipmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createOrderPlatformLabelPackageQuote"></a>
# **createOrderPlatformLabelPackageQuote**
> CreateOrderWhatnotPackageQuoteResponse createOrderPlatformLabelPackageQuote(id)

Quote what a change to the marketplace shipment&#39;s package costs (cents).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateOrderWhatnotPackageQuoteResponse = apiInstance.createOrderPlatformLabelPackageQuote(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderPlatformLabelPackageQuote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderPlatformLabelPackageQuote")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateOrderWhatnotPackageQuoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createOrderPlatformLabelPull"></a>
# **createOrderPlatformLabelPull**
> CreateOrderPlatformLabelPullResponse createOrderPlatformLabelPull(id)

Pull the marketplace&#39;s prepaid label into Crossly (every platform with a label descriptor).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateOrderPlatformLabelPullResponse = apiInstance.createOrderPlatformLabelPull(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderPlatformLabelPull")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderPlatformLabelPull")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateOrderPlatformLabelPullResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createOrderPlatformLabelPurchase"></a>
# **createOrderPlatformLabelPurchase**
> CreateOrderPlatformLabelPurchaseResponse createOrderPlatformLabelPurchase(id)

Buy a replacement / extra marketplace label, or have the marketplace generate it, and record it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateOrderPlatformLabelPurchaseResponse = apiInstance.createOrderPlatformLabelPurchase(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderPlatformLabelPurchase")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderPlatformLabelPurchase")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateOrderPlatformLabelPurchaseResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createOrderPlatformLabelQuote"></a>
# **createOrderPlatformLabelQuote**
> CreateOrderPlatformLabelQuoteResponse createOrderPlatformLabelQuote(id)

Quote what buying a marketplace label costs, before you are charged.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateOrderPlatformLabelQuoteResponse = apiInstance.createOrderPlatformLabelQuote(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderPlatformLabelQuote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderPlatformLabelQuote")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateOrderPlatformLabelQuoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createOrderPrintQueuePrint"></a>
# **createOrderPrintQueuePrint**
> CreateOrderPrintQueuePrintResponse createOrderPrintQueuePrint(createOrderPrintQueuePrintRequest)

Print the queue on your print agent: results per order (printed | already_printed | no_label | pull_failed | no_agent | failed, reason). Each parcel prints once; with no agent online it stops and queues nothing.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderPrintQueuePrintRequest : CreateOrderPrintQueuePrintRequest =  // CreateOrderPrintQueuePrintRequest | 
try {
    val result : CreateOrderPrintQueuePrintResponse = apiInstance.createOrderPrintQueuePrint(createOrderPrintQueuePrintRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderPrintQueuePrint")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderPrintQueuePrint")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderPrintQueuePrintRequest** | **CreateOrderPrintQueuePrintRequest**|  | [optional]

### Return type

**CreateOrderPrintQueuePrintResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderPullPlatformLabel"></a>
# **createOrderPullPlatformLabel**
> CreateOrderPullPlatformLabelResponse createOrderPullPlatformLabel(id)

Pull a pre-paid label from cookie platforms (Poshmark/Mercari).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : CreateOrderPullPlatformLabelResponse = apiInstance.createOrderPullPlatformLabel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderPullPlatformLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderPullPlatformLabel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**CreateOrderPullPlatformLabelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createOrderRate"></a>
# **createOrderRate**
> CreateOrderRateResponse createOrderRate(id, createOrderRateRequest)

Crossly Shipping rate quote for an order.

Optional add-ons, priced into every quoted rate and carried by the label bought from one: &#x60;insurance&#x60; ({ amountCents }, null &#x3D; none), &#x60;signature&#x60; (none | standard | adult) and, for a label that crosses a border, &#x60;customs&#x60; ({ contentsType, items[{ description, quantity, valueCents, hsCode?, originCountry, weightOz? }], eelPfc? }). Omitted fields follow the store’s rules; GET /v1/orders/{id}/shipping-protection returns the starting values.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderRateRequest : CreateOrderRateRequest =  // CreateOrderRateRequest | 
try {
    val result : CreateOrderRateResponse = apiInstance.createOrderRate(id, createOrderRateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderRate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderRate")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderRateRequest** | **CreateOrderRateRequest**|  |

### Return type

**CreateOrderRateResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderRefund"></a>
# **createOrderRefund**
> CreateOrderRefundResponse createOrderRefund(id, createOrderRefundRequest)

DEPRECATED: use POST /v1/orders/{id}/refunds. Full or partial refund (amount in dollars). Same idempotency and cap as /refunds: the same request twice refunds once (Idempotency-Key, else the body), never past what the buyer paid.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderRefundRequest : CreateOrderRefundRequest =  // CreateOrderRefundRequest | 
try {
    val result : CreateOrderRefundResponse = apiInstance.createOrderRefund(id, createOrderRefundRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderRefund")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderRefund")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderRefundRequest** | **CreateOrderRefundRequest**|  | [optional]

### Return type

**CreateOrderRefundResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderRefundById"></a>
# **createOrderRefundById**
> CreateOrderRefundByIdResponse createOrderRefundById(id, createOrderRefundByIdRequest)

Refund an order, in full or in part. &#x60;amount&#x60; is dollars; omit it for everything left (or the line items&#39; value). Crossly-marketplace orders refund the buyer&#39;s card; crossposted orders refund through the marketplace, or fail not_supported_on_platform. Never refunds past the order (refund_exceeds_remaining). The same request twice refunds once: send an Idempotency-Key (without one, the body is the key). A partial refund keeps the order&#39;s status. What the platform takes (full/partial, its own reason keys, a comment) is GET /v1/orders/{id}/refund-options; a request outside it fails partial_refund_unsupported, invalid_refund_reason or refund_exceeds_item_amount. Fires order.refunded.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderRefundByIdRequest : CreateOrderRefundByIdRequest =  // CreateOrderRefundByIdRequest | 
try {
    val result : CreateOrderRefundByIdResponse = apiInstance.createOrderRefundById(id, createOrderRefundByIdRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderRefundById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderRefundById")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderRefundByIdRequest** | **CreateOrderRefundByIdRequest**|  | [optional]

### Return type

**CreateOrderRefundByIdResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderRefundResolve"></a>
# **createOrderRefundResolve**
> ListOrderRefundsItem createOrderRefundResolve(id, refundId, createOrderRefundResolveRequest)

Settle an &#x60;unverified&#x60; refund (one Crossly could not confirm with the marketplace after its request was interrupted) once you have checked the marketplace: succeeded (with the amount actually refunded, dollars) or failed (nothing moved; the same Idempotency-Key can then try again). Crossly-marketplace refunds are confirmed by support instead.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val refundId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderRefundResolveRequest : CreateOrderRefundResolveRequest =  // CreateOrderRefundResolveRequest | 
try {
    val result : ListOrderRefundsItem = apiInstance.createOrderRefundResolve(id, refundId, createOrderRefundResolveRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderRefundResolve")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderRefundResolve")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **refundId** | **java.util.UUID**|  |
 **createOrderRefundResolveRequest** | **CreateOrderRefundResolveRequest**|  | [optional]

### Return type

**ListOrderRefundsItem**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderScanForm"></a>
# **createOrderScanForm**
> CreateOrderScanFormResponse createOrderScanForm(createOrderScanFormRequest)

Create SCAN forms (one per carrier account and ship-from address) for labels the carrier has not scanned yet.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val createOrderScanFormRequest : CreateOrderScanFormRequest =  // CreateOrderScanFormRequest | 
try {
    val result : CreateOrderScanFormResponse = apiInstance.createOrderScanForm(createOrderScanFormRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderScanForm")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderScanForm")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOrderScanFormRequest** | **CreateOrderScanFormRequest**|  | [optional]

### Return type

**CreateOrderScanFormResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderShipGroupLabel"></a>
# **createOrderShipGroupLabel**
> CreateOrderShipGroupLabelResponse createOrderShipGroupLabel(key, createOrderShipGroupLabelRequest)

Buy ONE label for a ship-together group (rateId from POST /v1/orders/{leadOrderId}/rates) and put its tracking on every member, telling each member&#39;s marketplace. refundShipping refunds Crossly buyers the shipping the combined label did not use (needs orders:refund).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val key : kotlin.String = key_example // kotlin.String | The group key from GET /v1/orders/ship-groups (a-… or b-…).
val createOrderShipGroupLabelRequest : CreateOrderShipGroupLabelRequest =  // CreateOrderShipGroupLabelRequest | 
try {
    val result : CreateOrderShipGroupLabelResponse = apiInstance.createOrderShipGroupLabel(key, createOrderShipGroupLabelRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderShipGroupLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderShipGroupLabel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **kotlin.String**| The group key from GET /v1/orders/ship-groups (a-… or b-…). |
 **createOrderShipGroupLabelRequest** | **CreateOrderShipGroupLabelRequest**|  | [optional]

### Return type

**CreateOrderShipGroupLabelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderTracking"></a>
# **createOrderTracking**
> CreateOrderTrackingResponse createOrderTracking(id, createOrderTrackingRequest)

Submit tracking number + carrier and notify the platform.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderTrackingRequest : CreateOrderTrackingRequest =  // CreateOrderTrackingRequest | 
try {
    val result : CreateOrderTrackingResponse = apiInstance.createOrderTracking(id, createOrderTrackingRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderTracking")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderTracking")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderTrackingRequest** | **CreateOrderTrackingRequest**|  |

### Return type

**CreateOrderTrackingResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderWhatnotLabel"></a>
# **createOrderWhatnotLabel**
> CreateOrderWhatnotLabelResponse createOrderWhatnotLabel(id, createOrderWhatnotLabelRequest)

Generate the Whatnot shipping label and record it on the order.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderWhatnotLabelRequest : CreateOrderWhatnotLabelRequest =  // CreateOrderWhatnotLabelRequest | 
try {
    val result : CreateOrderWhatnotLabelResponse = apiInstance.createOrderWhatnotLabel(id, createOrderWhatnotLabelRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderWhatnotLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderWhatnotLabel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderWhatnotLabelRequest** | **CreateOrderWhatnotLabelRequest**|  | [optional]

### Return type

**CreateOrderWhatnotLabelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderWhatnotPackage"></a>
# **createOrderWhatnotPackage**
> GetOrderWhatnotShipmentResponse createOrderWhatnotPackage(id, createOrderWhatnotPackageRequest)

Save a Whatnot shipment package (weight oz, box inches).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderWhatnotPackageRequest : CreateOrderWhatnotPackageRequest =  // CreateOrderWhatnotPackageRequest | 
try {
    val result : GetOrderWhatnotShipmentResponse = apiInstance.createOrderWhatnotPackage(id, createOrderWhatnotPackageRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderWhatnotPackage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderWhatnotPackage")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderWhatnotPackageRequest** | **CreateOrderWhatnotPackageRequest**|  |

### Return type

**GetOrderWhatnotShipmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createOrderWhatnotPackageQuote"></a>
# **createOrderWhatnotPackageQuote**
> CreateOrderWhatnotPackageQuoteResponse createOrderWhatnotPackageQuote(id, createOrderWhatnotPackageRequest)

Quote what a Whatnot package change costs (cents).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val createOrderWhatnotPackageRequest : CreateOrderWhatnotPackageRequest =  // CreateOrderWhatnotPackageRequest | 
try {
    val result : CreateOrderWhatnotPackageQuoteResponse = apiInstance.createOrderWhatnotPackageQuote(id, createOrderWhatnotPackageRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createOrderWhatnotPackageQuote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createOrderWhatnotPackageQuote")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **createOrderWhatnotPackageRequest** | **CreateOrderWhatnotPackageRequest**|  |

### Return type

**CreateOrderWhatnotPackageQuoteResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createRentalApprove"></a>
# **createRentalApprove**
> RentalResponse createRentalApprove(id)

Approve a requested rental (offers with requireApproval): the renter’s held card is charged.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : RentalResponse = apiInstance.createRentalApprove(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalApprove")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalApprove")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRentalCancel"></a>
# **createRentalCancel**
> RentalResponse createRentalCancel(id)

Cancel a booked rental that has not shipped: the renter is refunded in full.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : RentalResponse = apiInstance.createRentalCancel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalCancel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalCancel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRentalClaim"></a>
# **createRentalClaim**
> RentalResponse createRentalClaim(id, createRentalClaimRequest)

Claim part or all of the deposit (cents, a note, photo URLs): within 3 days of the return, or 14 days after the end if it never came back.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
val createRentalClaimRequest : CreateRentalClaimRequest =  // CreateRentalClaimRequest | 
try {
    val result : RentalResponse = apiInstance.createRentalClaim(id, createRentalClaimRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalClaim")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalClaim")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createRentalClaimRequest** | **CreateRentalClaimRequest**|  |

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createRentalDecline"></a>
# **createRentalDecline**
> RentalResponse createRentalDecline(id)

Decline a requested rental: the hold on the renter’s card is released.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : RentalResponse = apiInstance.createRentalDecline(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalDecline")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalDecline")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRentalDelivered"></a>
# **createRentalDelivered**
> RentalResponse createRentalDelivered(id)

Mark a rental delivered to the renter.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : RentalResponse = apiInstance.createRentalDelivered(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalDelivered")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalDelivered")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRentalExtensionDecide"></a>
# **createRentalExtensionDecide**
> CreateRentalExtensionDecideResponse createRentalExtensionDecide(id, extensionId, createRentalExtensionDecideRequest)

Approve or decline a renter’s request for more days.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
val extensionId : kotlin.String = extensionId_example // kotlin.String | 
val createRentalExtensionDecideRequest : CreateRentalExtensionDecideRequest =  // CreateRentalExtensionDecideRequest | 
try {
    val result : CreateRentalExtensionDecideResponse = apiInstance.createRentalExtensionDecide(id, extensionId, createRentalExtensionDecideRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalExtensionDecide")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalExtensionDecide")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **extensionId** | **kotlin.String**|  |
 **createRentalExtensionDecideRequest** | **CreateRentalExtensionDecideRequest**|  |

### Return type

**CreateRentalExtensionDecideResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createRentalInspect"></a>
# **createRentalInspect**
> RentalResponse createRentalInspect(id, createRentalInspectRequest)

Record the return inspection: the checklist, photos, and optionally release the deposit.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
val createRentalInspectRequest : CreateRentalInspectRequest =  // CreateRentalInspectRequest | 
try {
    val result : RentalResponse = apiInstance.createRentalInspect(id, createRentalInspectRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalInspect")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalInspect")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createRentalInspectRequest** | **CreateRentalInspectRequest**|  | [optional]

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="createRentalLabel"></a>
# **createRentalLabel**
> RentalResponse createRentalLabel(id)

Buy both labels for a booked rental: outbound to the renter, and the return label they use.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : RentalResponse = apiInstance.createRentalLabel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalLabel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalLabel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRentalNotReturned"></a>
# **createRentalNotReturned**
> RentalResponse createRentalNotReturned(id)

Report a rental not returned (14 days past due): the deposit goes to you.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : RentalResponse = apiInstance.createRentalNotReturned(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalNotReturned")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalNotReturned")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRentalReleaseDeposit"></a>
# **createRentalReleaseDeposit**
> RentalResponse createRentalReleaseDeposit(id)

Release the deposit now, without a claim.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : RentalResponse = apiInstance.createRentalReleaseDeposit(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalReleaseDeposit")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalReleaseDeposit")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRentalReturned"></a>
# **createRentalReturned**
> RentalResponse createRentalReturned(id)

Mark a rental back with you. You then have 3 days to claim damage before the deposit goes back.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : RentalResponse = apiInstance.createRentalReturned(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalReturned")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalReturned")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="createRentalShipped"></a>
# **createRentalShipped**
> RentalResponse createRentalShipped(id, createRentalShippedRequest)

Mark a booked rental shipped, with at least 2 photos of its condition as it leaves (URLs you uploaded) — the evidence any later claim is judged against.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
val createRentalShippedRequest : CreateRentalShippedRequest =  // CreateRentalShippedRequest | 
try {
    val result : RentalResponse = apiInstance.createRentalShipped(id, createRentalShippedRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#createRentalShipped")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#createRentalShipped")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **createRentalShippedRequest** | **CreateRentalShippedRequest**|  | [optional]

### Return type

**RentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="getAppointmentAvailability"></a>
# **getAppointmentAvailability**
> GetAppointmentAvailabilityResponse getAppointmentAvailability()

Your weekly appointment hours: timeZone, weekly ranges per ISO weekday (1 &#x3D; Monday) and date overrides.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : GetAppointmentAvailabilityResponse = apiInstance.getAppointmentAvailability()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getAppointmentAvailability")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getAppointmentAvailability")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetAppointmentAvailabilityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAppointmentTypeSlot"></a>
# **getAppointmentTypeSlot**
> GetAppointmentTypeSlotResponse getAppointmentTypeSlot(id, start, end, timeZone)

Open times of an appointment type between two dates (&#x60;start&#x60;, &#x60;end&#x60;: YYYY-MM-DD; &#x60;timeZone&#x60;: IANA).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
val start : kotlin.String = start_example // kotlin.String | 
val end : kotlin.String = end_example // kotlin.String | 
val timeZone : kotlin.String = timeZone_example // kotlin.String | 
try {
    val result : GetAppointmentTypeSlotResponse = apiInstance.getAppointmentTypeSlot(id, start, end, timeZone)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getAppointmentTypeSlot")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getAppointmentTypeSlot")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **start** | **kotlin.String**|  |
 **end** | **kotlin.String**|  |
 **timeZone** | **kotlin.String**|  |

### Return type

**GetAppointmentTypeSlotResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getDeviceScale"></a>
# **getDeviceScale**
> GetDeviceScaleResponse getDeviceScale(agentId, timeoutMs)

Read your USB postal scale: ok true with weightOz and stable, or ok false with reason (no_agent | not_capable | offline | failed | timeout).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val agentId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val timeoutMs : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : GetDeviceScaleResponse = apiInstance.getDeviceScale(agentId, timeoutMs)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getDeviceScale")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getDeviceScale")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **agentId** | **java.util.UUID**|  | [optional]
 **timeoutMs** | **kotlin.Int**|  | [optional]

### Return type

**GetDeviceScaleResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrder"></a>
# **getOrder**
> GetOrderResponse getOrder(id)

Get one order, with its sale price, fees, SKU and line items.

Each order carries its sale exactly as the order.created webhook sent it: salePrice, platformFee, taxCollected and shippingCharged in DOLLARS as JSON numbers (not decimal strings), feeSource (\&quot;exact\&quot; &#x3D; the fee the marketplace charged, \&quot;estimated\&quot;), sku (the SKU of the listing), quantity (units), and lineItems: one entry per order row {lineKey, listingId, inventoryItemId, platformListingId (the MARKETPLACE listing id), sku (variant SKU, else the listing SKU), variantId, quantity, unitPrice (dollars per unit, rounded to the cent), total (dollars)}. A multi-item marketplace order is one order row per line sharing platformOrderId, each with its own lineKey. detailsPending: true (the sale was recorded before its price and buyer loaded), an order with no sale, or a sale with no listing behind it has null money and lineItems [] (sku and quantity are still given when known). channel is the business channel that sold it (retail, wholesale, auction, live, world, pos), purchaseOrderRef the buyer&#39;s PO number, and trade the on-account invoice behind a wholesale order {invoiceId, invoiceNumber, invoiceStatus (open, partial, overdue, paid, void), netDays, dueAt, totalCents, amountPaidCents, balanceCents} or null, and buyerCompany the trade buyer&#39;s business {id, name}: their company (id set), else their verified business name (id null), or null on a consumer order. orderNumber is the readable order number of a Crossly sale (NNN-NNNNNNN-NNNNNNN, the same number the buyer sees); null on other platforms, whose platformOrderId is readable. Show orderNumber ?? platformOrderId; platformOrderId stays the payment reference of a Crossly sale. clientReferenceId (on the order and on each line item) is YOUR id for the listing that sold, as you set it on POST or PATCH /v1/listings; null when you gave none. Match sales by it rather than by SKU. Each line item also carries dashboardUrl, the sold listing&#39;s page in the seller dashboard (https://crossly.net/listings/&lt;id&gt;/edit).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderResponse = apiInstance.getOrder(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderCancelEligibility"></a>
# **getOrderCancelEligibility**
> GetOrderCancelEligibilityResponse getOrderCancelEligibility(id)

Whether this order can be cancelled, and which reason codes the marketplace accepts.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderCancelEligibilityResponse = apiInstance.getOrderCancelEligibility(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderCancelEligibility")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderCancelEligibility")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderCancelEligibilityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderCancelRequest"></a>
# **getOrderCancelRequest**
> GetOrderCancelRequestResponse getOrderCancelRequest(id)

The buyer&#39;s cancel request on this order (state, deadline to answer, what the buyer gets back), or null.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderCancelRequestResponse = apiInstance.getOrderCancelRequest(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderCancelRequest")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderCancelRequest")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderCancelRequestResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderCount"></a>
# **getOrderCount**
> kotlin.collections.Map&lt;kotlin.String, java.math.BigDecimal&gt; getOrderCount()

Tab badge counts by status.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : kotlin.collections.Map<kotlin.String, java.math.BigDecimal> = apiInstance.getOrderCount()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderCount")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderCount")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**kotlin.collections.Map&lt;kotlin.String, java.math.BigDecimal&gt;**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderDeliveryPhoto"></a>
# **getOrderDeliveryPhoto**
> GetOrderDeliveryPhotoResponse getOrderDeliveryPhoto(id)

The courier&#39;s delivery photo for this order, pulled automatically, with where it came from.

Crossly pulls the doorstep photo from whoever has it (the carrier API, e.g. UPS; Trackified when its tracking carries one; the marketplace when its payload does) and stores it on the order. state is found | none | not_delivered; source / sourceLabel say where it came from (\&quot;From UPS\&quot;, \&quot;Added by you\&quot;); checked lists who was asked when there is none. Carriers often attach the photo hours after delivery.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetOrderDeliveryPhotoResponse = apiInstance.getOrderDeliveryPhoto(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderDeliveryPhoto")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderDeliveryPhoto")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetOrderDeliveryPhotoResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderEvidence"></a>
# **getOrderEvidence**
> GetOrderEvidenceResponse getOrderEvidence(id)

Everything recorded about how this order was packed and how it arrived.

Returns the packing capture and its attestation verdict, the seal comparison (dispatch vs arrival), the buyer&#39;s arrival-condition state, and the identified units that shipped. Absence is reported as absence — an empty section means nothing was recorded, never that nothing happened.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetOrderEvidenceResponse = apiInstance.getOrderEvidence(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderEvidence")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderEvidence")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetOrderEvidenceResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderLabelPrint"></a>
# **getOrderLabelPrint**
> java.io.File getOrderLabelPrint(id, size, flip, parcelId)

The order&#39;s shipping label as a PDF sized for printing (cropped, upright, fitted).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val size : kotlin.String = size_example // kotlin.String | Paper. Default 4x6.
val flip : kotlin.String = flip_example // kotlin.String | Turn the label a half turn.
val parcelId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | A specific parcel's label; default the order's primary.
try {
    val result : java.io.File = apiInstance.getOrderLabelPrint(id, size, flip, parcelId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderLabelPrint")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderLabelPrint")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **size** | **kotlin.String**| Paper. Default 4x6. | [optional] [enum: 4x6, letter, a4, native]
 **flip** | **kotlin.String**| Turn the label a half turn. | [optional] [enum: 0, 1, true, false]
 **parcelId** | **java.util.UUID**| A specific parcel&#39;s label; default the order&#39;s primary. | [optional]

### Return type

**java.io.File**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderOrderChat"></a>
# **getOrderOrderChat**
> GetOrderOrderChatResponse getOrderOrderChat(id)

The order&#39;s buyer chat thread on the marketplace (separate from listing comments): { orderId, platform, messages: [{ id, sender (buyer|seller|platform), body, sentAt, attachments? }], canSend }, oldest message first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderOrderChatResponse = apiInstance.getOrderOrderChat(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderOrderChat")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderOrderChat")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderOrderChatResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderPackingSlip"></a>
# **getOrderPackingSlip**
> java.io.File getOrderPackingSlip(id)

Single-order packing slip PDF.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : java.io.File = apiInstance.getOrderPackingSlip(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderPackingSlip")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderPackingSlip")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**java.io.File**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderPickList"></a>
# **getOrderPickList**
> GetOrderPickListResponse getOrderPickList(orderIds, format, storefrontId)

The items to pull for a batch of orders, grouped by storage bin: groups[{bin, lines[{orderId, orderNumber, platform, title, sku, quantity, buyer}]}], orderCount, itemCount. orderIds (comma list, at most 500) or every order still to ship; storefrontId for one store; format&#x3D;pdf for the printable list.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val orderIds : kotlin.String = orderIds_example // kotlin.String | 
val format : kotlin.String = format_example // kotlin.String | 
val storefrontId : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderPickListResponse = apiInstance.getOrderPickList(orderIds, format, storefrontId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderPickList")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderPickList")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orderIds** | **kotlin.String**|  | [optional]
 **format** | **kotlin.String**|  | [optional] [enum: json, pdf]
 **storefrontId** | **java.util.UUID**|  | [optional]

### Return type

**GetOrderPickListResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderPlatformLabelOption"></a>
# **getOrderPlatformLabelOption**
> GetOrderPlatformLabelOptionResponse getOrderPlatformLabelOption(id)

What buying a marketplace label offers for this order (weight tiers, mailbox state).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderPlatformLabelOptionResponse = apiInstance.getOrderPlatformLabelOption(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderPlatformLabelOption")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderPlatformLabelOption")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderPlatformLabelOptionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderPlatformLabelPackingSlip"></a>
# **getOrderPlatformLabelPackingSlip**
> UrlExpiresInSecondsResponse getOrderPlatformLabelPackingSlip(id)

A fresh link to the marketplace&#39;s own packing slip PDF.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : UrlExpiresInSecondsResponse = apiInstance.getOrderPlatformLabelPackingSlip(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderPlatformLabelPackingSlip")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderPlatformLabelPackingSlip")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**UrlExpiresInSecondsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderPlatformLabelState"></a>
# **getOrderPlatformLabelState**
> GetOrderWhatnotShipmentResponse getOrderPlatformLabelState(id)

The marketplace&#39;s shipment for an order (package, label, tracking). Records a label found on it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderWhatnotShipmentResponse = apiInstance.getOrderPlatformLabelState(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderPlatformLabelState")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderPlatformLabelState")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderWhatnotShipmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderPlatformLabelUrl"></a>
# **getOrderPlatformLabelUrl**
> UrlExpiresInSecondsResponse getOrderPlatformLabelUrl(id)

A fresh, short-lived link to the marketplace&#39;s label sheet. Never stored.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : UrlExpiresInSecondsResponse = apiInstance.getOrderPlatformLabelUrl(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderPlatformLabelUrl")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderPlatformLabelUrl")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**UrlExpiresInSecondsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderPrintQueue"></a>
# **getOrderPrintQueue**
> GetOrderPrintQueueResponse getOrderPrintQueue()

The labels waiting to print: items (orderId, parcelId, platform, buyerName, itemTitle, labelReady, canPull, weightOz, ageMinutes) and agent (online, agentId, printerName, media; null when none is paired).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : GetOrderPrintQueueResponse = apiInstance.getOrderPrintQueue()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderPrintQueue")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderPrintQueue")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetOrderPrintQueueResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderProofOfDelivery"></a>
# **getOrderProofOfDelivery**
> GetOrderProofOfDeliveryResponse getOrderProofOfDelivery(id)

Proof-of-delivery evidence from the carrier&#39;s scan record (PDF, or JSON).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderProofOfDeliveryResponse = apiInstance.getOrderProofOfDelivery(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderProofOfDelivery")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderProofOfDelivery")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderProofOfDeliveryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderRefundOption"></a>
# **getOrderRefundOption**
> GetOrderRefundOptionResponse getOrderRefundOption(id)

What a refund on this order may be, from the platform&#39;s declared capability: whether Crossly can refund it at all, full and/or partial, what a partial is measured against (total &#x3D; what the buyer paid, item &#x3D; the item price only), whether it may precede shipment, the platform&#39;s own reason keys (when listed, a refund&#39;s reason must be one of them), whether a comment is sent, whether the refund IS cancelling the sale (cancelsSale: Mercari, full only), whether the window closes when the order completes (untilCompleted; windowClosed &#x3D; it has) and a one-line note on what the platform does not allow.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderRefundOptionResponse = apiInstance.getOrderRefundOption(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderRefundOption")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderRefundOption")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderRefundOptionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderSalesTax"></a>
# **getOrderSalesTax**
> GetOrderSalesTaxResponse getOrderSalesTax(id)

Who collected sales tax on one Crossly marketplace order, where, and the seller notice.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderSalesTaxResponse = apiInstance.getOrderSalesTax(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderSalesTax")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderSalesTax")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderSalesTaxResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderScanForm"></a>
# **getOrderScanForm**
> GetOrderScanFormResponse getOrderScanForm(id)

One SCAN form; a queued form is re-read from the carrier and its PDF appears once built.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetOrderScanFormResponse = apiInstance.getOrderScanForm(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderScanForm")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderScanForm")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetOrderScanFormResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderShipGroup"></a>
# **getOrderShipGroup**
> GetOrderShipGroupResponse getOrderShipGroup(key)

One ship-together group. 404 once a member shipped or was cancelled.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val key : kotlin.String = key_example // kotlin.String | The group key from GET /v1/orders/ship-groups (a-… or b-…).
try {
    val result : GetOrderShipGroupResponse = apiInstance.getOrderShipGroup(key)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderShipGroup")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderShipGroup")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **kotlin.String**| The group key from GET /v1/orders/ship-groups (a-… or b-…). |

### Return type

**GetOrderShipGroupResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderShipment"></a>
# **getOrderShipment**
> GetOrderShipmentResponse getOrderShipment(id)

List the parcels an order shipped in.

An order can ship in more than one box: eBay allows a second label, Poshmark sells up to ten additional ones, and a bundle can need two. The order record carries only the PRIMARY parcel, so this is the only place the rest are visible. totalLabelCostCents sums every non-voided parcel — reading label cost off the order understates a multi-parcel order by a whole label.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderShipmentResponse = apiInstance.getOrderShipment(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderShipment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderShipment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderShipmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderShippingProtection"></a>
# **getOrderShippingProtection**
> GetOrderShippingProtectionResponse getOrderShippingProtection(id)

Insurance, signature and customs starting values for a Crossly Shipping label.

The store’s protection rules (insure orders over an amount, require a signature over an amount) applied to this order’s total, whether the label crosses a border and, when it does, the order’s lines as customs items. Send any of insurance / signature / customs on POST /v1/orders/{id}/rates to change them; the quoted rates include the add-on cost and the label bought from one carries them.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderShippingProtectionResponse = apiInstance.getOrderShippingProtection(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderShippingProtection")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderShippingProtection")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderShippingProtectionResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderSuggestedParcel"></a>
# **getOrderSuggestedParcel**
> GetOrderSuggestedParcelResponse getOrderSuggestedParcel(id)

The suggested parcel for this order: source (learned | box | item | none), presetId, presetName, lengthIn, widthIn, heightIn, weightOz, sampleSize.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderSuggestedParcelResponse = apiInstance.getOrderSuggestedParcel(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderSuggestedParcel")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderSuggestedParcel")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderSuggestedParcelResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderWhatnotPackingSlip"></a>
# **getOrderWhatnotPackingSlip**
> UrlExpiresInSecondsResponse getOrderWhatnotPackingSlip(id)

A fresh link to Whatnot&#39;s packing slip PDF.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : UrlExpiresInSecondsResponse = apiInstance.getOrderWhatnotPackingSlip(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderWhatnotPackingSlip")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderWhatnotPackingSlip")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**UrlExpiresInSecondsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOrderWhatnotShipment"></a>
# **getOrderWhatnotShipment**
> GetOrderWhatnotShipmentResponse getOrderWhatnotShipment(id)

Whatnot shipment for an order (package, label, tracking). Records a label found on it.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : GetOrderWhatnotShipmentResponse = apiInstance.getOrderWhatnotShipment(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getOrderWhatnotShipment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getOrderWhatnotShipment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**GetOrderWhatnotShipmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getRental"></a>
# **getRental**
> GetRentalResponse getRental(id)

One rental: its timeline, both sides’ condition photos, payments, extensions and what can be done next.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : GetRentalResponse = apiInstance.getRental(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getRental")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getRental")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**GetRentalResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getRentalCalendar"></a>
# **getRentalCalendar**
> GetRentalCalendarResponse getRentalCalendar(from, to, platformListingId)

Every rentable item’s bookings (per unit), turnaround buffers and blackouts between two dates (≤ 93 days).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val from : kotlin.String = from_example // kotlin.String | 
val to : kotlin.String = to_example // kotlin.String | 
val platformListingId : kotlin.String = platformListingId_example // kotlin.String | 
try {
    val result : GetRentalCalendarResponse = apiInstance.getRentalCalendar(from, to, platformListingId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getRentalCalendar")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getRentalCalendar")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **kotlin.String**|  |
 **to** | **kotlin.String**|  |
 **platformListingId** | **kotlin.String**|  | [optional]

### Return type

**GetRentalCalendarResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getRentalInventory"></a>
# **getRentalInventory**
> GetRentalInventoryResponse getRentalInventory(inventoryItemId)

An inventory item’s rentals: units out with a renter now (reserved on the item), upcoming bookings and returns waiting for inspection.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val inventoryItemId : kotlin.String = inventoryItemId_example // kotlin.String | 
try {
    val result : GetRentalInventoryResponse = apiInstance.getRentalInventory(inventoryItemId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#getRentalInventory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#getRentalInventory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inventoryItemId** | **kotlin.String**|  |

### Return type

**GetRentalInventoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listAppointmentBookings"></a>
# **listAppointmentBookings**
> ListAppointmentBookingsResponse listAppointmentBookings(`when`, cursor, limit)

Booked appointments: &#x60;when&#x3D;upcoming&#x60; (default, soonest first) or &#x60;past&#x60; (latest first); page with &#x60;cursor&#x60;.

Each: id, typeId, typeTitle, startsAt, endsAt, timeZone, status (confirmed | pending | cancelled | no_show | completed), invitee { name, email }, buyerUserId, location. Appointments are booked on Calendoro, one account per store; &#x60;meta.enabled&#x60; is false when Calendoro is not switched on for Crossly.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val `when` : kotlin.String = `when`_example // kotlin.String | upcoming (default): from now on, soonest first; past: before now, latest first.
val cursor : kotlin.String = cursor_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListAppointmentBookingsResponse = apiInstance.listAppointmentBookings(`when`, cursor, limit)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listAppointmentBookings")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listAppointmentBookings")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **&#x60;when&#x60;** | **kotlin.String**| upcoming (default): from now on, soonest first; past: before now, latest first. | [optional] [enum: upcoming, past]
 **cursor** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListAppointmentBookingsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listAppointmentTypes"></a>
# **listAppointmentTypes**
> ListAppointmentTypesResponse listAppointmentTypes()

Your appointment types (viewings, consignment intake, authentication checks, calls), disabled ones too.

Each: id, title, purpose, durationMinutes, location { kind: in_person | phone | video, value }, buffers, minimumNoticeMinutes, maxHorizonDays, active. Appointments are booked on Calendoro, one account per store; &#x60;meta.enabled&#x60; is false when Calendoro is not switched on for Crossly.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : ListAppointmentTypesResponse = apiInstance.listAppointmentTypes()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listAppointmentTypes")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listAppointmentTypes")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListAppointmentTypesResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLayaways"></a>
# **listLayaways**
> ListLayawaysResponse listLayaways()

Your items on layaway (active and paid off). Do not ship an active one: its order moves to needs_fulfillment when paid in full.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : ListLayawaysResponse = apiInstance.listLayaways()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listLayaways")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listLayaways")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListLayawaysResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLiveShipments"></a>
# **listLiveShipments**
> ListLiveShipmentsResponse listLiveShipments(streamId, status)

Your show boxes: every buyer’s orders from one live show, to ship together.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val streamId : kotlin.String = streamId_example // kotlin.String | 
val status : kotlin.String = status_example // kotlin.String | 
try {
    val result : ListLiveShipmentsResponse = apiInstance.listLiveShipments(streamId, status)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listLiveShipments")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listLiveShipments")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **streamId** | **kotlin.String**|  | [optional]
 **status** | **kotlin.String**|  | [optional] [enum: open, shipped]

### Return type

**ListLiveShipmentsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listLiveStreamVaultFulfilment"></a>
# **listLiveStreamVaultFulfilment**
> ListLiveStreamVaultFulfilmentResponse listLiveStreamVaultFulfilment(id)

A show’s sales the Crossly vault ships, oldest first: each order, whether the vault is shipping it, waits for its ship fee or shipped it, and the tracking.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListLiveStreamVaultFulfilmentResponse = apiInstance.listLiveStreamVaultFulfilment(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listLiveStreamVaultFulfilment")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listLiveStreamVaultFulfilment")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListLiveStreamVaultFulfilmentResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listOrderCancelRequests"></a>
# **listOrderCancelRequests**
> ListOrderCancelRequestsResponse listOrderCancelRequests()

Buyer cancel requests still waiting on you, newest first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : ListOrderCancelRequestsResponse = apiInstance.listOrderCancelRequests()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listOrderCancelRequests")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listOrderCancelRequests")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListOrderCancelRequestsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listOrderPickupReady"></a>
# **listOrderPickupReady**
> ListOrderPickupReadyResponse listOrderPickupReady()

Orders with a purchased Crossly Shipping label a courier can collect or a SCAN form can cover, grouped by carrier.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : ListOrderPickupReadyResponse = apiInstance.listOrderPickupReady()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listOrderPickupReady")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listOrderPickupReady")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListOrderPickupReadyResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listOrderPickups"></a>
# **listOrderPickups**
> ListOrderPickupsResponse listOrderPickups()

Booked carrier pickups, newest first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : ListOrderPickupsResponse = apiInstance.listOrderPickups()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listOrderPickups")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listOrderPickups")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListOrderPickupsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listOrderRefunds"></a>
# **listOrderRefunds**
> ListOrderRefundsResponse listOrderRefunds(id)

Every refund requested on this order through the API or a cancel, newest first (amounts in dollars).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
try {
    val result : ListOrderRefundsResponse = apiInstance.listOrderRefunds(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listOrderRefunds")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listOrderRefunds")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |

### Return type

**ListOrderRefundsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listOrderScanForms"></a>
# **listOrderScanForms**
> ListOrderScanFormsResponse listOrderScanForms()

SCAN forms, newest first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : ListOrderScanFormsResponse = apiInstance.listOrderScanForms()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listOrderScanForms")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listOrderScanForms")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListOrderScanFormsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listOrderShipGroups"></a>
# **listOrderShipGroups**
> ListOrderShipGroupsResponse listOrderShipGroups()

Unshipped orders that go to the same buyer at the same address (any marketplace), grouped so they can ship as one parcel with one label. Biggest group first.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : ListOrderShipGroupsResponse = apiInstance.listOrderShipGroups()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listOrderShipGroups")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listOrderShipGroups")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListOrderShipGroupsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listOrderUnits"></a>
# **listOrderUnits**
> ListOrderUnitsResponse listOrderUnits(id)

List the identified units that shipped on an order.

The dispute-time read: what physically went out. An empty list means no identity was recorded, which is not the same as the order having no units.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : ListOrderUnitsResponse = apiInstance.listOrderUnits(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listOrderUnits")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listOrderUnits")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |

### Return type

**ListOrderUnitsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listOrders"></a>
# **listOrders**
> ListOrdersResponse listOrders(page, limit, status, platform, channel, details, unlinked, orderNumber, updatedSince, assignee, clientReferenceId)

List orders, each with its sale price, fees, SKU and line items.

Each order carries its sale exactly as the order.created webhook sent it: salePrice, platformFee, taxCollected and shippingCharged in DOLLARS as JSON numbers (not decimal strings), feeSource (\&quot;exact\&quot; &#x3D; the fee the marketplace charged, \&quot;estimated\&quot;), sku (the SKU of the listing), quantity (units), and lineItems: one entry per order row {lineKey, listingId, inventoryItemId, platformListingId (the MARKETPLACE listing id), sku (variant SKU, else the listing SKU), variantId, quantity, unitPrice (dollars per unit, rounded to the cent), total (dollars)}. A multi-item marketplace order is one order row per line sharing platformOrderId, each with its own lineKey. detailsPending: true (the sale was recorded before its price and buyer loaded), an order with no sale, or a sale with no listing behind it has null money and lineItems [] (sku and quantity are still given when known). channel is the business channel that sold it (retail, wholesale, auction, live, world, pos), purchaseOrderRef the buyer&#39;s PO number, and trade the on-account invoice behind a wholesale order {invoiceId, invoiceNumber, invoiceStatus (open, partial, overdue, paid, void), netDays, dueAt, totalCents, amountPaidCents, balanceCents} or null, and buyerCompany the trade buyer&#39;s business {id, name}: their company (id set), else their verified business name (id null), or null on a consumer order. orderNumber is the readable order number of a Crossly sale (NNN-NNNNNNN-NNNNNNN, the same number the buyer sees); null on other platforms, whose platformOrderId is readable. Show orderNumber ?? platformOrderId; platformOrderId stays the payment reference of a Crossly sale. clientReferenceId (on the order and on each line item) is YOUR id for the listing that sold, as you set it on POST or PATCH /v1/listings; null when you gave none. Match sales by it rather than by SKU. Each line item also carries dashboardUrl, the sold listing&#39;s page in the seller dashboard (https://crossly.net/listings/&lt;id&gt;/edit).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val page : kotlin.Int = 56 // kotlin.Int | 
val limit : kotlin.Int = 56 // kotlin.Int | 
val status : kotlin.String = status_example // kotlin.String | 
val platform : kotlin.String = platform_example // kotlin.String | 
val channel : kotlin.String = channel_example // kotlin.String | Only orders sold through this business channel (e.g. wholesale).
val details : kotlin.String = details_example // kotlin.String | pending = only orders whose sale details (price, buyer) have not loaded yet.
val unlinked : kotlin.String = unlinked_example // kotlin.String | 1 or true = only orders whose sale is not linked to any listing (an orphan sale).
val orderNumber : kotlin.String = orderNumber_example // kotlin.String | Find an order by the number the buyer quotes: a Crossly order number (NNN-NNNNNNN-NNNNNNN, also accepted without dashes or with a leading #) or a marketplace order id (exact match on platformOrderId).
val updatedSince : java.time.OffsetDateTime = 2013-10-20T19:20:30+01:00 // java.time.OffsetDateTime | Only orders created or changed at or after this time (ISO 8601): poll with the time of your last call to catch new orders and status/tracking changes.
val assignee : kotlin.String = assignee_example // kotlin.String | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id.
val clientReferenceId : kotlin.String = clientReferenceId_example // kotlin.String | Only rows whose listing carries this clientReferenceId of yours (your own item id, set on POST or PATCH /v1/listings).
try {
    val result : ListOrdersResponse = apiInstance.listOrders(page, limit, status, platform, channel, details, unlinked, orderNumber, updatedSince, assignee, clientReferenceId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listOrders")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listOrders")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **kotlin.Int**|  | [optional] [default to 1]
 **limit** | **kotlin.Int**|  | [optional] [default to 25]
 **status** | **kotlin.String**|  | [optional]
 **platform** | **kotlin.String**|  | [optional]
 **channel** | **kotlin.String**| Only orders sold through this business channel (e.g. wholesale). | [optional] [enum: retail, wholesale, auction, live, world, pos, rental]
 **details** | **kotlin.String**| pending &#x3D; only orders whose sale details (price, buyer) have not loaded yet. | [optional] [enum: pending]
 **unlinked** | **kotlin.String**| 1 or true &#x3D; only orders whose sale is not linked to any listing (an orphan sale). | [optional] [enum: 1, true, 0, false]
 **orderNumber** | **kotlin.String**| Find an order by the number the buyer quotes: a Crossly order number (NNN-NNNNNNN-NNNNNNN, also accepted without dashes or with a leading #) or a marketplace order id (exact match on platformOrderId). | [optional]
 **updatedSince** | **java.time.OffsetDateTime**| Only orders created or changed at or after this time (ISO 8601): poll with the time of your last call to catch new orders and status/tracking changes. | [optional]
 **assignee** | **kotlin.String**| Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | [optional]
 **clientReferenceId** | **kotlin.String**| Only rows whose listing carries this clientReferenceId of yours (your own item id, set on POST or PATCH /v1/listings). | [optional]

### Return type

**ListOrdersResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listRentalHistory"></a>
# **listRentalHistory**
> ListRentalHistoryResponse listRentalHistory(view, status, q, from, to, platformListingId, limit, offset)

Active rentals and history, filtered by view, status, dates, item or a search.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val view : kotlin.String = view_example // kotlin.String | 
val status : kotlin.collections.List<kotlin.String> =  // kotlin.collections.List<kotlin.String> | 
val q : kotlin.String = q_example // kotlin.String | 
val from : kotlin.String = from_example // kotlin.String | 
val to : kotlin.String = to_example // kotlin.String | 
val platformListingId : kotlin.String = platformListingId_example // kotlin.String | 
val limit : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
val offset : java.math.BigDecimal = 8.14 // java.math.BigDecimal | 
try {
    val result : ListRentalHistoryResponse = apiInstance.listRentalHistory(view, status, q, from, to, platformListingId, limit, offset)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listRentalHistory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listRentalHistory")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **view** | **kotlin.String**|  | [optional] [enum: active, all, history]
 **status** | **kotlin.collections.List&lt;kotlin.String&gt;**|  | [optional]
 **q** | **kotlin.String**|  | [optional]
 **from** | **kotlin.String**|  | [optional]
 **to** | **kotlin.String**|  | [optional]
 **platformListingId** | **kotlin.String**|  | [optional]
 **limit** | **java.math.BigDecimal**|  | [optional]
 **offset** | **java.math.BigDecimal**|  | [optional]

### Return type

**ListRentalHistoryResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="listRentals"></a>
# **listRentals**
> ListRentalsResponse listRentals()

Rentals of your items, with the ship-to and the outbound label.

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : ListRentalsResponse = apiInstance.listRentals()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#listRentals")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#listRentals")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListRentalsResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="updateAppointmentAvailability"></a>
# **updateAppointmentAvailability**
> UpdateAppointmentAvailabilityResponse updateAppointmentAvailability(updateAppointmentAvailabilityRequest)

Replace your weekly appointment hours (a missing or empty day is closed).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val updateAppointmentAvailabilityRequest : UpdateAppointmentAvailabilityRequest =  // UpdateAppointmentAvailabilityRequest | 
try {
    val result : UpdateAppointmentAvailabilityResponse = apiInstance.updateAppointmentAvailability(updateAppointmentAvailabilityRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#updateAppointmentAvailability")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#updateAppointmentAvailability")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAppointmentAvailabilityRequest** | **UpdateAppointmentAvailabilityRequest**|  | [optional]

### Return type

**UpdateAppointmentAvailabilityResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateAppointmentType"></a>
# **updateAppointmentType**
> CreateAppointmentTypeResponse updateAppointmentType(id, updateAppointmentTypeRequest)

Change an appointment type; &#x60;active: false&#x60; disables it (booked appointments stand).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateAppointmentTypeRequest : UpdateAppointmentTypeRequest =  // UpdateAppointmentTypeRequest | 
try {
    val result : CreateAppointmentTypeResponse = apiInstance.updateAppointmentType(id, updateAppointmentTypeRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#updateAppointmentType")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#updateAppointmentType")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **kotlin.String**|  |
 **updateAppointmentTypeRequest** | **UpdateAppointmentTypeRequest**|  | [optional]

### Return type

**CreateAppointmentTypeResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateOrder"></a>
# **updateOrder**
> UpdateOrderResponse updateOrder(id, updateOrderRequest)

Update order (status, notes, tracking).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : java.util.UUID = 38400000-8cf0-11bd-b23e-10b96e4ef00d // java.util.UUID | 
val updateOrderRequest : UpdateOrderRequest =  // UpdateOrderRequest | 
try {
    val result : UpdateOrderResponse = apiInstance.updateOrder(id, updateOrderRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#updateOrder")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#updateOrder")
    e.printStackTrace()
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **java.util.UUID**|  |
 **updateOrderRequest** | **UpdateOrderRequest**|  |

### Return type

**UpdateOrderResponse**

### Authorization


Configure PersonalAccessToken:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateOrderAssignee"></a>
# **updateOrderAssignee**
> UpdateOrderAssigneeResponse updateOrderAssignee()

Assign many orders to a teammate, round robin across several, or unassign them (null).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
try {
    val result : UpdateOrderAssigneeResponse = apiInstance.updateOrderAssignee()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#updateOrderAssignee")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#updateOrderAssignee")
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

<a name="updateOrderAssigneeById"></a>
# **updateOrderAssigneeById**
> UpdateOrderAssigneeByIdResponse updateOrderAssigneeById(id)

Assign one order to a teammate, or unassign it (null).

### Example
```kotlin
// Import classes:
//import net.crossly.infrastructure.*
//import net.crossly.models.*

val apiInstance = OrdersApi()
val id : kotlin.String = id_example // kotlin.String | 
try {
    val result : UpdateOrderAssigneeByIdResponse = apiInstance.updateOrderAssigneeById(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling OrdersApi#updateOrderAssigneeById")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling OrdersApi#updateOrderAssigneeById")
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


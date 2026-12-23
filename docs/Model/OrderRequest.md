# OrderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | Order type. Only \&quot;online\&quot; is supported for online payments. |
**processingMode** | **string** | automatic — MP processes all transactions immediately in a single stage. manual — transactions are processed in configurable stages; use the /process endpoint to trigger processing after creation. | [optional]
**captureMode** | **string** | automatic — authorize and capture funds at the same time. manual — authorize only (reserve funds); capture later with /capture endpoint. automatic_async — order may remain in status&#x3D;processing while awaiting async update; final status delivered via webhook. | [optional]
**totalAmount** | **string** | Total amount to be paid as a decimal string. Must equal the sum of all payment transaction amounts. Example: \&quot;100.00\&quot;. |
**externalReference** | **string** | Your internal order reference ID. Returned in all order responses. | [optional]
**description** | **string** | Description of the purchased product or service. | [optional]
**payer** | [**\Eloom\MercadoPagoApi\Model\OrderPayer**](OrderPayer.md) |  |
**transactions** | [**\Eloom\MercadoPagoApi\Model\OrderTransactions**](OrderTransactions.md) |  |
**config** | [**\Eloom\MercadoPagoApi\Model\OrderConfig**](OrderConfig.md) |  | [optional]
**items** | [**\Eloom\MercadoPagoApi\Model\OrderItem[]**](OrderItem.md) | Items included in the order. | [optional]
**shipment** | [**\Eloom\MercadoPagoApi\Model\OrderShipment**](OrderShipment.md) |  | [optional]
**additionalInfo** | [**\Eloom\MercadoPagoApi\Model\OrderRequestAdditionalInfo**](OrderRequestAdditionalInfo.md) |  | [optional]
**integrationData** | [**\Eloom\MercadoPagoApi\Model\OrderRequestIntegrationData**](OrderRequestIntegrationData.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

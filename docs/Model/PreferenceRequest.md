# PreferenceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**\Eloom\MercadoPagoApi\Model\PreferenceItem[]**](PreferenceItem.md) | List of products/services being purchased |
**payer** | [**\Eloom\MercadoPagoApi\Model\PreferencePayer**](PreferencePayer.md) |  | [optional]
**paymentMethods** | [**\Eloom\MercadoPagoApi\Model\PreferencePaymentMethods**](PreferencePaymentMethods.md) |  | [optional]
**shipments** | [**\Eloom\MercadoPagoApi\Model\PreferenceShipments**](PreferenceShipments.md) |  | [optional]
**backUrls** | [**\Eloom\MercadoPagoApi\Model\PreferenceBackUrls**](PreferenceBackUrls.md) |  | [optional]
**notificationUrl** | **string** | URL for IPN notifications. DEPRECATED — use Webhooks instead. | [optional]
**statementDescriptor** | **string** | Text on the payer&#39;s card statement. Max 22 chars. | [optional]
**additionalInfo** | **string** | Free-text additional info (returned in webhook notifications) | [optional]
**autoReturn** | **string** | approved — auto-redirect to success URL on approved payments; all — auto-redirect for any final status. | [optional]
**externalReference** | **string** | Your internal order reference. Returned in webhook payloads. | [optional]
**expires** | **bool** | Whether this preference has an expiry window | [optional] [default to false]
**expirationDateFrom** | **\DateTime** | Preference activation start time (ISO 8601) | [optional]
**expirationDateTo** | **\DateTime** | Preference expiration time (ISO 8601) | [optional]
**marketplace** | **string** | Marketplace identifier | [optional]
**marketplaceFee** | **float** | Marketplace fee charged to the seller | [optional]
**differentialPricing** | [**\Eloom\MercadoPagoApi\Model\PreferenceRequestDifferentialPricing**](PreferenceRequestDifferentialPricing.md) |  | [optional]
**binaryMode** | **bool** |  | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

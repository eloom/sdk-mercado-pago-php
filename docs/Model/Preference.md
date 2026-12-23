# Preference

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Preference unique identifier | [optional]
**initPoint** | **string** | Production checkout URL. Redirect your payer here to complete payment. | [optional]
**items** | [**\Eloom\MercadoPagoApi\Model\PreferenceItem[]**](PreferenceItem.md) |  | [optional]
**payer** | [**\Eloom\MercadoPagoApi\Model\PreferencePayer**](PreferencePayer.md) |  | [optional]
**paymentMethods** | [**\Eloom\MercadoPagoApi\Model\PreferencePaymentMethods**](PreferencePaymentMethods.md) |  | [optional]
**backUrls** | [**\Eloom\MercadoPagoApi\Model\PreferenceBackUrls**](PreferenceBackUrls.md) |  | [optional]
**externalReference** | **string** |  | [optional]
**dateCreated** | **\DateTime** |  | [optional]
**lastUpdated** | **\DateTime** |  | [optional]
**totalAmount** | **float** |  | [optional]
**expires** | **bool** |  | [optional]
**expirationDateFrom** | **\DateTime** |  | [optional]
**expirationDateTo** | **\DateTime** |  | [optional]
**collectorId** | **int** |  | [optional]
**clientId** | **string** |  | [optional]
**marketplace** | **string** |  | [optional]
**marketplaceFee** | **float** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

# Card

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Card unique identifier | [optional]
**customerId** | **string** |  | [optional]
**firstSixDigits** | **string** | First 6 digits of card (BIN — identifies issuer and type) | [optional]
**lastFourDigits** | **string** | Last 4 digits of card | [optional]
**expirationMonth** | **int** |  | [optional]
**expirationYear** | **int** |  | [optional]
**dateCreated** | **\DateTime** |  | [optional]
**dateLastUpdated** | **\DateTime** |  | [optional]
**cardholder** | [**\Eloom\MercadoPagoApi\Model\CardCardholder**](CardCardholder.md) |  | [optional]
**paymentMethod** | [**\Eloom\MercadoPagoApi\Model\CardPaymentMethod**](CardPaymentMethod.md) |  | [optional]
**issuer** | [**\Eloom\MercadoPagoApi\Model\GetInstallments200ResponseInnerIssuer**](GetInstallments200ResponseInnerIssuer.md) |  | [optional]
**securityCode** | [**\Eloom\MercadoPagoApi\Model\CardSecurityCode**](CardSecurityCode.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

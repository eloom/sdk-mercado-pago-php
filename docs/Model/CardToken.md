# CardToken

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Token unique identifier — use as the &#x60;token&#x60; field in payments | [optional]
**firstSixDigits** | **string** |  | [optional]
**lastFourDigits** | **string** |  | [optional]
**expirationMonth** | **int** |  | [optional]
**expirationYear** | **int** |  | [optional]
**dateCreated** | **\DateTime** |  | [optional]
**dateDue** | **\DateTime** | Token expiry (7 days after creation) | [optional]
**luhnValidation** | **bool** |  | [optional]
**status** | **string** |  | [optional]
**cardId** | **string** | Linked saved card ID (if token was created from a saved card) | [optional]
**cardholder** | [**\Eloom\MercadoPagoApi\Model\CardTokenCardholder**](CardTokenCardholder.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

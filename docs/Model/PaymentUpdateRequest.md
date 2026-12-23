# PaymentUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**capture** | **bool** | Set true to capture an authorized payment. | [optional]
**status** | **string** | Set to cancelled to cancel an authorized payment. | [optional]
**transactionAmount** | **float** | Partial capture amount (must be ≤ original authorized amount). | [optional]
**dateOfExpiration** | **\DateTime** | New expiration date for cash payment methods. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

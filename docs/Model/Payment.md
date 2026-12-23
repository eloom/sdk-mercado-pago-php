# Payment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Payment unique identifier | [optional]
**dateCreated** | **\DateTime** |  | [optional]
**dateApproved** | **\DateTime** |  | [optional]
**dateLastUpdated** | **\DateTime** |  | [optional]
**dateOfExpiration** | **\DateTime** |  | [optional]
**moneyReleaseDate** | **\DateTime** |  | [optional]
**operationType** | **string** |  | [optional]
**issuerId** | **string** |  | [optional]
**paymentMethodId** | **string** |  | [optional]
**paymentTypeId** | **string** |  | [optional]
**status** | **string** | Current payment status. Key values: approved — payment completed successfully; pending — awaiting payer action (e.g., Boleto payment); in_process — under review; rejected — payment declined. | [optional]
**statusDetail** | **string** | Detailed reason for the current status | [optional]
**currencyId** | [**\Eloom\MercadoPagoApi\Model\CurrencyId**](CurrencyId.md) |  | [optional]
**description** | **string** |  | [optional]
**payer** | [**\Eloom\MercadoPagoApi\Model\PaymentPayer**](PaymentPayer.md) |  | [optional]
**metadata** | **array<string,mixed>** |  | [optional]
**additionalInfo** | **object** |  | [optional]
**externalReference** | **string** |  | [optional]
**transactionAmount** | **float** | Original payment amount (decimal, not cents) | [optional]
**transactionAmountRefunded** | **float** | Total amount refunded so far | [optional]
**couponAmount** | **float** |  | [optional]
**transactionDetails** | [**\Eloom\MercadoPagoApi\Model\PaymentTransactionDetails**](PaymentTransactionDetails.md) |  | [optional]
**captured** | **bool** |  | [optional]
**binaryMode** | **bool** |  | [optional]
**statementDescriptor** | **string** |  | [optional]
**installments** | **int** |  | [optional]
**card** | [**\Eloom\MercadoPagoApi\Model\PaymentCard**](PaymentCard.md) |  | [optional]
**notificationUrl** | **string** |  | [optional]
**processingMode** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

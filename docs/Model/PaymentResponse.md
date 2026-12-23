# PaymentResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**paymentId** | **string** | Unique payment identifier |
**status** | **string** | Current payment status |
**amount** | **float** | Payment amount |
**currency** | **string** | Payment currency |
**transactionId** | **string** | External transaction identifier from payment processor | [optional]
**createdAt** | **\DateTime** | Payment creation timestamp |
**updatedAt** | **\DateTime** | Last update timestamp | [optional]
**fees** | [**\Eloom\MercadoPagoApi\Model\PaymentFees**](PaymentFees.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

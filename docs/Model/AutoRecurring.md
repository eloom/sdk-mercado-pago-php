# AutoRecurring

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**frequency** | **int** | Billing interval (e.g., 1 for monthly, 7 for weekly) |
**frequencyType** | **string** | Unit for the billing interval |
**transactionAmount** | **float** | Amount to charge each cycle (decimal, not cents) |
**currencyId** | [**\Eloom\MercadoPagoApi\Model\CurrencyId**](CurrencyId.md) |  |
**freeTrial** | [**\Eloom\MercadoPagoApi\Model\AutoRecurringFreeTrial**](AutoRecurringFreeTrial.md) |  | [optional]
**repetitions** | **int** | Total number of billing cycles (null &#x3D; indefinite) | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

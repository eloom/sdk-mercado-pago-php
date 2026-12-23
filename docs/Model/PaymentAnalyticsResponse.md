# PaymentAnalyticsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**averageTransactionAmount** | **float** | Average transaction amount in the period | [optional]
**totalVolume** | **float** | Total payment volume in the specified currency |
**failedTransactions** | **int** | Number of failed transactions | [optional]
**currency** | **string** | Currency for monetary values | [optional]
**totalTransactions** | **int** | Total number of transactions in the period |
**period** | [**\Eloom\MercadoPagoApi\Model\PaymentAnalyticsResponsePeriod**](PaymentAnalyticsResponsePeriod.md) |  |
**successRate** | **float** | Payment success rate as a percentage |
**successfulTransactions** | **int** | Number of successful transactions | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

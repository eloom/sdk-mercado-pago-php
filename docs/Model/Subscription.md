# Subscription

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional]
**payerId** | **int** |  | [optional]
**payerEmail** | **string** |  | [optional]
**preapprovalPlanId** | **string** |  | [optional]
**reason** | **string** |  | [optional]
**externalReference** | **string** |  | [optional]
**status** | **string** |  | [optional]
**dateCreated** | **\DateTime** |  | [optional]
**lastModified** | **\DateTime** |  | [optional]
**autoRecurring** | [**\Eloom\MercadoPagoApi\Model\AutoRecurring**](AutoRecurring.md) |  | [optional]
**summarized** | [**\Eloom\MercadoPagoApi\Model\SubscriptionSummarized**](SubscriptionSummarized.md) |  | [optional]
**nextPaymentDate** | **\DateTime** |  | [optional]
**paymentMethodId** | **string** |  | [optional]
**cardId** | **int** |  | [optional]
**initPoint** | **string** | Authorization URL — send payer here to confirm subscription | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

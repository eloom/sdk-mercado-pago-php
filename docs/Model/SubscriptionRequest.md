# SubscriptionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**preapprovalPlanId** | **string** | Reference a previously created plan (recommended) | [optional]
**reason** | **string** | Subscription description shown to payer |
**payerEmail** | **string** | Payer&#39;s email address |
**cardTokenId** | **string** | Card token for credit card subscriptions | [optional]
**autoRecurring** | [**\Eloom\MercadoPagoApi\Model\AutoRecurring**](AutoRecurring.md) |  |
**backUrl** | **string** |  | [optional]
**externalReference** | **string** |  | [optional]
**status** | **string** | Initial status (default is pending until payer authorizes) | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

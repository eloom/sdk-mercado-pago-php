# WebhookNotification

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Notification unique ID (use for deduplication) |
**type** | **string** | Resource type that triggered the notification |
**dateCreated** | **\DateTime** |  | [optional]
**userId** | **int** | MP user ID that owns the resource | [optional]
**apiVersion** | **string** |  | [optional]
**action** | **string** |  | [optional]
**data** | [**\Eloom\MercadoPagoApi\Model\WebhookNotificationData**](WebhookNotificationData.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

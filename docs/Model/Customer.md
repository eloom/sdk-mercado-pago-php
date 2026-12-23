# Customer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Customer unique identifier | [optional]
**email** | **string** |  | [optional]
**firstName** | **string** |  | [optional]
**lastName** | **string** |  | [optional]
**phone** | [**\Eloom\MercadoPagoApi\Model\Phone**](Phone.md) |  | [optional]
**identification** | [**\Eloom\MercadoPagoApi\Model\Identification**](Identification.md) |  | [optional]
**address** | [**\Eloom\MercadoPagoApi\Model\Address**](Address.md) |  | [optional]
**dateRegistered** | **\DateTime** |  | [optional]
**dateCreated** | **\DateTime** |  | [optional]
**dateLastUpdated** | **\DateTime** |  | [optional]
**description** | **string** |  | [optional]
**metadata** | **array<string,mixed>** |  | [optional]
**cards** | [**\Eloom\MercadoPagoApi\Model\Card[]**](Card.md) | Saved cards for this customer | [optional]
**defaultCard** | **string** | ID of the customer&#39;s default card | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

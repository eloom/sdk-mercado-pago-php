# Claim

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Claim unique identifier | [optional]
**type** | **string** | mediations — buyer-initiated dispute requiring MP mediation; claims — seller-initiated claim | [optional]
**stage** | **string** | Current stage in the dispute lifecycle | [optional]
**status** | **string** |  | [optional]
**dateCreated** | **\DateTime** |  | [optional]
**lastUpdated** | **\DateTime** |  | [optional]
**resource** | **string** | Resource type the claim is about | [optional]
**reasonId** | **string** | Reason code for the claim | [optional]
**players** | [**\Eloom\MercadoPagoApi\Model\ClaimPlayersInner[]**](ClaimPlayersInner.md) | Parties involved (buyer, seller) | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

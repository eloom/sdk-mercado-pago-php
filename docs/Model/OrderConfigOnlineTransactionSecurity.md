# OrderConfigOnlineTransactionSecurity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**validation** | **string** | supported — run 3DS when supported by issuer; required — always run 3DS, reject if not supported; never — skip 3DS entirely. | [optional]
**liabilityShift** | **string** | Required when validation is not \&quot;never\&quot;. required — only approve if liability shifts to issuer; not_required — approve regardless of liability shift outcome. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

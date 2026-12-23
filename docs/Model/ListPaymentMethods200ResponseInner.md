# ListPaymentMethods200ResponseInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional]
**name** | **string** |  | [optional]
**paymentTypeId** | **string** |  | [optional]
**status** | **string** |  | [optional]
**secureThumbnail** | **string** |  | [optional]
**thumbnail** | **string** |  | [optional]
**deferredCapture** | **string** |  | [optional]
**settings** | **object** | Card settings (bin ranges, security codes, card length). | [optional]
**additionalInfoNeeded** | **string[]** | Additional fields required at checkout. | [optional]
**minAllowedAmount** | **float** |  | [optional]
**maxAllowedAmount** | **float** |  | [optional]
**accreditationTime** | **int** |  | [optional]
**financialInstitutions** | [**\Eloom\MercadoPagoApi\Model\ListPaymentMethods200ResponseInnerFinancialInstitutionsInner[]**](ListPaymentMethods200ResponseInnerFinancialInstitutionsInner.md) |  | [optional]
**processingModes** | **string[]** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

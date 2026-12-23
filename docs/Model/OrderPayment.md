# OrderPayment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **string** | Transaction amount as a decimal string. |
**paymentMethod** | [**\Eloom\MercadoPagoApi\Model\OrderPaymentMethod**](OrderPaymentMethod.md) |  |
**expirationTime** | **string** | Transaction expiration in ISO 8601 duration format (e.g. \&quot;P1D\&quot; &#x3D; 1 day, \&quot;PT20M\&quot; &#x3D; 20 minutes). Applies to ticket and bank transfer payment methods. | [optional]
**dateOfExpiration** | **\DateTime** | Absolute expiration date-time. Takes precedence over expiration_time if both provided. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

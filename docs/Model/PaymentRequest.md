# PaymentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactionAmount** | **float** | Payment amount as a decimal number. MercadoPago does NOT use integer cents — send 100.50 for R$100,50 (not 10050). CLP uses 0 decimal places. |
**token** | **string** | Card token created client-side via MercadoPago.js / MP Secure Fields. Required for credit/debit card payments. Single-use; expires in 7 days. | [optional]
**description** | **string** | Description of the purchased product or service | [optional]
**installments** | **int** | Number of installments (1 &#x3D; no installments) | [optional]
**paymentMethodId** | **string** | Payment method identifier. Examples: visa, master, bolbradesco (Boleto), pix, oxxo, rapipago, pse. Use GET /v1/payment_methods to list available methods for a given site_id. | [optional]
**issuerId** | **string** | Card issuer ID (required for some credit cards) | [optional]
**payer** | [**\Eloom\MercadoPagoApi\Model\PaymentPayer**](PaymentPayer.md) |  |
**capture** | **bool** | Two-step payment flow: set false to only authorize (reserve funds), then PUT /v1/payments/{id} with capture&#x3D;true to capture. Debit cards do not support two-step capture. | [optional] [default to true]
**binaryMode** | **bool** | When true, payments can only be in_process → approved or rejected — no pending state. Useful for in-store flows. | [optional] [default to false]
**externalReference** | **string** | Your internal order or reference ID. Max 256 chars. | [optional]
**notificationUrl** | **string** | URL to receive IPN notifications when payment status changes. DEPRECATED — use Webhooks instead. | [optional]
**statementDescriptor** | **string** | Text that appears on the payer&#39;s card statement. Max 22 chars. | [optional]
**callbackUrl** | **string** | Redirect URL after bank transfer (redirect-based methods only) | [optional]
**dateOfExpiration** | **\DateTime** | Expiration date for cash/offline payment methods (boleto, OXXO, etc.). ISO 8601 format. Default varies by method. | [optional]
**metadata** | **array<string,mixed>** | Free key-value object for your own internal data (not used by MP) | [optional]
**additionalInfo** | [**\Eloom\MercadoPagoApi\Model\PaymentAdditionalInfo**](PaymentAdditionalInfo.md) |  | [optional]
**applicationFee** | **float** | Marketplace fee charged to the seller (marketplace integrations only) | [optional]
**couponCode** | **string** | Discount coupon code | [optional]
**couponAmount** | **float** | Coupon discount value | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

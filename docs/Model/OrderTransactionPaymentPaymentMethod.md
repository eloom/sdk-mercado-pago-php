# OrderTransactionPaymentPaymentMethod

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional]
**type** | **string** |  | [optional]
**token** | **string** |  | [optional]
**installments** | **int** |  | [optional]
**statementDescriptor** | **string** |  | [optional]
**ticketUrl** | **string** | URL to view or print the ticket (Boleto, OXXO, etc.). | [optional]
**barcodeContent** | **string** | Barcode string for offline payment methods. | [optional]
**reference** | **string** | Reference number for offline payment methods. | [optional]
**verificationCode** | **string** |  | [optional]
**financialInstitution** | **string** |  | [optional]
**redirectUrl** | **string** | Redirect URL for PSE bank transfer (Colombia). In production, redirect the payer to this URL to complete authentication at their bank. | [optional]
**digitableLine** | **string** | Digitable line for Boleto payments. | [optional]
**qrCode** | **string** | QR code string for Pix payments. | [optional]
**qrCodeBase64** | **string** | QR code image as Base64 for Pix payments. | [optional]
**e2eId** | **string** | End-to-end identifier for Pix transactions (mandatory tracking code). | [optional]
**transactionSecurity** | [**\Eloom\MercadoPagoApi\Model\OrderTransactionPaymentPaymentMethodTransactionSecurity**](OrderTransactionPaymentPaymentMethodTransactionSecurity.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

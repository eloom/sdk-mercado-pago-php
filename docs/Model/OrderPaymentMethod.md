# OrderPaymentMethod

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Payment method identifier. Examples by type: Cards: visa, master, elo, hipercard, amex. Ticket/cash: bolbradesco (Boleto), oxxo, rapipago, pagofacil. Bank transfer: pix, clabe (SPEI), pse. |
**type** | **string** |  |
**token** | **string** | Card token. Required for credit_card and debit_card types. | [optional]
**installments** | **int** | Number of installments. Use 1 for no installments. | [optional]
**statementDescriptor** | **string** | Text shown on payer&#39;s card statement. Maximum 50 characters. | [optional]
**financialInstitution** | **string** | Bank code. Required for PSE (Colombia) bank transfer payments. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

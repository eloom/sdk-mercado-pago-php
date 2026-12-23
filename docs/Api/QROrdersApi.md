# Eloom\MercadoPagoApi\QROrdersApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**confirmCashoutQR()**](QROrdersApi.md#confirmCashoutQR) | **POST** /instore/orders/{merchant_order_id}/confirmation | Confirm QR cashout status |


## `confirmCashoutQR()`

```php
confirmCashoutQR($merchantOrderId, $confirmCashoutQRRequest)
```

Confirm QR cashout status

Confirms the cashout status for a QR-based cash withdrawal order. **Available in:** Argentina, Brazil (MLA, MLB)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\QROrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$merchantOrderId = 'merchantOrderId_example'; // string
$confirmCashoutQRRequest = new \Eloom\MercadoPagoApi\Model\ConfirmCashoutQRRequest(); // \Eloom\MercadoPagoApi\Model\ConfirmCashoutQRRequest

try {
    $apiInstance->confirmCashoutQR($merchantOrderId, $confirmCashoutQRRequest);
} catch (Exception $e) {
    echo 'Exception when calling QROrdersApi->confirmCashoutQR: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **merchantOrderId** | **string**|  | |
| **confirmCashoutQRRequest** | [**\Eloom\MercadoPagoApi\Model\ConfirmCashoutQRRequest**](../Model/ConfirmCashoutQRRequest.md)|  | |

### Return type

void (empty response body)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

# Eloom\MercadoPagoApi\PaymentMethodsApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getInstallments()**](PaymentMethodsApi.md#getInstallments) | **GET** /v1/payment_methods/installments | Get installment options |
| [**listPaymentMethods()**](PaymentMethodsApi.md#listPaymentMethods) | **GET** /v1/payment_methods | List available payment methods |


## `getInstallments()`

```php
getInstallments($paymentMethodId, $amount, $issuerId, $bin): \Eloom\MercadoPagoApi\Model\GetInstallments200ResponseInner[]
```

Get installment options

Returns available installment plans for a given card BIN, amount, and site. Use this to populate installment selectors in your checkout.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PaymentMethodsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$paymentMethodId = visa; // string
$amount = 1000.0; // float
$issuerId = 'issuerId_example'; // string
$bin = 411111; // string | First 6 digits of the card (BIN) for more accurate installment pricing

try {
    $result = $apiInstance->getInstallments($paymentMethodId, $amount, $issuerId, $bin);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PaymentMethodsApi->getInstallments: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **paymentMethodId** | **string**|  | |
| **amount** | **float**|  | |
| **issuerId** | **string**|  | [optional] |
| **bin** | **string**| First 6 digits of the card (BIN) for more accurate installment pricing | [optional] |

### Return type

[**\Eloom\MercadoPagoApi\Model\GetInstallments200ResponseInner[]**](../Model/GetInstallments200ResponseInner.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listPaymentMethods()`

```php
listPaymentMethods(): \Eloom\MercadoPagoApi\Model\ListPaymentMethods200ResponseInner[]
```

List available payment methods

Returns all payment methods available for the credential's site_id. Use this to build payment method selectors and validate method availability before attempting a payment.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PaymentMethodsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listPaymentMethods();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PaymentMethodsApi->listPaymentMethods: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Eloom\MercadoPagoApi\Model\ListPaymentMethods200ResponseInner[]**](../Model/ListPaymentMethods200ResponseInner.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

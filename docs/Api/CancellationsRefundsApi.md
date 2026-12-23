# Eloom\MercadoPagoApi\CancellationsRefundsApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**cancelPayment()**](CancellationsRefundsApi.md#cancelPayment) | **PUT** /v1/payments/{id}/cancellations | Cancel a payment |
| [**createRefund()**](CancellationsRefundsApi.md#createRefund) | **POST** /v1/payments/{id}/refunds | Create a refund |
| [**getRefund()**](CancellationsRefundsApi.md#getRefund) | **GET** /v1/payments/{id}/refunds/{refund_id} | Get a specific refund |
| [**listRefunds()**](CancellationsRefundsApi.md#listRefunds) | **GET** /v1/payments/{id}/refunds | List refunds for a payment |


## `cancelPayment()`

```php
cancelPayment($id, $cancelPaymentRequest): \Eloom\MercadoPagoApi\Model\Payment
```

Cancel a payment

Cancels a payment that is in `pending` or `authorized` status. Only payments that have not yet been captured or processed can be cancelled. For approved payments use the refunds endpoint instead.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\CancellationsRefundsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int | Payment ID to cancel
$cancelPaymentRequest = new \Eloom\MercadoPagoApi\Model\CancelPaymentRequest(); // \Eloom\MercadoPagoApi\Model\CancelPaymentRequest

try {
    $result = $apiInstance->cancelPayment($id, $cancelPaymentRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CancellationsRefundsApi->cancelPayment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**| Payment ID to cancel | |
| **cancelPaymentRequest** | [**\Eloom\MercadoPagoApi\Model\CancelPaymentRequest**](../Model/CancelPaymentRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Payment**](../Model/Payment.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createRefund()`

```php
createRefund($id, $xIdempotencyKey, $refundRequest): \Eloom\MercadoPagoApi\Model\ListRefunds200Response
```

Create a refund

Creates a full or partial refund for an approved payment. Omit the `amount` field for a full refund. Partial refunds are supported; multiple partials are allowed up to the original transaction amount. **Idempotent:** Supports `X-Idempotency-Key` header to safely retry without duplicate charges.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\CancellationsRefundsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int | Payment ID to refund
$xIdempotencyKey = 'xIdempotencyKey_example'; // string
$refundRequest = {}; // \Eloom\MercadoPagoApi\Model\RefundRequest

try {
    $result = $apiInstance->createRefund($id, $xIdempotencyKey, $refundRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CancellationsRefundsApi->createRefund: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**| Payment ID to refund | |
| **xIdempotencyKey** | **string**|  | [optional] |
| **refundRequest** | [**\Eloom\MercadoPagoApi\Model\RefundRequest**](../Model/RefundRequest.md)|  | [optional] |

### Return type

[**\Eloom\MercadoPagoApi\Model\ListRefunds200Response**](../Model/ListRefunds200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRefund()`

```php
getRefund($id, $refundId): \Eloom\MercadoPagoApi\Model\ListRefunds200Response
```

Get a specific refund

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\CancellationsRefundsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$refundId = 56; // int

try {
    $result = $apiInstance->getRefund($id, $refundId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CancellationsRefundsApi->getRefund: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **refundId** | **int**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ListRefunds200Response**](../Model/ListRefunds200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listRefunds()`

```php
listRefunds($id): \Eloom\MercadoPagoApi\Model\ListRefunds200Response
```

List refunds for a payment

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\CancellationsRefundsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int

try {
    $result = $apiInstance->listRefunds($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CancellationsRefundsApi->listRefunds: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ListRefunds200Response**](../Model/ListRefunds200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

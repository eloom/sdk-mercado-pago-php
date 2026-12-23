# Eloom\MercadoPagoApi\PaymentsApi

Create and manage payment transactions

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createPayment()**](PaymentsApi.md#createPayment) | **POST** /v1/payments | Create a payment |
| [**getPayment()**](PaymentsApi.md#getPayment) | **GET** /v1/payments/{id} | Get payment by ID |
| [**searchPayments()**](PaymentsApi.md#searchPayments) | **GET** /v1/payments/search | Search payments |
| [**updatePayment()**](PaymentsApi.md#updatePayment) | **PUT** /v1/payments/{id} | Update or capture a payment |


## `createPayment()`

```php
createPayment($paymentRequest, $xIdempotencyKey): \Eloom\MercadoPagoApi\Model\Payment
```

Create a payment

Creates a payment. For card payments, generate a card token client-side via MercadoPago.js before calling this endpoint. For cash/offline methods (Boleto, OXXO, Pix), the response includes a payment URL in `transaction_details.external_resource_url`. **Idempotency**: Include `X-Idempotency-Key` to safely retry on network errors without risk of double charges. **Recommendation**: For new integrations, prefer the Orders API (`POST /v1/orders`). **Idempotent:** Supports `X-Idempotency-Key` header to safely retry without duplicate charges. **Webhook events triggered:** payment, merchant_order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PaymentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$paymentRequest = {"transaction_amount":100.5,"token":"YOUR_ACCESS_TOKEN","description":"Premium subscription — 1 month","installments":1,"payment_method_id":"visa","payer":{"email":"test@example.com","identification":{"type":"CPF","number":"12345678909"}}}; // \Eloom\MercadoPagoApi\Model\PaymentRequest
$xIdempotencyKey = 'xIdempotencyKey_example'; // string | Unique key per payment attempt. If you retry with the same key and the original payment was processed, MP returns the original result without creating a duplicate.

try {
    $result = $apiInstance->createPayment($paymentRequest, $xIdempotencyKey);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PaymentsApi->createPayment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **paymentRequest** | [**\Eloom\MercadoPagoApi\Model\PaymentRequest**](../Model/PaymentRequest.md)|  | |
| **xIdempotencyKey** | **string**| Unique key per payment attempt. If you retry with the same key and the original payment was processed, MP returns the original result without creating a duplicate. | [optional] |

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

## `getPayment()`

```php
getPayment($id): \Eloom\MercadoPagoApi\Model\Payment
```

Get payment by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PaymentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int | Payment ID

try {
    $result = $apiInstance->getPayment($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PaymentsApi->getPayment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**| Payment ID | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Payment**](../Model/Payment.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchPayments()`

```php
searchPayments($sort, $criteria, $externalReference, $range, $beginDate, $endDate, $status, $storeId, $posId, $collectorId, $payerId, $limit, $offset): \Eloom\MercadoPagoApi\Model\PaymentSearchResult
```

Search payments

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PaymentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$sort = 'sort_example'; // string
$criteria = 'criteria_example'; // string
$externalReference = 'externalReference_example'; // string
$range = 'range_example'; // string
$beginDate = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$endDate = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$status = 'status_example'; // string
$storeId = 'storeId_example'; // string
$posId = 'posId_example'; // string
$collectorId = 'collectorId_example'; // string
$payerId = 'payerId_example'; // string
$limit = 30; // int
$offset = 0; // int

try {
    $result = $apiInstance->searchPayments($sort, $criteria, $externalReference, $range, $beginDate, $endDate, $status, $storeId, $posId, $collectorId, $payerId, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PaymentsApi->searchPayments: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **sort** | **string**|  | |
| **criteria** | **string**|  | |
| **externalReference** | **string**|  | [optional] |
| **range** | **string**|  | [optional] |
| **beginDate** | **\DateTime**|  | [optional] |
| **endDate** | **\DateTime**|  | [optional] |
| **status** | **string**|  | [optional] |
| **storeId** | **string**|  | [optional] |
| **posId** | **string**|  | [optional] |
| **collectorId** | **string**|  | [optional] |
| **payerId** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 30] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\Eloom\MercadoPagoApi\Model\PaymentSearchResult**](../Model/PaymentSearchResult.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updatePayment()`

```php
updatePayment($id, $paymentUpdateRequest): \Eloom\MercadoPagoApi\Model\Payment
```

Update or capture a payment

Update payment fields or capture an authorized payment. To capture an authorized two-step payment: send `{\"capture\": true}`. To cancel an authorized payment: send `{\"status\": \"cancelled\"}`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PaymentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$paymentUpdateRequest = new \Eloom\MercadoPagoApi\Model\PaymentUpdateRequest(); // \Eloom\MercadoPagoApi\Model\PaymentUpdateRequest

try {
    $result = $apiInstance->updatePayment($id, $paymentUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PaymentsApi->updatePayment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **paymentUpdateRequest** | [**\Eloom\MercadoPagoApi\Model\PaymentUpdateRequest**](../Model/PaymentUpdateRequest.md)|  | |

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

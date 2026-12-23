# Eloom\MercadoPagoApi\OrdersApi

Checkout API via Orders — recommended for new custom checkout integrations

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addOrderTransaction()**](OrdersApi.md#addOrderTransaction) | **POST** /v1/orders/{order_id}/transactions | Add a transaction to an order |
| [**cancelOrder()**](OrdersApi.md#cancelOrder) | **POST** /v1/orders/{order_id}/cancel | Cancel an order |
| [**captureOrder()**](OrdersApi.md#captureOrder) | **POST** /v1/orders/{order_id}/capture | Capture an authorized order |
| [**createOrder()**](OrdersApi.md#createOrder) | **POST** /v1/orders | Create an order |
| [**deleteOrderTransaction()**](OrdersApi.md#deleteOrderTransaction) | **DELETE** /v1/orders/{order_id}/transactions/{transaction_id} | Delete a transaction from an order |
| [**getOrder()**](OrdersApi.md#getOrder) | **GET** /v1/orders/{id} | Get order by ID |
| [**processOrder()**](OrdersApi.md#processOrder) | **POST** /v1/orders/{order_id}/process | Process an order |
| [**refundOrder()**](OrdersApi.md#refundOrder) | **POST** /v1/orders/{order_id}/refund | Refund an order |
| [**searchOrders()**](OrdersApi.md#searchOrders) | **GET** /v1/orders | Search orders |
| [**updateOrderTransaction()**](OrdersApi.md#updateOrderTransaction) | **PUT** /v1/orders/{order_id}/transactions/{transaction_id} | Update a transaction on an order |


## `addOrderTransaction()`

```php
addOrderTransaction($orderId, $xIdempotencyKey, $addOrderTransactionRequest): \Eloom\MercadoPagoApi\Model\AddOrderTransaction201Response
```

Add a transaction to an order

Adds a payment transaction to an order. Only available when processing_mode=manual. The order must be in status=created.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\OrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$orderId = 'orderId_example'; // string
$xIdempotencyKey = 'xIdempotencyKey_example'; // string
$addOrderTransactionRequest = new \Eloom\MercadoPagoApi\Model\AddOrderTransactionRequest(); // \Eloom\MercadoPagoApi\Model\AddOrderTransactionRequest

try {
    $result = $apiInstance->addOrderTransaction($orderId, $xIdempotencyKey, $addOrderTransactionRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrdersApi->addOrderTransaction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **string**|  | |
| **xIdempotencyKey** | **string**|  | |
| **addOrderTransactionRequest** | [**\Eloom\MercadoPagoApi\Model\AddOrderTransactionRequest**](../Model/AddOrderTransactionRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\AddOrderTransaction201Response**](../Model/AddOrderTransaction201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `cancelOrder()`

```php
cancelOrder($orderId, $xIdempotencyKey): \Eloom\MercadoPagoApi\Model\Order
```

Cancel an order

Cancels an order and all its transactions. Only orders with status=action_required or status=created can be canceled.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\OrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$orderId = 'orderId_example'; // string
$xIdempotencyKey = 'xIdempotencyKey_example'; // string

try {
    $result = $apiInstance->cancelOrder($orderId, $xIdempotencyKey);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrdersApi->cancelOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **string**|  | |
| **xIdempotencyKey** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Order**](../Model/Order.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `captureOrder()`

```php
captureOrder($orderId, $xIdempotencyKey): \Eloom\MercadoPagoApi\Model\CaptureOrder200Response
```

Capture an authorized order

Fully captures a previously authorized order (capture_mode=manual). All associated authorized transactions are captured in full.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\OrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$orderId = 'orderId_example'; // string
$xIdempotencyKey = 'xIdempotencyKey_example'; // string

try {
    $result = $apiInstance->captureOrder($orderId, $xIdempotencyKey);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrdersApi->captureOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **string**|  | |
| **xIdempotencyKey** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CaptureOrder200Response**](../Model/CaptureOrder200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createOrder()`

```php
createOrder($xIdempotencyKey, $orderRequest): \Eloom\MercadoPagoApi\Model\Order
```

Create an order

Creates an Order for processing payment transactions. Supports automatic (single-stage, set processing_mode=automatic) and manual (multi-stage, set processing_mode=manual) modes.  In automatic mode, include the transactions.payments array with the payment method. In manual mode, omit transactions and add them later via POST /v1/orders/{id}/transactions, then trigger processing with POST /v1/orders/{id}/process.  Available for: credit card, debit card, Pix (MLB), Boleto (MLB), OXXO (MLM), SPEI (MLM), PSE (MCO), Rapipago (MLA), Pago Fácil (MLA).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\OrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$xIdempotencyKey = 'xIdempotencyKey_example'; // string | Unique key per order creation attempt. Prevents duplicate orders on retry.
$orderRequest = {"type":"online","processing_mode":"automatic","total_amount":"100.00","external_reference":"ORDER-2024-001234","payer":{"email":"customer@example.com"},"transactions":{"payments":[{"amount":"100.00","payment_method":{"id":"visa","type":"credit_card","token":"1c87b6b301010101ddcd92f9bbbb3be2","installments":1}}]}}; // \Eloom\MercadoPagoApi\Model\OrderRequest

try {
    $result = $apiInstance->createOrder($xIdempotencyKey, $orderRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrdersApi->createOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **xIdempotencyKey** | **string**| Unique key per order creation attempt. Prevents duplicate orders on retry. | |
| **orderRequest** | [**\Eloom\MercadoPagoApi\Model\OrderRequest**](../Model/OrderRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Order**](../Model/Order.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteOrderTransaction()`

```php
deleteOrderTransaction($orderId, $transactionId)
```

Delete a transaction from an order

Removes a transaction from a manual-mode order. Only available before processing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\OrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$orderId = 'orderId_example'; // string
$transactionId = 'transactionId_example'; // string

try {
    $apiInstance->deleteOrderTransaction($orderId, $transactionId);
} catch (Exception $e) {
    echo 'Exception when calling OrdersApi->deleteOrderTransaction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **string**|  | |
| **transactionId** | **string**|  | |

### Return type

void (empty response body)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOrder()`

```php
getOrder($id): \Eloom\MercadoPagoApi\Model\Order
```

Get order by ID

Returns all order information for the given order ID.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\OrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Order ID

try {
    $result = $apiInstance->getOrder($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrdersApi->getOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Order ID | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Order**](../Model/Order.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `processOrder()`

```php
processOrder($orderId, $xIdempotencyKey): \Eloom\MercadoPagoApi\Model\Order
```

Process an order

Triggers processing of an order and all its transactions. Only available for manual-mode orders (processing_mode=manual). After calling this endpoint the order transitions to processed or action_required.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\OrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$orderId = 'orderId_example'; // string
$xIdempotencyKey = 'xIdempotencyKey_example'; // string

try {
    $result = $apiInstance->processOrder($orderId, $xIdempotencyKey);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrdersApi->processOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **string**|  | |
| **xIdempotencyKey** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Order**](../Model/Order.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `refundOrder()`

```php
refundOrder($orderId, $xIdempotencyKey, $orderRefundRequest): \Eloom\MercadoPagoApi\Model\CaptureOrder200Response
```

Refund an order

Performs a full or partial refund of transactions associated with an order. For a full refund, send an empty request body (omit transactions). For a partial refund, include the transactions array with the specific transaction IDs and amounts to refund.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\OrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$orderId = 'orderId_example'; // string
$xIdempotencyKey = 'xIdempotencyKey_example'; // string
$orderRefundRequest = {}; // \Eloom\MercadoPagoApi\Model\OrderRefundRequest

try {
    $result = $apiInstance->refundOrder($orderId, $xIdempotencyKey, $orderRefundRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrdersApi->refundOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **string**|  | |
| **xIdempotencyKey** | **string**|  | |
| **orderRefundRequest** | [**\Eloom\MercadoPagoApi\Model\OrderRefundRequest**](../Model/OrderRefundRequest.md)|  | [optional] |

### Return type

[**\Eloom\MercadoPagoApi\Model\CaptureOrder200Response**](../Model/CaptureOrder200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchOrders()`

```php
searchOrders($beginDate, $endDate, $externalReference, $type, $status, $limit, $offset): \Eloom\MercadoPagoApi\Model\OrderSearchResult
```

Search orders

Search for orders using date range and optional filters. begin_date and end_date are required.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\OrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$beginDate = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Start of date range (ISO 8601)
$endDate = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End of date range (ISO 8601)
$externalReference = 'externalReference_example'; // string
$type = 'type_example'; // string
$status = 'status_example'; // string
$limit = 30; // int
$offset = 0; // int

try {
    $result = $apiInstance->searchOrders($beginDate, $endDate, $externalReference, $type, $status, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrdersApi->searchOrders: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **beginDate** | **\DateTime**| Start of date range (ISO 8601) | |
| **endDate** | **\DateTime**| End of date range (ISO 8601) | |
| **externalReference** | **string**|  | [optional] |
| **type** | **string**|  | [optional] |
| **status** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 30] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\Eloom\MercadoPagoApi\Model\OrderSearchResult**](../Model/OrderSearchResult.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateOrderTransaction()`

```php
updateOrderTransaction($orderId, $transactionId, $xIdempotencyKey, $updateOrderTransactionRequest): \Eloom\MercadoPagoApi\Model\OrderTransactionPayment
```

Update a transaction on an order

Updates the payment method of a pending transaction on a manual-mode order.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\OrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$orderId = 'orderId_example'; // string
$transactionId = 'transactionId_example'; // string
$xIdempotencyKey = 'xIdempotencyKey_example'; // string
$updateOrderTransactionRequest = new \Eloom\MercadoPagoApi\Model\UpdateOrderTransactionRequest(); // \Eloom\MercadoPagoApi\Model\UpdateOrderTransactionRequest

try {
    $result = $apiInstance->updateOrderTransaction($orderId, $transactionId, $xIdempotencyKey, $updateOrderTransactionRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrdersApi->updateOrderTransaction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **orderId** | **string**|  | |
| **transactionId** | **string**|  | |
| **xIdempotencyKey** | **string**|  | |
| **updateOrderTransactionRequest** | [**\Eloom\MercadoPagoApi\Model\UpdateOrderTransactionRequest**](../Model/UpdateOrderTransactionRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\OrderTransactionPayment**](../Model/OrderTransactionPayment.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

# Eloom\MercadoPagoApi\PayoutsApi

Bank transfer and Pix payouts

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**cancelPayoutTransaction()**](PayoutsApi.md#cancelPayoutTransaction) | **PUT** /v1/payouts/{payout_id}/transactions/{transaction_id}/cancel | Cancel a payout transaction |
| [**createPayout()**](PayoutsApi.md#createPayout) | **POST** /v1/payouts | Create a batch of payout transactions |
| [**getTransactionIntent()**](PayoutsApi.md#getTransactionIntent) | **GET** /v1/transaction-intents/{id} | Get disbursement status |
| [**listPayoutTransactions()**](PayoutsApi.md#listPayoutTransactions) | **GET** /v1/payouts/{payout_id}/transactions | List payout transactions |
| [**processTransactionIntent()**](PayoutsApi.md#processTransactionIntent) | **POST** /v1/transaction-intents/process | Create a disbursement (Pix or bank transfer) |


## `cancelPayoutTransaction()`

```php
cancelPayoutTransaction($payoutId, $transactionId)
```

Cancel a payout transaction

**Available in:** Argentina, Mexico (MLA, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PayoutsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$payoutId = 'payoutId_example'; // string
$transactionId = 'transactionId_example'; // string

try {
    $apiInstance->cancelPayoutTransaction($payoutId, $transactionId);
} catch (Exception $e) {
    echo 'Exception when calling PayoutsApi->cancelPayoutTransaction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **payoutId** | **string**|  | |
| **transactionId** | **string**|  | |

### Return type

void (empty response body)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createPayout()`

```php
createPayout($createPayoutRequest)
```

Create a batch of payout transactions

**Available in:** Argentina, Mexico (MLA, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PayoutsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$createPayoutRequest = new \Eloom\MercadoPagoApi\Model\CreatePayoutRequest(); // \Eloom\MercadoPagoApi\Model\CreatePayoutRequest

try {
    $apiInstance->createPayout($createPayoutRequest);
} catch (Exception $e) {
    echo 'Exception when calling PayoutsApi->createPayout: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createPayoutRequest** | [**\Eloom\MercadoPagoApi\Model\CreatePayoutRequest**](../Model/CreatePayoutRequest.md)|  | |

### Return type

void (empty response body)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getTransactionIntent()`

```php
getTransactionIntent($id)
```

Get disbursement status

**Available in:** Brazil (MLB)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PayoutsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $apiInstance->getTransactionIntent($id);
} catch (Exception $e) {
    echo 'Exception when calling PayoutsApi->getTransactionIntent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

void (empty response body)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listPayoutTransactions()`

```php
listPayoutTransactions($payoutId)
```

List payout transactions

**Available in:** Argentina, Mexico (MLA, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PayoutsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$payoutId = 'payoutId_example'; // string

try {
    $apiInstance->listPayoutTransactions($payoutId);
} catch (Exception $e) {
    echo 'Exception when calling PayoutsApi->listPayoutTransactions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **payoutId** | **string**|  | |

### Return type

void (empty response body)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `processTransactionIntent()`

```php
processTransactionIntent($processTransactionIntentRequest)
```

Create a disbursement (Pix or bank transfer)

Creates a Pix or bank transfer disbursement for Brazil. The `payment_method_id` determines the method: - `pix` — instant Pix transfer (available 24/7) - `bank_transfer` — TED/DOC bank transfer **Available in:** Brazil (MLB)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PayoutsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$processTransactionIntentRequest = {"external_reference":"PAYOUT-001","point_of_interaction":{"type":"PIX"},"transaction":{"amount":100.0,"currency_id":"BRL"}}; // \Eloom\MercadoPagoApi\Model\ProcessTransactionIntentRequest

try {
    $apiInstance->processTransactionIntent($processTransactionIntentRequest);
} catch (Exception $e) {
    echo 'Exception when calling PayoutsApi->processTransactionIntent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **processTransactionIntentRequest** | [**\Eloom\MercadoPagoApi\Model\ProcessTransactionIntentRequest**](../Model/ProcessTransactionIntentRequest.md)|  | |

### Return type

void (empty response body)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

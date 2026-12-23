# Eloom\MercadoPagoApi\SubscriptionsApi

Recurring payment subscriptions

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createSubscription()**](SubscriptionsApi.md#createSubscription) | **POST** /preapproval | Create a subscription |
| [**exportSubscriptions()**](SubscriptionsApi.md#exportSubscriptions) | **GET** /preapproval/export | Export subscriptions |
| [**getSubscription()**](SubscriptionsApi.md#getSubscription) | **GET** /preapproval/{id} | Get subscription |
| [**searchSubscriptions()**](SubscriptionsApi.md#searchSubscriptions) | **GET** /preapproval/search | Search subscriptions |
| [**updateSubscription()**](SubscriptionsApi.md#updateSubscription) | **PUT** /preapproval/{id} | Update subscription |


## `createSubscription()`

```php
createSubscription($subscriptionRequest): \Eloom\MercadoPagoApi\Model\Subscription
```

Create a subscription

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SubscriptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$subscriptionRequest = new \Eloom\MercadoPagoApi\Model\SubscriptionRequest(); // \Eloom\MercadoPagoApi\Model\SubscriptionRequest

try {
    $result = $apiInstance->createSubscription($subscriptionRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SubscriptionsApi->createSubscription: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **subscriptionRequest** | [**\Eloom\MercadoPagoApi\Model\SubscriptionRequest**](../Model/SubscriptionRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Subscription**](../Model/Subscription.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportSubscriptions()`

```php
exportSubscriptions($collectorId, $preapprovalPlanId, $status, $sort): \SplFileObject
```

Export subscriptions

Exports a list of subscriptions for a collector as a downloadable file. Filter by plan ID, status, and sort order.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SubscriptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$collectorId = 56; // int | Collector (seller) user ID
$preapprovalPlanId = 'preapprovalPlanId_example'; // string | Filter by plan ID
$status = 'status_example'; // string
$sort = 'date_created'; // string

try {
    $result = $apiInstance->exportSubscriptions($collectorId, $preapprovalPlanId, $status, $sort);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SubscriptionsApi->exportSubscriptions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **collectorId** | **int**| Collector (seller) user ID | |
| **preapprovalPlanId** | **string**| Filter by plan ID | [optional] |
| **status** | **string**|  | [optional] |
| **sort** | **string**|  | [optional] [default to &#39;date_created&#39;] |

### Return type

**\SplFileObject**

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/csv`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSubscription()`

```php
getSubscription($id): \Eloom\MercadoPagoApi\Model\Subscription
```

Get subscription

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SubscriptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getSubscription($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SubscriptionsApi->getSubscription: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Subscription**](../Model/Subscription.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchSubscriptions()`

```php
searchSubscriptions($q, $payerId, $payerEmail, $preapprovalPlanId, $transactionAmount, $semaphore, $status, $sort, $limit, $offset): \Eloom\MercadoPagoApi\Model\SubscriptionSearchResult
```

Search subscriptions

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SubscriptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string
$payerId = 56; // int
$payerEmail = 'payerEmail_example'; // string
$preapprovalPlanId = 'preapprovalPlanId_example'; // string
$transactionAmount = 3.4; // float
$semaphore = 'semaphore_example'; // string
$status = 'status_example'; // string
$sort = 'sort_example'; // string
$limit = 30; // int
$offset = 0; // int

try {
    $result = $apiInstance->searchSubscriptions($q, $payerId, $payerEmail, $preapprovalPlanId, $transactionAmount, $semaphore, $status, $sort, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SubscriptionsApi->searchSubscriptions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **q** | **string**|  | [optional] |
| **payerId** | **int**|  | [optional] |
| **payerEmail** | **string**|  | [optional] |
| **preapprovalPlanId** | **string**|  | [optional] |
| **transactionAmount** | **float**|  | [optional] |
| **semaphore** | **string**|  | [optional] |
| **status** | **string**|  | [optional] |
| **sort** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 30] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\Eloom\MercadoPagoApi\Model\SubscriptionSearchResult**](../Model/SubscriptionSearchResult.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSubscription()`

```php
updateSubscription($id, $subscriptionUpdateRequest): \Eloom\MercadoPagoApi\Model\Subscription
```

Update subscription

Update subscription status or billing details. Common use: `{\"status\": \"paused\"}` to pause, `{\"status\": \"authorized\"}` to resume, `{\"status\": \"cancelled\"}` to cancel.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SubscriptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$subscriptionUpdateRequest = new \Eloom\MercadoPagoApi\Model\SubscriptionUpdateRequest(); // \Eloom\MercadoPagoApi\Model\SubscriptionUpdateRequest

try {
    $result = $apiInstance->updateSubscription($id, $subscriptionUpdateRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SubscriptionsApi->updateSubscription: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **subscriptionUpdateRequest** | [**\Eloom\MercadoPagoApi\Model\SubscriptionUpdateRequest**](../Model/SubscriptionUpdateRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Subscription**](../Model/Subscription.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

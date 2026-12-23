# Eloom\MercadoPagoApi\PlansApi

Subscription billing plans

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createSubscriptionPlan()**](PlansApi.md#createSubscriptionPlan) | **POST** /preapproval_plan | Create a subscription plan |
| [**getSubscriptionPlan()**](PlansApi.md#getSubscriptionPlan) | **GET** /preapproval_plan/{id} | Get subscription plan |
| [**searchSubscriptionPlans()**](PlansApi.md#searchSubscriptionPlans) | **GET** /preapproval_plan/search | Search subscription plans |
| [**updateSubscriptionPlan()**](PlansApi.md#updateSubscriptionPlan) | **PUT** /preapproval_plan/{id} | Update a subscription plan |


## `createSubscriptionPlan()`

```php
createSubscriptionPlan($subscriptionPlanRequest): \Eloom\MercadoPagoApi\Model\SubscriptionPlan
```

Create a subscription plan

Creates a recurring billing plan. Individual subscriptions reference this plan. The response includes `init_point` to send subscribers to authorize billing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PlansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$subscriptionPlanRequest = {"reason":"Monthly Premium Subscription","auto_recurring":{"frequency":1,"frequency_type":"months","transaction_amount":29.9,"currency_id":"BRL"}}; // \Eloom\MercadoPagoApi\Model\SubscriptionPlanRequest

try {
    $result = $apiInstance->createSubscriptionPlan($subscriptionPlanRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PlansApi->createSubscriptionPlan: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **subscriptionPlanRequest** | [**\Eloom\MercadoPagoApi\Model\SubscriptionPlanRequest**](../Model/SubscriptionPlanRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\SubscriptionPlan**](../Model/SubscriptionPlan.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSubscriptionPlan()`

```php
getSubscriptionPlan($id): \Eloom\MercadoPagoApi\Model\SubscriptionPlan
```

Get subscription plan

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PlansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getSubscriptionPlan($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PlansApi->getSubscriptionPlan: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\SubscriptionPlan**](../Model/SubscriptionPlan.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchSubscriptionPlans()`

```php
searchSubscriptionPlans($status, $q, $sort, $criteria, $limit, $offset): \Eloom\MercadoPagoApi\Model\SubscriptionSearchResult
```

Search subscription plans

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PlansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = 'status_example'; // string
$q = 'q_example'; // string
$sort = 'sort_example'; // string
$criteria = 'criteria_example'; // string
$limit = 30; // int
$offset = 0; // int

try {
    $result = $apiInstance->searchSubscriptionPlans($status, $q, $sort, $criteria, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PlansApi->searchSubscriptionPlans: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **status** | **string**|  | [optional] |
| **q** | **string**|  | [optional] |
| **sort** | **string**|  | [optional] |
| **criteria** | **string**|  | [optional] |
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

## `updateSubscriptionPlan()`

```php
updateSubscriptionPlan($id, $subscriptionPlanRequest): \Eloom\MercadoPagoApi\Model\SubscriptionPlan
```

Update a subscription plan

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PlansApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$subscriptionPlanRequest = new \Eloom\MercadoPagoApi\Model\SubscriptionPlanRequest(); // \Eloom\MercadoPagoApi\Model\SubscriptionPlanRequest

try {
    $result = $apiInstance->updateSubscriptionPlan($id, $subscriptionPlanRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PlansApi->updateSubscriptionPlan: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **subscriptionPlanRequest** | [**\Eloom\MercadoPagoApi\Model\SubscriptionPlanRequest**](../Model/SubscriptionPlanRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\SubscriptionPlan**](../Model/SubscriptionPlan.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

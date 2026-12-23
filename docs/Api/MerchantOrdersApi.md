# Eloom\MercadoPagoApi\MerchantOrdersApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createMerchantOrder()**](MerchantOrdersApi.md#createMerchantOrder) | **POST** /merchant_orders | Create a merchant order |
| [**getMerchantOrder()**](MerchantOrdersApi.md#getMerchantOrder) | **GET** /merchant_orders/{id} | Get merchant order |
| [**searchMerchantOrders()**](MerchantOrdersApi.md#searchMerchantOrders) | **GET** /merchant_orders/search | Search merchant orders |
| [**updateMerchantOrder()**](MerchantOrdersApi.md#updateMerchantOrder) | **PUT** /merchant_orders/{id} | Update merchant order |


## `createMerchantOrder()`

```php
createMerchantOrder($createMerchantOrderRequest): \Eloom\MercadoPagoApi\Model\CreateMerchantOrder201Response
```

Create a merchant order

**Webhook events triggered:** merchant_order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\MerchantOrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$createMerchantOrderRequest = new \Eloom\MercadoPagoApi\Model\CreateMerchantOrderRequest(); // \Eloom\MercadoPagoApi\Model\CreateMerchantOrderRequest

try {
    $result = $apiInstance->createMerchantOrder($createMerchantOrderRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MerchantOrdersApi->createMerchantOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createMerchantOrderRequest** | [**\Eloom\MercadoPagoApi\Model\CreateMerchantOrderRequest**](../Model/CreateMerchantOrderRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateMerchantOrder201Response**](../Model/CreateMerchantOrder201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getMerchantOrder()`

```php
getMerchantOrder($id): \Eloom\MercadoPagoApi\Model\CreateMerchantOrder201Response
```

Get merchant order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\MerchantOrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int

try {
    $result = $apiInstance->getMerchantOrder($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MerchantOrdersApi->getMerchantOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateMerchantOrder201Response**](../Model/CreateMerchantOrder201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchMerchantOrders()`

```php
searchMerchantOrders($status, $preferenceId, $applicationId, $payerId, $sponsorId, $externalReference, $siteId, $marketplace, $dateCreatedFrom, $dateCreatedTo, $lastUpdatedFrom, $lastUpdatedTo, $limit, $offset): \Eloom\MercadoPagoApi\Model\CreateMerchantOrder201Response
```

Search merchant orders

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\MerchantOrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = 'status_example'; // string
$preferenceId = 'preferenceId_example'; // string
$applicationId = 'applicationId_example'; // string
$payerId = 56; // int
$sponsorId = 56; // int
$externalReference = 'externalReference_example'; // string
$siteId = 'siteId_example'; // string
$marketplace = 'marketplace_example'; // string
$dateCreatedFrom = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$dateCreatedTo = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$lastUpdatedFrom = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$lastUpdatedTo = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$limit = 30; // int
$offset = 0; // int

try {
    $result = $apiInstance->searchMerchantOrders($status, $preferenceId, $applicationId, $payerId, $sponsorId, $externalReference, $siteId, $marketplace, $dateCreatedFrom, $dateCreatedTo, $lastUpdatedFrom, $lastUpdatedTo, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MerchantOrdersApi->searchMerchantOrders: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **status** | **string**|  | [optional] |
| **preferenceId** | **string**|  | [optional] |
| **applicationId** | **string**|  | [optional] |
| **payerId** | **int**|  | [optional] |
| **sponsorId** | **int**|  | [optional] |
| **externalReference** | **string**|  | [optional] |
| **siteId** | **string**|  | [optional] |
| **marketplace** | **string**|  | [optional] |
| **dateCreatedFrom** | **\DateTime**|  | [optional] |
| **dateCreatedTo** | **\DateTime**|  | [optional] |
| **lastUpdatedFrom** | **\DateTime**|  | [optional] |
| **lastUpdatedTo** | **\DateTime**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 30] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateMerchantOrder201Response**](../Model/CreateMerchantOrder201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateMerchantOrder()`

```php
updateMerchantOrder($id, $createMerchantOrderRequest)
```

Update merchant order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\MerchantOrdersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$createMerchantOrderRequest = new \Eloom\MercadoPagoApi\Model\CreateMerchantOrderRequest(); // \Eloom\MercadoPagoApi\Model\CreateMerchantOrderRequest

try {
    $apiInstance->updateMerchantOrder($id, $createMerchantOrderRequest);
} catch (Exception $e) {
    echo 'Exception when calling MerchantOrdersApi->updateMerchantOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **createMerchantOrderRequest** | [**\Eloom\MercadoPagoApi\Model\CreateMerchantOrderRequest**](../Model/CreateMerchantOrderRequest.md)|  | |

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

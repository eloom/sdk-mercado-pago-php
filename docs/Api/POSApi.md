# Eloom\MercadoPagoApi\POSApi

Point of sale device management

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createPOS()**](POSApi.md#createPOS) | **POST** /pos | Create a point of sale |
| [**deletePOS()**](POSApi.md#deletePOS) | **DELETE** /pos/{id} | Delete a point of sale |
| [**getPOS()**](POSApi.md#getPOS) | **GET** /pos/{id} | Get a point of sale |
| [**listPOS()**](POSApi.md#listPOS) | **GET** /users/{user_id}/pos | List POS devices for a user |
| [**searchPOS()**](POSApi.md#searchPOS) | **GET** /pos | Search points of sale |
| [**updatePOS()**](POSApi.md#updatePOS) | **PUT** /pos/{id} | Update a point of sale |


## `createPOS()`

```php
createPOS($pOSRequest): \Eloom\MercadoPagoApi\Model\POS
```

Create a point of sale

Creates a point of sale in a store to receive payments for products or services. Each POS will have a unique QR code linked to it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\POSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$pOSRequest = {"name":"Main POS","fixed_amount":false,"store_id":"1234567","external_store_id":"SUC001","external_id":"POS001"}; // \Eloom\MercadoPagoApi\Model\POSRequest

try {
    $result = $apiInstance->createPOS($pOSRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling POSApi->createPOS: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pOSRequest** | [**\Eloom\MercadoPagoApi\Model\POSRequest**](../Model/POSRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\POS**](../Model/POS.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deletePOS()`

```php
deletePOS($id)
```

Delete a point of sale

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\POSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | POS identifier to delete

try {
    $apiInstance->deletePOS($id);
} catch (Exception $e) {
    echo 'Exception when calling POSApi->deletePOS: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| POS identifier to delete | |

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

## `getPOS()`

```php
getPOS($id): \Eloom\MercadoPagoApi\Model\POS
```

Get a point of sale

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\POSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | POS identifier

try {
    $result = $apiInstance->getPOS($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling POSApi->getPOS: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| POS identifier | |

### Return type

[**\Eloom\MercadoPagoApi\Model\POS**](../Model/POS.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listPOS()`

```php
listPOS($userId)
```

List POS devices for a user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\POSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$userId = 56; // int

try {
    $apiInstance->listPOS($userId);
} catch (Exception $e) {
    echo 'Exception when calling POSApi->listPOS: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | **int**|  | |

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

## `searchPOS()`

```php
searchPOS($externalId, $externalStoreId, $storeId, $category): \Eloom\MercadoPagoApi\Model\SearchPOS200Response
```

Search points of sale

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\POSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$externalId = 'externalId_example'; // string
$externalStoreId = 'externalStoreId_example'; // string
$storeId = 'storeId_example'; // string
$category = 56; // int

try {
    $result = $apiInstance->searchPOS($externalId, $externalStoreId, $storeId, $category);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling POSApi->searchPOS: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **externalId** | **string**|  | [optional] |
| **externalStoreId** | **string**|  | [optional] |
| **storeId** | **string**|  | [optional] |
| **category** | **int**|  | [optional] |

### Return type

[**\Eloom\MercadoPagoApi\Model\SearchPOS200Response**](../Model/SearchPOS200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updatePOS()`

```php
updatePOS($id, $pOSRequest): \Eloom\MercadoPagoApi\Model\POS
```

Update a point of sale

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\POSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$pOSRequest = new \Eloom\MercadoPagoApi\Model\POSRequest(); // \Eloom\MercadoPagoApi\Model\POSRequest

try {
    $result = $apiInstance->updatePOS($id, $pOSRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling POSApi->updatePOS: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **pOSRequest** | [**\Eloom\MercadoPagoApi\Model\POSRequest**](../Model/POSRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\POS**](../Model/POS.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

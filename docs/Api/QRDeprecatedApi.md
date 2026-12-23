# Eloom\MercadoPagoApi\QRDeprecatedApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createDynamicQROrder()**](QRDeprecatedApi.md#createDynamicQROrder) | **PUT** /instore/orders/qr/seller/collectors/{user_id}/pos/{external_pos_id}/qrs | Create dynamic QR order (deprecated) |
| [**createInstoreOrderV1()**](QRDeprecatedApi.md#createInstoreOrderV1) | **PUT** /mpmobile/instore/qr/{user_id}/{external_id} | Create in-store order (deprecated V1) |
| [**createInstoreOrderV2()**](QRDeprecatedApi.md#createInstoreOrderV2) | **PUT** /instore/qr/seller/collectors/{user_id}/stores/{external_store_id}/pos/{external_pos_id}/orders | Create in-store order (deprecated V2) |
| [**createQRTrammaDynamic()**](QRDeprecatedApi.md#createQRTrammaDynamic) | **POST** /instore/orders/qr/seller/collectors/{user_id}/pos/{external_pos_id}/qrs | Create a QR trama (deprecated Dynamic QR) |
| [**deleteInstoreOrderV1()**](QRDeprecatedApi.md#deleteInstoreOrderV1) | **DELETE** /mpmobile/instore/qr/{user_id}/{external_id} | Delete in-store order (deprecated V1) |
| [**deleteInstoreOrderV2()**](QRDeprecatedApi.md#deleteInstoreOrderV2) | **DELETE** /instore/qr/seller/collectors/{user_id}/pos/{external_pos_id}/orders | Delete in-store order (deprecated V2) |
| [**getInstoreOrderV2()**](QRDeprecatedApi.md#getInstoreOrderV2) | **GET** /instore/qr/seller/collectors/{user_id}/pos/{external_pos_id}/orders | Get in-store order (deprecated V2) |


## `createDynamicQROrder()`

```php
createDynamicQROrder($userId, $externalPosId, $body)
```

Create dynamic QR order (deprecated)

**Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM) **Migration guide:** https://www.mercadopago.com/developers/en/docs/qr-code/orders/create-order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\QRDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$userId = 56; // int
$externalPosId = 'externalPosId_example'; // string
$body = array('key' => new \stdClass); // object

try {
    $apiInstance->createDynamicQROrder($userId, $externalPosId, $body);
} catch (Exception $e) {
    echo 'Exception when calling QRDeprecatedApi->createDynamicQROrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | **int**|  | |
| **externalPosId** | **string**|  | |
| **body** | **object**|  | |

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

## `createInstoreOrderV1()`

```php
createInstoreOrderV1($userId, $externalId, $body)
```

Create in-store order (deprecated V1)

**Migration guide:** https://www.mercadopago.com/developers/en/docs/qr-code/orders/create-order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\QRDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$userId = 56; // int
$externalId = 'externalId_example'; // string
$body = array('key' => new \stdClass); // object

try {
    $apiInstance->createInstoreOrderV1($userId, $externalId, $body);
} catch (Exception $e) {
    echo 'Exception when calling QRDeprecatedApi->createInstoreOrderV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | **int**|  | |
| **externalId** | **string**|  | |
| **body** | **object**|  | |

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

## `createInstoreOrderV2()`

```php
createInstoreOrderV2($userId, $externalStoreId, $externalPosId, $body)
```

Create in-store order (deprecated V2)

**Migration guide:** https://www.mercadopago.com/developers/en/docs/qr-code/orders/create-order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\QRDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$userId = 56; // int
$externalStoreId = 'externalStoreId_example'; // string
$externalPosId = 'externalPosId_example'; // string
$body = array('key' => new \stdClass); // object

try {
    $apiInstance->createInstoreOrderV2($userId, $externalStoreId, $externalPosId, $body);
} catch (Exception $e) {
    echo 'Exception when calling QRDeprecatedApi->createInstoreOrderV2: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | **int**|  | |
| **externalStoreId** | **string**|  | |
| **externalPosId** | **string**|  | |
| **body** | **object**|  | |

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

## `createQRTrammaDynamic()`

```php
createQRTrammaDynamic($userId, $externalPosId, $body)
```

Create a QR trama (deprecated Dynamic QR)

**Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM) **Migration guide:** https://www.mercadopago.com/developers/en/docs/qr-code/orders/create-order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\QRDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$userId = 56; // int
$externalPosId = 'externalPosId_example'; // string
$body = array('key' => new \stdClass); // object

try {
    $apiInstance->createQRTrammaDynamic($userId, $externalPosId, $body);
} catch (Exception $e) {
    echo 'Exception when calling QRDeprecatedApi->createQRTrammaDynamic: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | **int**|  | |
| **externalPosId** | **string**|  | |
| **body** | **object**|  | |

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

## `deleteInstoreOrderV1()`

```php
deleteInstoreOrderV1($userId, $externalId)
```

Delete in-store order (deprecated V1)

**Migration guide:** https://www.mercadopago.com/developers/en/docs/qr-code/orders/create-order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\QRDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$userId = 56; // int
$externalId = 'externalId_example'; // string

try {
    $apiInstance->deleteInstoreOrderV1($userId, $externalId);
} catch (Exception $e) {
    echo 'Exception when calling QRDeprecatedApi->deleteInstoreOrderV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | **int**|  | |
| **externalId** | **string**|  | |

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

## `deleteInstoreOrderV2()`

```php
deleteInstoreOrderV2($userId, $externalPosId)
```

Delete in-store order (deprecated V2)

**Migration guide:** https://www.mercadopago.com/developers/en/docs/qr-code/orders/create-order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\QRDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$userId = 56; // int
$externalPosId = 'externalPosId_example'; // string

try {
    $apiInstance->deleteInstoreOrderV2($userId, $externalPosId);
} catch (Exception $e) {
    echo 'Exception when calling QRDeprecatedApi->deleteInstoreOrderV2: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | **int**|  | |
| **externalPosId** | **string**|  | |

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

## `getInstoreOrderV2()`

```php
getInstoreOrderV2($userId, $externalPosId)
```

Get in-store order (deprecated V2)

**Migration guide:** https://www.mercadopago.com/developers/en/docs/qr-code/orders/create-order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\QRDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$userId = 56; // int
$externalPosId = 'externalPosId_example'; // string

try {
    $apiInstance->getInstoreOrderV2($userId, $externalPosId);
} catch (Exception $e) {
    echo 'Exception when calling QRDeprecatedApi->getInstoreOrderV2: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | **int**|  | |
| **externalPosId** | **string**|  | |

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

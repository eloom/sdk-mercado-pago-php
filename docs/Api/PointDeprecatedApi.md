# Eloom\MercadoPagoApi\PointDeprecatedApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**cancelPointPaymentIntent()**](PointDeprecatedApi.md#cancelPointPaymentIntent) | **DELETE** /point/integration-api/devices/{deviceid}/payment-intents/{paymentintentid} | Cancel a payment intent |
| [**createPointPaymentIntent()**](PointDeprecatedApi.md#createPointPaymentIntent) | **POST** /point/integration-api/devices/{deviceid}/payment-intents | Create a payment intent on a Point device |
| [**getPointPaymentIntent()**](PointDeprecatedApi.md#getPointPaymentIntent) | **GET** /point/integration-api/payment-intents/{paymentintentid} | Get payment intent details |
| [**listPointDevices()**](PointDeprecatedApi.md#listPointDevices) | **GET** /point/integration-api/devices | List Point devices |


## `cancelPointPaymentIntent()`

```php
cancelPointPaymentIntent($deviceid, $paymentintentid)
```

Cancel a payment intent

**Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PointDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$deviceid = 'deviceid_example'; // string
$paymentintentid = 'paymentintentid_example'; // string

try {
    $apiInstance->cancelPointPaymentIntent($deviceid, $paymentintentid);
} catch (Exception $e) {
    echo 'Exception when calling PointDeprecatedApi->cancelPointPaymentIntent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **deviceid** | **string**|  | |
| **paymentintentid** | **string**|  | |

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

## `createPointPaymentIntent()`

```php
createPointPaymentIntent($deviceid, $createPointPaymentIntentRequest): \Eloom\MercadoPagoApi\Model\CreatePointPaymentIntent201Response
```

Create a payment intent on a Point device

Creates a payment intent that is sent to a Point POS device for the customer to tap/insert their card. The device handles card capture. **Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM) **Idempotent:** Supports `X-Idempotency-Key` header to safely retry without duplicate charges. **Webhook events triggered:** point_integration_wh

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PointDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$deviceid = 'deviceid_example'; // string
$createPointPaymentIntentRequest = new \Eloom\MercadoPagoApi\Model\CreatePointPaymentIntentRequest(); // \Eloom\MercadoPagoApi\Model\CreatePointPaymentIntentRequest

try {
    $result = $apiInstance->createPointPaymentIntent($deviceid, $createPointPaymentIntentRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PointDeprecatedApi->createPointPaymentIntent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **deviceid** | **string**|  | |
| **createPointPaymentIntentRequest** | [**\Eloom\MercadoPagoApi\Model\CreatePointPaymentIntentRequest**](../Model/CreatePointPaymentIntentRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreatePointPaymentIntent201Response**](../Model/CreatePointPaymentIntent201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPointPaymentIntent()`

```php
getPointPaymentIntent($paymentintentid)
```

Get payment intent details

**Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PointDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$paymentintentid = 'paymentintentid_example'; // string

try {
    $apiInstance->getPointPaymentIntent($paymentintentid);
} catch (Exception $e) {
    echo 'Exception when calling PointDeprecatedApi->getPointPaymentIntent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **paymentintentid** | **string**|  | |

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

## `listPointDevices()`

```php
listPointDevices(): \Eloom\MercadoPagoApi\Model\ListPointDevices200Response
```

List Point devices

**Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PointDeprecatedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listPointDevices();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PointDeprecatedApi->listPointDevices: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Eloom\MercadoPagoApi\Model\ListPointDevices200Response**](../Model/ListPointDevices200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

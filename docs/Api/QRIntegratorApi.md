# Eloom\MercadoPagoApi\QRIntegratorApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createQRIntegratorConfig()**](QRIntegratorApi.md#createQRIntegratorConfig) | **PATCH** /instore/integrator | Create or update QR integrator configuration |
| [**getQRIntegratorConfig()**](QRIntegratorApi.md#getQRIntegratorConfig) | **GET** /instore/integrator | Get QR integrator configuration |


## `createQRIntegratorConfig()`

```php
createQRIntegratorConfig($createQRIntegratorConfigRequest)
```

Create or update QR integrator configuration

Configures the integrator settings for QR in-store payments.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\QRIntegratorApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$createQRIntegratorConfigRequest = new \Eloom\MercadoPagoApi\Model\CreateQRIntegratorConfigRequest(); // \Eloom\MercadoPagoApi\Model\CreateQRIntegratorConfigRequest

try {
    $apiInstance->createQRIntegratorConfig($createQRIntegratorConfigRequest);
} catch (Exception $e) {
    echo 'Exception when calling QRIntegratorApi->createQRIntegratorConfig: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createQRIntegratorConfigRequest** | [**\Eloom\MercadoPagoApi\Model\CreateQRIntegratorConfigRequest**](../Model/CreateQRIntegratorConfigRequest.md)|  | |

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

## `getQRIntegratorConfig()`

```php
getQRIntegratorConfig(): \Eloom\MercadoPagoApi\Model\GetQRIntegratorConfig200Response
```

Get QR integrator configuration

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\QRIntegratorApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getQRIntegratorConfig();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling QRIntegratorApi->getQRIntegratorConfig: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Eloom\MercadoPagoApi\Model\GetQRIntegratorConfig200Response**](../Model/GetQRIntegratorConfig200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

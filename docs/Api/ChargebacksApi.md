# Eloom\MercadoPagoApi\ChargebacksApi

Chargeback dispute management

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getChargeback()**](ChargebacksApi.md#getChargeback) | **GET** /v1/chargebacks/{id} | Get chargeback by ID |
| [**updateChargeback()**](ChargebacksApi.md#updateChargeback) | **PUT** /v1/chargebacks/{id} | Upload chargeback documentation |


## `getChargeback()`

```php
getChargeback($id): \Eloom\MercadoPagoApi\Model\GetChargeback200Response
```

Get chargeback by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ChargebacksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getChargeback($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChargebacksApi->getChargeback: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\GetChargeback200Response**](../Model/GetChargeback200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateChargeback()`

```php
updateChargeback($id, $updateChargebackRequest)
```

Upload chargeback documentation

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ChargebacksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$updateChargebackRequest = new \Eloom\MercadoPagoApi\Model\UpdateChargebackRequest(); // \Eloom\MercadoPagoApi\Model\UpdateChargebackRequest

try {
    $apiInstance->updateChargeback($id, $updateChargebackRequest);
} catch (Exception $e) {
    echo 'Exception when calling ChargebacksApi->updateChargeback: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **updateChargebackRequest** | [**\Eloom\MercadoPagoApi\Model\UpdateChargebackRequest**](../Model/UpdateChargebackRequest.md)|  | |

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

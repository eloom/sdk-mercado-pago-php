# Eloom\MercadoPagoApi\PreferenceApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**checkoutPreferencesIdExpirePut()**](PreferenceApi.md#checkoutPreferencesIdExpirePut) | **PUT** /checkout/preferences/{id}/expire | Expires a Preference |


## `checkoutPreferencesIdExpirePut()`

```php
checkoutPreferencesIdExpirePut($id): \Eloom\MercadoPagoApi\Model\Preference
```

Expires a Preference

Expires a payment preference. Enter the preference ID and it will be expired.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PreferenceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int | Preference ID

try {
    $result = $apiInstance->checkoutPreferencesIdExpirePut($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PreferenceApi->checkoutPreferencesIdExpirePut: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**| Preference ID | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Preference**](../Model/Preference.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

# Eloom\MercadoPagoApi\PreferencesApi

Checkout Pro — redirect-based hosted checkout via Preferences

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createPreference()**](PreferencesApi.md#createPreference) | **POST** /checkout/preferences | Create a preference |
| [**getPreference()**](PreferencesApi.md#getPreference) | **GET** /checkout/preferences/{id} | Get preference by ID |
| [**searchPreferences()**](PreferencesApi.md#searchPreferences) | **GET** /checkout/preferences/search | Search preferences |
| [**updatePreference()**](PreferencesApi.md#updatePreference) | **PUT** /checkout/preferences/{id} | Update a preference |


## `createPreference()`

```php
createPreference($preferenceRequest): \Eloom\MercadoPagoApi\Model\Preference
```

Create a preference

Creates a Checkout Pro preference. The response contains `init_point` (production) and  **Webhook events triggered:** payment, merchant_order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PreferencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$preferenceRequest = {"items":[{"title":"Premium Plan","quantity":1,"unit_price":99.9}],"payer":{"email":"customer@example.com"},"back_urls":{"success":"https://mystore.com/success","failure":"https://mystore.com/failure","pending":"https://mystore.com/pending"},"auto_return":"approved"}; // \Eloom\MercadoPagoApi\Model\PreferenceRequest

try {
    $result = $apiInstance->createPreference($preferenceRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PreferencesApi->createPreference: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **preferenceRequest** | [**\Eloom\MercadoPagoApi\Model\PreferenceRequest**](../Model/PreferenceRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Preference**](../Model/Preference.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPreference()`

```php
getPreference($id): \Eloom\MercadoPagoApi\Model\Preference
```

Get preference by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PreferencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getPreference($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PreferencesApi->getPreference: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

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

## `searchPreferences()`

```php
searchPreferences($externalReference, $marketplace, $siteId, $sponsorId, $limit, $offset): \Eloom\MercadoPagoApi\Model\SearchPreferences200Response
```

Search preferences

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PreferencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$externalReference = 'externalReference_example'; // string
$marketplace = 'marketplace_example'; // string
$siteId = 'siteId_example'; // string
$sponsorId = 56; // int
$limit = 30; // int
$offset = 0; // int

try {
    $result = $apiInstance->searchPreferences($externalReference, $marketplace, $siteId, $sponsorId, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PreferencesApi->searchPreferences: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **externalReference** | **string**|  | [optional] |
| **marketplace** | **string**|  | [optional] |
| **siteId** | **string**|  | [optional] |
| **sponsorId** | **int**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 30] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\Eloom\MercadoPagoApi\Model\SearchPreferences200Response**](../Model/SearchPreferences200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updatePreference()`

```php
updatePreference($id, $preferenceRequest): \Eloom\MercadoPagoApi\Model\Preference
```

Update a preference

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\PreferencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$preferenceRequest = new \Eloom\MercadoPagoApi\Model\PreferenceRequest(); // \Eloom\MercadoPagoApi\Model\PreferenceRequest

try {
    $result = $apiInstance->updatePreference($id, $preferenceRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PreferencesApi->updatePreference: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **preferenceRequest** | [**\Eloom\MercadoPagoApi\Model\PreferenceRequest**](../Model/PreferenceRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Preference**](../Model/Preference.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

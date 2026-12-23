# Eloom\MercadoPagoApi\AddressesApi

Customer shipping and billing addresses

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createCustomerAddress()**](AddressesApi.md#createCustomerAddress) | **POST** /v1/customers/{customer_id}/addresses | Create a customer address |
| [**deleteCustomerAddress()**](AddressesApi.md#deleteCustomerAddress) | **DELETE** /v1/customers/{customer_id}/addresses/{address_id} | Delete a customer address |
| [**getCustomerAddress()**](AddressesApi.md#getCustomerAddress) | **GET** /v1/customers/{customer_id}/addresses/{address_id} | Get a customer address |
| [**listCustomerAddresses()**](AddressesApi.md#listCustomerAddresses) | **GET** /v1/customers/{customer_id}/addresses | List customer addresses |
| [**updateCustomerAddress()**](AddressesApi.md#updateCustomerAddress) | **PUT** /v1/customers/{customer_id}/addresses/{address_id} | Update a customer address |


## `createCustomerAddress()`

```php
createCustomerAddress($customerId, $address): \Eloom\MercadoPagoApi\Model\Address
```

Create a customer address

Adds a shipping or billing address to a customer profile.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\AddressesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string
$address = {"zip_code":"01310-100","street_name":"Av. Paulista","street_number":"1000","city":"São Paulo","state":"SP"}; // \Eloom\MercadoPagoApi\Model\Address

try {
    $result = $apiInstance->createCustomerAddress($customerId, $address);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AddressesApi->createCustomerAddress: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerId** | **string**|  | |
| **address** | [**\Eloom\MercadoPagoApi\Model\Address**](../Model/Address.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Address**](../Model/Address.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteCustomerAddress()`

```php
deleteCustomerAddress($customerId, $addressId)
```

Delete a customer address

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\AddressesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string
$addressId = 'addressId_example'; // string

try {
    $apiInstance->deleteCustomerAddress($customerId, $addressId);
} catch (Exception $e) {
    echo 'Exception when calling AddressesApi->deleteCustomerAddress: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerId** | **string**|  | |
| **addressId** | **string**|  | |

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

## `getCustomerAddress()`

```php
getCustomerAddress($customerId, $addressId): \Eloom\MercadoPagoApi\Model\Address
```

Get a customer address

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\AddressesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string
$addressId = 'addressId_example'; // string

try {
    $result = $apiInstance->getCustomerAddress($customerId, $addressId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AddressesApi->getCustomerAddress: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerId** | **string**|  | |
| **addressId** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Address**](../Model/Address.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listCustomerAddresses()`

```php
listCustomerAddresses($customerId): \Eloom\MercadoPagoApi\Model\Address[]
```

List customer addresses

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\AddressesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string

try {
    $result = $apiInstance->listCustomerAddresses($customerId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AddressesApi->listCustomerAddresses: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerId** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Address[]**](../Model/Address.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateCustomerAddress()`

```php
updateCustomerAddress($customerId, $addressId, $address): \Eloom\MercadoPagoApi\Model\Address
```

Update a customer address

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\AddressesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string
$addressId = 'addressId_example'; // string
$address = new \Eloom\MercadoPagoApi\Model\Address(); // \Eloom\MercadoPagoApi\Model\Address

try {
    $result = $apiInstance->updateCustomerAddress($customerId, $addressId, $address);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AddressesApi->updateCustomerAddress: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerId** | **string**|  | |
| **addressId** | **string**|  | |
| **address** | [**\Eloom\MercadoPagoApi\Model\Address**](../Model/Address.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Address**](../Model/Address.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

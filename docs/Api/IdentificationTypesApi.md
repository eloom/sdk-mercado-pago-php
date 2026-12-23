# Eloom\MercadoPagoApi\IdentificationTypesApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**listIdentificationTypes()**](IdentificationTypesApi.md#listIdentificationTypes) | **GET** /v1/identification_types | List identification types |


## `listIdentificationTypes()`

```php
listIdentificationTypes(): \Eloom\MercadoPagoApi\Model\ListIdentificationTypes200ResponseInner[]
```

List identification types

Returns valid ID document types for the credential's site_id. Examples: CPF/CNPJ (Brazil), DNI/CUIL/CUIT (Argentina), RFC/CURP (Mexico). Use this to populate identification type selectors and validate inputs.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\IdentificationTypesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listIdentificationTypes();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IdentificationTypesApi->listIdentificationTypes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Eloom\MercadoPagoApi\Model\ListIdentificationTypes200ResponseInner[]**](../Model/ListIdentificationTypes200ResponseInner.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

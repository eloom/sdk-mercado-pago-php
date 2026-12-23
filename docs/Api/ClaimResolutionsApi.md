# Eloom\MercadoPagoApi\ClaimResolutionsApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getClaimMediationResolutions()**](ClaimResolutionsApi.md#getClaimMediationResolutions) | **GET** /post-purchase/v1/claims/{claim_id}/expected-resolutions | Get expected mediation resolutions |
| [**requestClaimMediation()**](ClaimResolutionsApi.md#requestClaimMediation) | **POST** /post-purchase/v1/claims/{claim_id}/actions/open-dispute | Request claim mediation |


## `getClaimMediationResolutions()`

```php
getClaimMediationResolutions($claimId): \Eloom\MercadoPagoApi\Model\MediationResolution[]
```

Get expected mediation resolutions

Returns the possible resolution options for a claim at the mediation stage.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimResolutionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int

try {
    $result = $apiInstance->getClaimMediationResolutions($claimId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClaimResolutionsApi->getClaimMediationResolutions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\MediationResolution[]**](../Model/MediationResolution.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `requestClaimMediation()`

```php
requestClaimMediation($claimId)
```

Request claim mediation

Escalates a claim to mediation, requesting MP to intervene in the dispute.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimResolutionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int

try {
    $apiInstance->requestClaimMediation($claimId);
} catch (Exception $e) {
    echo 'Exception when calling ClaimResolutionsApi->requestClaimMediation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |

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

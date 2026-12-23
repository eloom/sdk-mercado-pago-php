# Eloom\MercadoPagoApi\ClaimsApi

Post-sale claim details and search

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getClaim()**](ClaimsApi.md#getClaim) | **GET** /post-purchase/v1/claims/{claim_id} | Get claim details |
| [**getClaimEvidence()**](ClaimsApi.md#getClaimEvidence) | **GET** /post-purchase/v1/claims/{claim_id}/evidences | Get claim evidence |
| [**getClaimHistory()**](ClaimsApi.md#getClaimHistory) | **GET** /post-purchase/v1/claims/{claim_id}/status_history | Get claim status history |
| [**getClaimReasons()**](ClaimsApi.md#getClaimReasons) | **GET** /post-purchase/v1/claims/reasons/{reason_id} | Get claim reason |
| [**searchClaims()**](ClaimsApi.md#searchClaims) | **GET** /post-purchase/v1/claims/search | Search claims |


## `getClaim()`

```php
getClaim($claimId): \Eloom\MercadoPagoApi\Model\Claim
```

Get claim details

Returns full details of a post-sale claim including status, stage, and players.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int

try {
    $result = $apiInstance->getClaim($claimId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClaimsApi->getClaim: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Claim**](../Model/Claim.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getClaimEvidence()`

```php
getClaimEvidence($claimId): \Eloom\MercadoPagoApi\Model\ClaimEvidence[]
```

Get claim evidence

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int

try {
    $result = $apiInstance->getClaimEvidence($claimId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClaimsApi->getClaimEvidence: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ClaimEvidence[]**](../Model/ClaimEvidence.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getClaimHistory()`

```php
getClaimHistory($claimId): \Eloom\MercadoPagoApi\Model\ClaimHistoryEntry[]
```

Get claim status history

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int

try {
    $result = $apiInstance->getClaimHistory($claimId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClaimsApi->getClaimHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ClaimHistoryEntry[]**](../Model/ClaimHistoryEntry.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getClaimReasons()`

```php
getClaimReasons($reasonId): \Eloom\MercadoPagoApi\Model\ClaimReason
```

Get claim reason

Returns the description and metadata for a specific claim reason code.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reasonId = 'reasonId_example'; // string

try {
    $result = $apiInstance->getClaimReasons($reasonId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClaimsApi->getClaimReasons: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **reasonId** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ClaimReason**](../Model/ClaimReason.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchClaims()`

```php
searchClaims($id, $type, $stage, $status, $limit, $offset): \Eloom\MercadoPagoApi\Model\ClaimSearchResult
```

Search claims

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$type = 'type_example'; // string
$stage = 'stage_example'; // string
$status = 'status_example'; // string
$limit = 30; // int
$offset = 0; // int

try {
    $result = $apiInstance->searchClaims($id, $type, $stage, $status, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClaimsApi->searchClaims: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | [optional] |
| **type** | **string**|  | [optional] |
| **stage** | **string**|  | [optional] |
| **status** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 30] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\Eloom\MercadoPagoApi\Model\ClaimSearchResult**](../Model/ClaimSearchResult.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

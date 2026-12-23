# Eloom\MercadoPagoApi\ClaimShippingApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**uploadShippingEvidence()**](ClaimShippingApi.md#uploadShippingEvidence) | **POST** /post-purchase/v1/claims/{claim_id}/actions/evidences | Upload shipping evidence |


## `uploadShippingEvidence()`

```php
uploadShippingEvidence($claimId, $uploadShippingEvidenceRequest)
```

Upload shipping evidence

Uploads shipping evidence (tracking code, proof of delivery) to support the seller's case in a claim. Accepted as part of the claims resolution process.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimShippingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int
$uploadShippingEvidenceRequest = new \Eloom\MercadoPagoApi\Model\UploadShippingEvidenceRequest(); // \Eloom\MercadoPagoApi\Model\UploadShippingEvidenceRequest

try {
    $apiInstance->uploadShippingEvidence($claimId, $uploadShippingEvidenceRequest);
} catch (Exception $e) {
    echo 'Exception when calling ClaimShippingApi->uploadShippingEvidence: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |
| **uploadShippingEvidenceRequest** | [**\Eloom\MercadoPagoApi\Model\UploadShippingEvidenceRequest**](../Model/UploadShippingEvidenceRequest.md)|  | |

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

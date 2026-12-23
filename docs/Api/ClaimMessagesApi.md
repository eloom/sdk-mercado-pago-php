# Eloom\MercadoPagoApi\ClaimMessagesApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**attachClaimFile()**](ClaimMessagesApi.md#attachClaimFile) | **POST** /post-purchase/v1/claims/{claim_id}/attachments | Attach a file to a claim message |
| [**downloadClaimFile()**](ClaimMessagesApi.md#downloadClaimFile) | **GET** /post-purchase/v1/claims/{claim_id}/attachments/{fileName}/download | Download an attached file |
| [**getClaimFile()**](ClaimMessagesApi.md#getClaimFile) | **GET** /post-purchase/v1/claims/{claim_id}/attachments/{fileName} | Get attached file metadata |
| [**getClaimMessages()**](ClaimMessagesApi.md#getClaimMessages) | **GET** /post-purchase/v1/claims/{claim_id}/messages | Get claim messages |
| [**sendClaimMessage()**](ClaimMessagesApi.md#sendClaimMessage) | **POST** /post-purchase/v1/claims/{claim_id}/actions/send-message | Send a message in a claim |


## `attachClaimFile()`

```php
attachClaimFile($claimId, $file): \Eloom\MercadoPagoApi\Model\AttachClaimFile201Response
```

Attach a file to a claim message

Uploads and attaches a file (image, PDF) to a claim. Supported formats: JPEG, PNG, PDF. Max size: 10 MB.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimMessagesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int
$file = '/path/to/file.txt'; // \SplFileObject | File to attach (JPEG, PNG, or PDF, max 10 MB)

try {
    $result = $apiInstance->attachClaimFile($claimId, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClaimMessagesApi->attachClaimFile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |
| **file** | **\SplFileObject****\SplFileObject**| File to attach (JPEG, PNG, or PDF, max 10 MB) | |

### Return type

[**\Eloom\MercadoPagoApi\Model\AttachClaimFile201Response**](../Model/AttachClaimFile201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `downloadClaimFile()`

```php
downloadClaimFile($claimId, $fileName): \SplFileObject
```

Download an attached file

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimMessagesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int
$fileName = 'fileName_example'; // string

try {
    $result = $apiInstance->downloadClaimFile($claimId, $fileName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClaimMessagesApi->downloadClaimFile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |
| **fileName** | **string**|  | |

### Return type

**\SplFileObject**

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/octet-stream`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getClaimFile()`

```php
getClaimFile($claimId, $fileName): \Eloom\MercadoPagoApi\Model\GetClaimFile200Response
```

Get attached file metadata

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimMessagesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int
$fileName = 'fileName_example'; // string

try {
    $result = $apiInstance->getClaimFile($claimId, $fileName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClaimMessagesApi->getClaimFile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |
| **fileName** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\GetClaimFile200Response**](../Model/GetClaimFile200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getClaimMessages()`

```php
getClaimMessages($claimId): \Eloom\MercadoPagoApi\Model\ClaimMessage[]
```

Get claim messages

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimMessagesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int

try {
    $result = $apiInstance->getClaimMessages($claimId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ClaimMessagesApi->getClaimMessages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ClaimMessage[]**](../Model/ClaimMessage.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sendClaimMessage()`

```php
sendClaimMessage($claimId, $sendMessageRequest, $applicationId)
```

Send a message in a claim

Sends a text message (with optional attachments) in the claim thread.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ClaimMessagesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$claimId = 56; // int
$sendMessageRequest = new \Eloom\MercadoPagoApi\Model\SendMessageRequest(); // \Eloom\MercadoPagoApi\Model\SendMessageRequest
$applicationId = 'applicationId_example'; // string

try {
    $apiInstance->sendClaimMessage($claimId, $sendMessageRequest, $applicationId);
} catch (Exception $e) {
    echo 'Exception when calling ClaimMessagesApi->sendClaimMessage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **claimId** | **int**|  | |
| **sendMessageRequest** | [**\Eloom\MercadoPagoApi\Model\SendMessageRequest**](../Model/SendMessageRequest.md)|  | |
| **applicationId** | **string**|  | [optional] |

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

# Eloom\MercadoPagoApi\TerminalsApi

Point hardware terminal management and print actions

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**cancelPointRefundIntent()**](TerminalsApi.md#cancelPointRefundIntent) | **DELETE** /point/integration-api/devices/{deviceid}/refund/{refundintentid} | Cancel a refund intent on a terminal |
| [**cancelTerminalAction()**](TerminalsApi.md#cancelTerminalAction) | **POST** /terminals/v1/actions/{action_id}/cancel | Cancel a terminal action |
| [**createPointRefundIntent()**](TerminalsApi.md#createPointRefundIntent) | **POST** /point/integration-api/devices/{deviceid}/refund | Create a refund intent on a terminal |
| [**createTerminalAction()**](TerminalsApi.md#createTerminalAction) | **POST** /terminals/v1/actions | Create a terminal print action |
| [**getPointRefundIntent()**](TerminalsApi.md#getPointRefundIntent) | **GET** /point/integration-api/refund/{refundintentid} | Get a refund intent status |
| [**getTerminalAction()**](TerminalsApi.md#getTerminalAction) | **GET** /terminals/v1/actions/{action_id} | Get terminal action status |
| [**listTerminals()**](TerminalsApi.md#listTerminals) | **GET** /terminals/v1/list | Get list of terminals |
| [**updateTerminalOperationMode()**](TerminalsApi.md#updateTerminalOperationMode) | **PATCH** /terminals/v1/setup | Update terminal operation mode |


## `cancelPointRefundIntent()`

```php
cancelPointRefundIntent($deviceid, $refundintentid)
```

Cancel a refund intent on a terminal

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\TerminalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$deviceid = 'deviceid_example'; // string
$refundintentid = 'refundintentid_example'; // string

try {
    $apiInstance->cancelPointRefundIntent($deviceid, $refundintentid);
} catch (Exception $e) {
    echo 'Exception when calling TerminalsApi->cancelPointRefundIntent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **deviceid** | **string**|  | |
| **refundintentid** | **string**|  | |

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

## `cancelTerminalAction()`

```php
cancelTerminalAction($actionId)
```

Cancel a terminal action

**Available in:** Argentina, Brazil, Chile, Mexico (MLA, MLB, MLC, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\TerminalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$actionId = 'actionId_example'; // string

try {
    $apiInstance->cancelTerminalAction($actionId);
} catch (Exception $e) {
    echo 'Exception when calling TerminalsApi->cancelTerminalAction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **actionId** | **string**|  | |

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

## `createPointRefundIntent()`

```php
createPointRefundIntent($deviceid, $createPointRefundIntentRequest): \Eloom\MercadoPagoApi\Model\CreatePointRefundIntent200Response
```

Create a refund intent on a terminal

Initiates a refund intent on a Point terminal device.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\TerminalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$deviceid = 'deviceid_example'; // string | Terminal device identifier
$createPointRefundIntentRequest = new \Eloom\MercadoPagoApi\Model\CreatePointRefundIntentRequest(); // \Eloom\MercadoPagoApi\Model\CreatePointRefundIntentRequest

try {
    $result = $apiInstance->createPointRefundIntent($deviceid, $createPointRefundIntentRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TerminalsApi->createPointRefundIntent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **deviceid** | **string**| Terminal device identifier | |
| **createPointRefundIntentRequest** | [**\Eloom\MercadoPagoApi\Model\CreatePointRefundIntentRequest**](../Model/CreatePointRefundIntentRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreatePointRefundIntent200Response**](../Model/CreatePointRefundIntent200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createTerminalAction()`

```php
createTerminalAction($createTerminalActionRequest): \Eloom\MercadoPagoApi\Model\CreateTerminalAction200Response
```

Create a terminal print action

Sends a print action to a Point terminal — either a receipt image or a DTE (electronic tax document, available in Chile/MLC only). Set `type` to `PRINT_INFO` for image printing or `PRINT_DTE` for DTE. **Available in:** Argentina, Brazil, Chile, Mexico (MLA, MLB, MLC, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\TerminalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$createTerminalActionRequest = new \Eloom\MercadoPagoApi\Model\CreateTerminalActionRequest(); // \Eloom\MercadoPagoApi\Model\CreateTerminalActionRequest

try {
    $result = $apiInstance->createTerminalAction($createTerminalActionRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TerminalsApi->createTerminalAction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createTerminalActionRequest** | [**\Eloom\MercadoPagoApi\Model\CreateTerminalActionRequest**](../Model/CreateTerminalActionRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateTerminalAction200Response**](../Model/CreateTerminalAction200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPointRefundIntent()`

```php
getPointRefundIntent($refundintentid): \Eloom\MercadoPagoApi\Model\GetPointRefundIntent200Response
```

Get a refund intent status

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\TerminalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$refundintentid = 'refundintentid_example'; // string | Refund intent identifier

try {
    $result = $apiInstance->getPointRefundIntent($refundintentid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TerminalsApi->getPointRefundIntent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **refundintentid** | **string**| Refund intent identifier | |

### Return type

[**\Eloom\MercadoPagoApi\Model\GetPointRefundIntent200Response**](../Model/GetPointRefundIntent200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getTerminalAction()`

```php
getTerminalAction($actionId): \Eloom\MercadoPagoApi\Model\GetTerminalAction200Response
```

Get terminal action status

**Available in:** Argentina, Brazil, Chile, Mexico (MLA, MLB, MLC, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\TerminalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$actionId = 'actionId_example'; // string

try {
    $result = $apiInstance->getTerminalAction($actionId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TerminalsApi->getTerminalAction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **actionId** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\GetTerminalAction200Response**](../Model/GetTerminalAction200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listTerminals()`

```php
listTerminals(): \Eloom\MercadoPagoApi\Model\ListTerminals200Response
```

Get list of terminals

Returns all Point hardware terminals registered to the account. **Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\TerminalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listTerminals();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TerminalsApi->listTerminals: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Eloom\MercadoPagoApi\Model\ListTerminals200Response**](../Model/ListTerminals200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateTerminalOperationMode()`

```php
updateTerminalOperationMode($updateTerminalOperationModeRequest)
```

Update terminal operation mode

Changes the operating mode of one or more terminals. PDV — integrated POS mode (connected to your system); STANDALONE — independent mode (no system integration). **Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\TerminalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$updateTerminalOperationModeRequest = new \Eloom\MercadoPagoApi\Model\UpdateTerminalOperationModeRequest(); // \Eloom\MercadoPagoApi\Model\UpdateTerminalOperationModeRequest

try {
    $apiInstance->updateTerminalOperationMode($updateTerminalOperationModeRequest);
} catch (Exception $e) {
    echo 'Exception when calling TerminalsApi->updateTerminalOperationMode: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **updateTerminalOperationModeRequest** | [**\Eloom\MercadoPagoApi\Model\UpdateTerminalOperationModeRequest**](../Model/UpdateTerminalOperationModeRequest.md)|  | |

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

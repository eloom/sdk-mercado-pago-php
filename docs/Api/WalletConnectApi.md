# Eloom\MercadoPagoApi\WalletConnectApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createAdvancedPayment()**](WalletConnectApi.md#createAdvancedPayment) | **POST** /v1/advanced_payments | Create an advanced payment |
| [**createWalletAgreement()**](WalletConnectApi.md#createWalletAgreement) | **POST** /v2/wallet_connect/agreements | Create a Wallet Connect agreement |
| [**createWalletDiscount()**](WalletConnectApi.md#createWalletDiscount) | **POST** /v2/wallet_connect/discounts | Create a discount promise |
| [**createWalletPayerToken()**](WalletConnectApi.md#createWalletPayerToken) | **POST** /v2/wallet_connect/agreements/{agreement_id}/payer_token | Create a payer token from agreement |
| [**deleteWalletAgreement()**](WalletConnectApi.md#deleteWalletAgreement) | **DELETE** /v2/wallet_connect/agreements/{agreement_id} | Revoke a Wallet Connect agreement |
| [**getAdvancedPayment()**](WalletConnectApi.md#getAdvancedPayment) | **GET** /v1/advanced_payments/{advanced_payment_id} | Get an advanced payment |
| [**getWalletAgreement()**](WalletConnectApi.md#getWalletAgreement) | **GET** /v2/wallet_connect/agreements/{agreement_id} | Get a Wallet Connect agreement |
| [**updateAdvancedPayment()**](WalletConnectApi.md#updateAdvancedPayment) | **PUT** /v1/advanced_payments/{advanced_payment_id} | Capture or cancel an advanced payment |
| [**validateWalletCoupon()**](WalletConnectApi.md#validateWalletCoupon) | **POST** /v2/wallet_connect/coupons | Validate a coupon |


## `createAdvancedPayment()`

```php
createAdvancedPayment($xIdempotencyKey, $createAdvancedPaymentRequest, $xMeliSessionId): \Eloom\MercadoPagoApi\Model\CreateAdvancedPayment201Response
```

Create an advanced payment

Creates a Wallet Connect advanced payment (marketplace split payment).  **Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\WalletConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$xIdempotencyKey = 'xIdempotencyKey_example'; // string
$createAdvancedPaymentRequest = new \Eloom\MercadoPagoApi\Model\CreateAdvancedPaymentRequest(); // \Eloom\MercadoPagoApi\Model\CreateAdvancedPaymentRequest
$xMeliSessionId = 'xMeliSessionId_example'; // string

try {
    $result = $apiInstance->createAdvancedPayment($xIdempotencyKey, $createAdvancedPaymentRequest, $xMeliSessionId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletConnectApi->createAdvancedPayment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **xIdempotencyKey** | **string**|  | |
| **createAdvancedPaymentRequest** | [**\Eloom\MercadoPagoApi\Model\CreateAdvancedPaymentRequest**](../Model/CreateAdvancedPaymentRequest.md)|  | |
| **xMeliSessionId** | **string**|  | [optional] |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateAdvancedPayment201Response**](../Model/CreateAdvancedPayment201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createWalletAgreement()`

```php
createWalletAgreement($createWalletAgreementRequest, $clientId, $xPlatformId): \Eloom\MercadoPagoApi\Model\CreateWalletAgreement200Response
```

Create a Wallet Connect agreement

Creates an authorization agreement for Wallet Connect. Returns an agreement token to redirect the payer to MP for wallet authorization. **Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\WalletConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$createWalletAgreementRequest = new \Eloom\MercadoPagoApi\Model\CreateWalletAgreementRequest(); // \Eloom\MercadoPagoApi\Model\CreateWalletAgreementRequest
$clientId = 'clientId_example'; // string
$xPlatformId = 'xPlatformId_example'; // string

try {
    $result = $apiInstance->createWalletAgreement($createWalletAgreementRequest, $clientId, $xPlatformId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletConnectApi->createWalletAgreement: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createWalletAgreementRequest** | [**\Eloom\MercadoPagoApi\Model\CreateWalletAgreementRequest**](../Model/CreateWalletAgreementRequest.md)|  | |
| **clientId** | **string**|  | [optional] |
| **xPlatformId** | **string**|  | [optional] |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateWalletAgreement200Response**](../Model/CreateWalletAgreement200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createWalletDiscount()`

```php
createWalletDiscount($xPayerToken, $createWalletDiscountRequest): \Eloom\MercadoPagoApi\Model\CreateWalletDiscount200Response
```

Create a discount promise

Validates a coupon and returns discount amount and legal terms.  **Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\WalletConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$xPayerToken = 'xPayerToken_example'; // string | Payer wallet token from agreement flow.
$createWalletDiscountRequest = new \Eloom\MercadoPagoApi\Model\CreateWalletDiscountRequest(); // \Eloom\MercadoPagoApi\Model\CreateWalletDiscountRequest

try {
    $result = $apiInstance->createWalletDiscount($xPayerToken, $createWalletDiscountRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletConnectApi->createWalletDiscount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **xPayerToken** | **string**| Payer wallet token from agreement flow. | |
| **createWalletDiscountRequest** | [**\Eloom\MercadoPagoApi\Model\CreateWalletDiscountRequest**](../Model/CreateWalletDiscountRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateWalletDiscount200Response**](../Model/CreateWalletDiscount200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createWalletPayerToken()`

```php
createWalletPayerToken($agreementId, $createWalletPayerTokenRequest, $xPlatformId): \Eloom\MercadoPagoApi\Model\CreateWalletPayerToken200Response
```

Create a payer token from agreement

**Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\WalletConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agreementId = 'agreementId_example'; // string
$createWalletPayerTokenRequest = new \Eloom\MercadoPagoApi\Model\CreateWalletPayerTokenRequest(); // \Eloom\MercadoPagoApi\Model\CreateWalletPayerTokenRequest
$xPlatformId = 'xPlatformId_example'; // string

try {
    $result = $apiInstance->createWalletPayerToken($agreementId, $createWalletPayerTokenRequest, $xPlatformId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletConnectApi->createWalletPayerToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agreementId** | **string**|  | |
| **createWalletPayerTokenRequest** | [**\Eloom\MercadoPagoApi\Model\CreateWalletPayerTokenRequest**](../Model/CreateWalletPayerTokenRequest.md)|  | |
| **xPlatformId** | **string**|  | [optional] |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateWalletPayerToken200Response**](../Model/CreateWalletPayerToken200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteWalletAgreement()`

```php
deleteWalletAgreement($agreementId, $clientId, $xPlatformId)
```

Revoke a Wallet Connect agreement

**Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\WalletConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agreementId = 'agreementId_example'; // string
$clientId = 'clientId_example'; // string
$xPlatformId = 'xPlatformId_example'; // string

try {
    $apiInstance->deleteWalletAgreement($agreementId, $clientId, $xPlatformId);
} catch (Exception $e) {
    echo 'Exception when calling WalletConnectApi->deleteWalletAgreement: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agreementId** | **string**|  | |
| **clientId** | **string**|  | [optional] |
| **xPlatformId** | **string**|  | [optional] |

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

## `getAdvancedPayment()`

```php
getAdvancedPayment($advancedPaymentId): \Eloom\MercadoPagoApi\Model\CreateAdvancedPayment201Response
```

Get an advanced payment

**Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\WalletConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$advancedPaymentId = 56; // int

try {
    $result = $apiInstance->getAdvancedPayment($advancedPaymentId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletConnectApi->getAdvancedPayment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **advancedPaymentId** | **int**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateAdvancedPayment201Response**](../Model/CreateAdvancedPayment201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWalletAgreement()`

```php
getWalletAgreement($agreementId, $clientId, $xPlatformId): \Eloom\MercadoPagoApi\Model\GetWalletAgreement200Response
```

Get a Wallet Connect agreement

**Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\WalletConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agreementId = 'agreementId_example'; // string
$clientId = 'clientId_example'; // string
$xPlatformId = 'xPlatformId_example'; // string

try {
    $result = $apiInstance->getWalletAgreement($agreementId, $clientId, $xPlatformId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletConnectApi->getWalletAgreement: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agreementId** | **string**|  | |
| **clientId** | **string**|  | [optional] |
| **xPlatformId** | **string**|  | [optional] |

### Return type

[**\Eloom\MercadoPagoApi\Model\GetWalletAgreement200Response**](../Model/GetWalletAgreement200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAdvancedPayment()`

```php
updateAdvancedPayment($advancedPaymentId, $updateAdvancedPaymentRequest): \Eloom\MercadoPagoApi\Model\CreateAdvancedPayment201Response
```

Capture or cancel an advanced payment

Capture (capture=true) or cancel (status=cancelled).  **Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\WalletConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$advancedPaymentId = 56; // int
$updateAdvancedPaymentRequest = new \Eloom\MercadoPagoApi\Model\UpdateAdvancedPaymentRequest(); // \Eloom\MercadoPagoApi\Model\UpdateAdvancedPaymentRequest

try {
    $result = $apiInstance->updateAdvancedPayment($advancedPaymentId, $updateAdvancedPaymentRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletConnectApi->updateAdvancedPayment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **advancedPaymentId** | **int**|  | |
| **updateAdvancedPaymentRequest** | [**\Eloom\MercadoPagoApi\Model\UpdateAdvancedPaymentRequest**](../Model/UpdateAdvancedPaymentRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateAdvancedPayment201Response**](../Model/CreateAdvancedPayment201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `validateWalletCoupon()`

```php
validateWalletCoupon($xPayerToken, $validateWalletCouponRequest): \Eloom\MercadoPagoApi\Model\ValidateWalletCoupon200Response
```

Validate a coupon

Checks coupon status and returns description and legal terms.  **Available in:** Argentina, Brazil, Mexico (MLA, MLB, MLM)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\WalletConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$xPayerToken = 'xPayerToken_example'; // string
$validateWalletCouponRequest = new \Eloom\MercadoPagoApi\Model\ValidateWalletCouponRequest(); // \Eloom\MercadoPagoApi\Model\ValidateWalletCouponRequest

try {
    $result = $apiInstance->validateWalletCoupon($xPayerToken, $validateWalletCouponRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletConnectApi->validateWalletCoupon: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **xPayerToken** | **string**|  | |
| **validateWalletCouponRequest** | [**\Eloom\MercadoPagoApi\Model\ValidateWalletCouponRequest**](../Model/ValidateWalletCouponRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ValidateWalletCoupon200Response**](../Model/ValidateWalletCoupon200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

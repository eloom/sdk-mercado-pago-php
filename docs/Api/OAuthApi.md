# Eloom\MercadoPagoApi\OAuthApi

Authorization flows for marketplace on-behalf-of and Wallet Connect

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createOAuthToken()**](OAuthApi.md#createOAuthToken) | **POST** /oauth/token | Create OAuth token |


## `createOAuthToken()`

```php
createOAuthToken($createOAuthTokenRequest): \Eloom\MercadoPagoApi\Model\CreateOAuthToken200Response
```

Create OAuth token

Exchanges authorization codes for access tokens, refreshes expired tokens, or requests client credentials tokens for machine-to-machine flows. **Security notes:** - The `state` parameter is mandatory for authorization_code flows to prevent CSRF. - Store refresh tokens in server-side encrypted storage — never in localStorage. - Rotate `client_secret` regularly and store in a secrets manager.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Eloom\MercadoPagoApi\Api\OAuthApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$createOAuthTokenRequest = {"client_id":"1234567890","client_secret":"YOUR_CLIENT_SECRET","grant_type":"authorization_code","code":"TG-abc123def456","redirect_uri":"https://myapp.com/oauth/callback"}; // \Eloom\MercadoPagoApi\Model\CreateOAuthTokenRequest

try {
    $result = $apiInstance->createOAuthToken($createOAuthTokenRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OAuthApi->createOAuthToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createOAuthTokenRequest** | [**\Eloom\MercadoPagoApi\Model\CreateOAuthTokenRequest**](../Model/CreateOAuthTokenRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CreateOAuthToken200Response**](../Model/CreateOAuthToken200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

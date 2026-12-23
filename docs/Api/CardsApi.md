# Eloom\MercadoPagoApi\CardsApi

Saved cards and card tokenization

All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createCardToken()**](CardsApi.md#createCardToken) | **POST** /v1/card_tokens | Create a card token (client-side only) |
| [**deleteCard()**](CardsApi.md#deleteCard) | **DELETE** /v1/customers/{customer_id}/cards/{id} | Delete a saved card |
| [**getCard()**](CardsApi.md#getCard) | **GET** /v1/customers/{customer_id}/cards/{id} | Get a saved card |
| [**getCardToken()**](CardsApi.md#getCardToken) | **GET** /v1/card_tokens/{id} | Get a card token |
| [**listCards()**](CardsApi.md#listCards) | **GET** /v1/customers/{customer_id}/cards | List customer cards |
| [**saveCard()**](CardsApi.md#saveCard) | **POST** /v1/customers/{customer_id}/cards | Save a card to a customer |
| [**updateCard()**](CardsApi.md#updateCard) | **PUT** /v1/customers/{customer_id}/cards/{id} | Update a saved card |


## `createCardToken()`

```php
createCardToken($cardTokenRequest): \Eloom\MercadoPagoApi\Model\CardToken
```

Create a card token (client-side only)

**CLIENT-SIDE ONLY.** Creates a single-use card token from raw card data. Call this from your frontend using MercadoPago.js with the PUBLIC_KEY. Never call this endpoint server-side — doing so puts raw PAN and CVV on your server and brings your integration into full PCI DSS scope. **PCI scope:** Handling this endpoint brings your integration into PCI DSS scope. **Auth note:** Use PUBLIC_KEY for this endpoint (not ACCESS_TOKEN). Public key is safe in frontend code. Using ACCESS_TOKEN here from the browser exposes your server credentials.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: publicKey
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setApiKey('X-Public-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-Public-Key', 'Bearer');


$apiInstance = new Eloom\MercadoPagoApi\Api\CardsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cardTokenRequest = new \Eloom\MercadoPagoApi\Model\CardTokenRequest(); // \Eloom\MercadoPagoApi\Model\CardTokenRequest

try {
    $result = $apiInstance->createCardToken($cardTokenRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CardsApi->createCardToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cardTokenRequest** | [**\Eloom\MercadoPagoApi\Model\CardTokenRequest**](../Model/CardTokenRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CardToken**](../Model/CardToken.md)

### Authorization

[publicKey](../../README.md#publicKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteCard()`

```php
deleteCard($customerId, $id): \Eloom\MercadoPagoApi\Model\Card
```

Delete a saved card

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\CardsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteCard($customerId, $id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CardsApi->deleteCard: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerId** | **string**|  | |
| **id** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Card**](../Model/Card.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCard()`

```php
getCard($customerId, $id): \Eloom\MercadoPagoApi\Model\Card
```

Get a saved card

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\CardsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string
$id = 'id_example'; // string

try {
    $result = $apiInstance->getCard($customerId, $id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CardsApi->getCard: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerId** | **string**|  | |
| **id** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Card**](../Model/Card.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCardToken()`

```php
getCardToken($id): \Eloom\MercadoPagoApi\Model\CardToken
```

Get a card token

**PCI scope:** Handling this endpoint brings your integration into PCI DSS scope.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\CardsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getCardToken($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CardsApi->getCardToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\CardToken**](../Model/CardToken.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listCards()`

```php
listCards($customerId): \Eloom\MercadoPagoApi\Model\Card[]
```

List customer cards

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\CardsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string

try {
    $result = $apiInstance->listCards($customerId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CardsApi->listCards: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerId** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Card[]**](../Model/Card.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `saveCard()`

```php
saveCard($customerId, $saveCardRequest): \Eloom\MercadoPagoApi\Model\Card
```

Save a card to a customer

Saves a tokenized card to a customer profile for future payments. The token must be created client-side via MercadoPago.js. Raw card data must never pass through your server. **PCI scope:** Handling this endpoint brings your integration into PCI DSS scope.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\CardsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string
$saveCardRequest = new \Eloom\MercadoPagoApi\Model\SaveCardRequest(); // \Eloom\MercadoPagoApi\Model\SaveCardRequest

try {
    $result = $apiInstance->saveCard($customerId, $saveCardRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CardsApi->saveCard: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerId** | **string**|  | |
| **saveCardRequest** | [**\Eloom\MercadoPagoApi\Model\SaveCardRequest**](../Model/SaveCardRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Card**](../Model/Card.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateCard()`

```php
updateCard($customerId, $id, $updateCardRequest): \Eloom\MercadoPagoApi\Model\Card
```

Update a saved card

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\CardsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string
$id = 'id_example'; // string
$updateCardRequest = new \Eloom\MercadoPagoApi\Model\UpdateCardRequest(); // \Eloom\MercadoPagoApi\Model\UpdateCardRequest

try {
    $result = $apiInstance->updateCard($customerId, $id, $updateCardRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CardsApi->updateCard: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerId** | **string**|  | |
| **id** | **string**|  | |
| **updateCardRequest** | [**\Eloom\MercadoPagoApi\Model\UpdateCardRequest**](../Model/UpdateCardRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\Card**](../Model/Card.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

# Eloom\MercadoPagoApi\SettlementsReportApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createSettlementReport()**](SettlementsReportApi.md#createSettlementReport) | **POST** /v1/account/settlement_report | Create a settlements report |
| [**createSettlementReportConfig()**](SettlementsReportApi.md#createSettlementReportConfig) | **POST** /v1/account/settlement_report/config | Create settlements report configuration |
| [**disableSettlementReportSchedule()**](SettlementsReportApi.md#disableSettlementReportSchedule) | **DELETE** /v1/account/settlement_report/schedule | Disable automatic settlements report generation |
| [**downloadSettlementReport()**](SettlementsReportApi.md#downloadSettlementReport) | **GET** /v1/account/settlement_report/{file_name} | Download a settlements report file |
| [**enableSettlementReportSchedule()**](SettlementsReportApi.md#enableSettlementReportSchedule) | **POST** /v1/account/settlement_report/schedule | Enable automatic settlements report generation |
| [**getSettlementReport()**](SettlementsReportApi.md#getSettlementReport) | **GET** /v1/account/settlement_report | Get settlements report list |
| [**getSettlementReportConfig()**](SettlementsReportApi.md#getSettlementReportConfig) | **GET** /v1/account/settlement_report/config | Get settlements report configuration |
| [**getSettlementReportTask()**](SettlementsReportApi.md#getSettlementReportTask) | **GET** /v1/account/settlement_report/task/{task_id} | Get settlements report task status |
| [**listScheduledSettlementReports()**](SettlementsReportApi.md#listScheduledSettlementReports) | **GET** /v1/account/settlement_report/list | List scheduled settlements reports |
| [**searchSettlementReports()**](SettlementsReportApi.md#searchSettlementReports) | **GET** /v1/account/settlement_report/search | Search settlements reports |
| [**updateSettlementReportConfig()**](SettlementsReportApi.md#updateSettlementReportConfig) | **PUT** /v1/account/settlement_report/config | Update settlements report configuration |


## `createSettlementReport()`

```php
createSettlementReport($reportRequest): \Eloom\MercadoPagoApi\Model\ReportTask
```

Create a settlements report

Generates a one-time all-transactions report for the specified date range. Returns a task ID to poll for completion.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reportRequest = new \Eloom\MercadoPagoApi\Model\ReportRequest(); // \Eloom\MercadoPagoApi\Model\ReportRequest

try {
    $result = $apiInstance->createSettlementReport($reportRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->createSettlementReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **reportRequest** | [**\Eloom\MercadoPagoApi\Model\ReportRequest**](../Model/ReportRequest.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ReportTask**](../Model/ReportTask.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSettlementReportConfig()`

```php
createSettlementReportConfig($reportConfig): \Eloom\MercadoPagoApi\Model\ReportConfig
```

Create settlements report configuration

Creates the configuration for automatic all-transactions (settlements) report generation. Defines columns, schedule frequency, file format, and optional SFTP delivery.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reportConfig = new \Eloom\MercadoPagoApi\Model\ReportConfig(); // \Eloom\MercadoPagoApi\Model\ReportConfig

try {
    $result = $apiInstance->createSettlementReportConfig($reportConfig);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->createSettlementReportConfig: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **reportConfig** | [**\Eloom\MercadoPagoApi\Model\ReportConfig**](../Model/ReportConfig.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ReportConfig**](../Model/ReportConfig.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `disableSettlementReportSchedule()`

```php
disableSettlementReportSchedule()
```

Disable automatic settlements report generation

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $apiInstance->disableSettlementReportSchedule();
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->disableSettlementReportSchedule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `downloadSettlementReport()`

```php
downloadSettlementReport($fileName): \SplFileObject
```

Download a settlements report file

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$fileName = 'fileName_example'; // string

try {
    $result = $apiInstance->downloadSettlementReport($fileName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->downloadSettlementReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **fileName** | **string**|  | |

### Return type

**\SplFileObject**

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/csv`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableSettlementReportSchedule()`

```php
enableSettlementReportSchedule()
```

Enable automatic settlements report generation

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $apiInstance->enableSettlementReportSchedule();
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->enableSettlementReportSchedule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSettlementReport()`

```php
getSettlementReport(): \Eloom\MercadoPagoApi\Model\ReportListResult
```

Get settlements report list

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getSettlementReport();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->getSettlementReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Eloom\MercadoPagoApi\Model\ReportListResult**](../Model/ReportListResult.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSettlementReportConfig()`

```php
getSettlementReportConfig(): \Eloom\MercadoPagoApi\Model\ReportConfig
```

Get settlements report configuration

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getSettlementReportConfig();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->getSettlementReportConfig: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Eloom\MercadoPagoApi\Model\ReportConfig**](../Model/ReportConfig.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSettlementReportTask()`

```php
getSettlementReportTask($taskId): \Eloom\MercadoPagoApi\Model\ReportTask
```

Get settlements report task status

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$taskId = 'taskId_example'; // string

try {
    $result = $apiInstance->getSettlementReportTask($taskId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->getSettlementReportTask: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **taskId** | **string**|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ReportTask**](../Model/ReportTask.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listScheduledSettlementReports()`

```php
listScheduledSettlementReports(): \Eloom\MercadoPagoApi\Model\ReportListResult
```

List scheduled settlements reports

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listScheduledSettlementReports();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->listScheduledSettlementReports: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Eloom\MercadoPagoApi\Model\ReportListResult**](../Model/ReportListResult.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchSettlementReports()`

```php
searchSettlementReports($beginDate, $endDate): \Eloom\MercadoPagoApi\Model\ReportListResult
```

Search settlements reports

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$beginDate = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$endDate = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime

try {
    $result = $apiInstance->searchSettlementReports($beginDate, $endDate);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->searchSettlementReports: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **beginDate** | **\DateTime**|  | [optional] |
| **endDate** | **\DateTime**|  | [optional] |

### Return type

[**\Eloom\MercadoPagoApi\Model\ReportListResult**](../Model/ReportListResult.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSettlementReportConfig()`

```php
updateSettlementReportConfig($reportConfig): \Eloom\MercadoPagoApi\Model\ReportConfig
```

Update settlements report configuration

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\SettlementsReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reportConfig = new \Eloom\MercadoPagoApi\Model\ReportConfig(); // \Eloom\MercadoPagoApi\Model\ReportConfig

try {
    $result = $apiInstance->updateSettlementReportConfig($reportConfig);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SettlementsReportApi->updateSettlementReportConfig: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **reportConfig** | [**\Eloom\MercadoPagoApi\Model\ReportConfig**](../Model/ReportConfig.md)|  | |

### Return type

[**\Eloom\MercadoPagoApi\Model\ReportConfig**](../Model/ReportConfig.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

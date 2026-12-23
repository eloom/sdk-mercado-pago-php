# Eloom\MercadoPagoApi\ReleasesReportApi



All URIs are relative to https://api.mercadopago.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createReleaseReport()**](ReleasesReportApi.md#createReleaseReport) | **POST** /v1/account/release_report | Create a releases report |
| [**createReleaseReportConfig()**](ReleasesReportApi.md#createReleaseReportConfig) | **POST** /v1/account/release_report/config | Create releases report configuration |
| [**disableReleaseReportSchedule()**](ReleasesReportApi.md#disableReleaseReportSchedule) | **DELETE** /v1/account/release_report/schedule | Disable automatic releases report generation |
| [**downloadReleaseReport()**](ReleasesReportApi.md#downloadReleaseReport) | **GET** /v1/account/release_report/{file_name} | Download a releases report file |
| [**enableReleaseReportSchedule()**](ReleasesReportApi.md#enableReleaseReportSchedule) | **POST** /v1/account/release_report/schedule | Enable automatic releases report generation |
| [**getReleaseReport()**](ReleasesReportApi.md#getReleaseReport) | **GET** /v1/account/release_report | Get releases report list |
| [**getReleaseReportConfig()**](ReleasesReportApi.md#getReleaseReportConfig) | **GET** /v1/account/release_report/config | Get releases report configuration |
| [**getReleaseReportTask()**](ReleasesReportApi.md#getReleaseReportTask) | **GET** /v1/account/release_report/task/{task_id} | Get releases report task status |
| [**listScheduledReleaseReports()**](ReleasesReportApi.md#listScheduledReleaseReports) | **GET** /v1/account/release_report/list | List scheduled releases reports |
| [**searchReleaseReports()**](ReleasesReportApi.md#searchReleaseReports) | **GET** /v1/account/release_report/search | Search releases reports |
| [**updateReleaseReportConfig()**](ReleasesReportApi.md#updateReleaseReportConfig) | **PUT** /v1/account/release_report/config | Update releases report configuration |


## `createReleaseReport()`

```php
createReleaseReport($reportRequest): \Eloom\MercadoPagoApi\Model\ReportTask
```

Create a releases report

Generates a one-time releases report for the specified date range. Returns a task ID to poll for completion via the task endpoint.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reportRequest = new \Eloom\MercadoPagoApi\Model\ReportRequest(); // \Eloom\MercadoPagoApi\Model\ReportRequest

try {
    $result = $apiInstance->createReleaseReport($reportRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->createReleaseReport: ', $e->getMessage(), PHP_EOL;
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

## `createReleaseReportConfig()`

```php
createReleaseReportConfig($reportConfig): \Eloom\MercadoPagoApi\Model\ReportConfig
```

Create releases report configuration

Creates the configuration for automatic releases report generation. Defines columns, schedule frequency, file format, and optional SFTP delivery.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reportConfig = new \Eloom\MercadoPagoApi\Model\ReportConfig(); // \Eloom\MercadoPagoApi\Model\ReportConfig

try {
    $result = $apiInstance->createReleaseReportConfig($reportConfig);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->createReleaseReportConfig: ', $e->getMessage(), PHP_EOL;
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

## `disableReleaseReportSchedule()`

```php
disableReleaseReportSchedule()
```

Disable automatic releases report generation

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $apiInstance->disableReleaseReportSchedule();
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->disableReleaseReportSchedule: ', $e->getMessage(), PHP_EOL;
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

## `downloadReleaseReport()`

```php
downloadReleaseReport($fileName): \SplFileObject
```

Download a releases report file

Downloads the generated report CSV file by filename.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$fileName = releases_report_2024-01-01_2024-01-31.csv; // string

try {
    $result = $apiInstance->downloadReleaseReport($fileName);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->downloadReleaseReport: ', $e->getMessage(), PHP_EOL;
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

## `enableReleaseReportSchedule()`

```php
enableReleaseReportSchedule()
```

Enable automatic releases report generation

Enables scheduled report generation based on the configured frequency.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $apiInstance->enableReleaseReportSchedule();
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->enableReleaseReportSchedule: ', $e->getMessage(), PHP_EOL;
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
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getReleaseReport()`

```php
getReleaseReport(): \Eloom\MercadoPagoApi\Model\ReportListResult
```

Get releases report list

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getReleaseReport();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->getReleaseReport: ', $e->getMessage(), PHP_EOL;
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

## `getReleaseReportConfig()`

```php
getReleaseReportConfig(): \Eloom\MercadoPagoApi\Model\ReportConfig
```

Get releases report configuration

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getReleaseReportConfig();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->getReleaseReportConfig: ', $e->getMessage(), PHP_EOL;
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

## `getReleaseReportTask()`

```php
getReleaseReportTask($taskId): \Eloom\MercadoPagoApi\Model\ReportTask
```

Get releases report task status

Polls the status of a report generation task. Check until `status=done`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$taskId = 'taskId_example'; // string

try {
    $result = $apiInstance->getReleaseReportTask($taskId);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->getReleaseReportTask: ', $e->getMessage(), PHP_EOL;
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

## `listScheduledReleaseReports()`

```php
listScheduledReleaseReports(): \Eloom\MercadoPagoApi\Model\ReportListResult
```

List scheduled releases reports

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listScheduledReleaseReports();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->listScheduledReleaseReports: ', $e->getMessage(), PHP_EOL;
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

## `searchReleaseReports()`

```php
searchReleaseReports($beginDate, $endDate): \Eloom\MercadoPagoApi\Model\ReportListResult
```

Search releases reports

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$beginDate = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$endDate = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime

try {
    $result = $apiInstance->searchReleaseReports($beginDate, $endDate);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->searchReleaseReports: ', $e->getMessage(), PHP_EOL;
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

## `updateReleaseReportConfig()`

```php
updateReleaseReportConfig($reportConfig): \Eloom\MercadoPagoApi\Model\ReportConfig
```

Update releases report configuration

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\ReleasesReportApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reportConfig = new \Eloom\MercadoPagoApi\Model\ReportConfig(); // \Eloom\MercadoPagoApi\Model\ReportConfig

try {
    $result = $apiInstance->updateReleaseReportConfig($reportConfig);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ReleasesReportApi->updateReleaseReportConfig: ', $e->getMessage(), PHP_EOL;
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

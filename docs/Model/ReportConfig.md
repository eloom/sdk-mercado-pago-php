# ReportConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**columns** | [**\Eloom\MercadoPagoApi\Model\ReportConfigColumnsInner[]**](ReportConfigColumnsInner.md) | Columns to include in the report | [optional]
**fileNamePrefix** | **string** | Prefix for generated report filenames | [optional]
**frequency** | [**\Eloom\MercadoPagoApi\Model\ReportConfigFrequency**](ReportConfigFrequency.md) |  | [optional]
**sftpInfo** | [**\Eloom\MercadoPagoApi\Model\ReportConfigSftpInfo**](ReportConfigSftpInfo.md) |  | [optional]
**separator** | **string** | CSV column separator character | [optional] [default to ',']
**displayTimezone** | **string** | Timezone for date columns (IANA format) | [optional]
**notificationEmailList** | **string[]** | Email addresses to notify when report is ready | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

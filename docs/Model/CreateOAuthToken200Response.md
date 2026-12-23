# CreateOAuthToken200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accessToken** | **string** | Bearer access token for API calls | [optional]
**tokenType** | **string** |  | [optional]
**expiresIn** | **int** | Access token TTL in seconds | [optional]
**scope** | **string** |  | [optional]
**refreshToken** | **string** | Long-lived token to refresh access_token | [optional]
**userId** | **int** | MP user ID of the authorized user | [optional]
**publicKey** | **string** | Public key for client-side card tokenization | [optional]
**liveMode** | **bool** | true &#x3D; production token. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

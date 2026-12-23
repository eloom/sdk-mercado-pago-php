# CreateOAuthTokenRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clientId** | **string** | Your application&#39;s client ID |
**clientSecret** | **string** | Your application&#39;s client secret. Never expose in client-side code. Store in a secrets manager. |
**grantType** | **string** | OAuth 2.0 grant type |
**code** | **string** | Authorization code from the OAuth redirect (authorization_code flow) | [optional]
**redirectUri** | **string** | Must match the registered redirect URI exactly | [optional]
**codeVerifier** | **string** | PKCE code verifier (recommended for mobile/SPA) | [optional]
**refreshToken** | **string** | Refresh token for the refresh_token grant | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

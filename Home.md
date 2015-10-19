Welcome to the Bitcoin-OAuth2-providers wiki!

### Setup
1. `require ('\OAuth2\API.php');`

2. `$settings = new settings();`
3. `$invoke = new invoke();`

***

### Obtaining details for a provider
 `$details = $settings -> LoadDetails('Xapo');`

### Obtaining an authorization URL
`$auth_url = $invoke -> getAuthorizationUrl($details);`
>  returns code parameter for Xapo if successful

### Obtaining an access token
`$accesToken = $invoke -> getAccessToken($details, $_GET['code']);`
 > returns access token, refresh token and expirey time...

### Refreshing access token
 `$newAccesToken = $invoke -> refreshAccessToken($details, $refreshToken);`

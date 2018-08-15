# API Keys

In order to use the EstateSales.NET API, you'll need to create an API key within your EstateSales.NET account. Here are a few basics to know about the API Keys (also called Refresh Tokens).

* All API requests must set the host to: `https://www.estatesales.net`.
* All authenticated api requests must include the following header: `X_XSRF: X_XSRF`.
* API Keys may be generated in your EstateSales.NET Account: [https://www.EstateSales.NET/account/company/api-keys](https://www.EstateSales.NET/account/company/api-keys).
* API keys will last indefinitely until revoked by the owner (revoking a key is as simple as deleting it at the above page).
* API keys will not authenticate a user. Instead they must be exchanged for an access token. They can be used repeatedly.
* Access tokens will last 30 minutes, at which point the API key must be used again to obtain a new access token.

## Exchange *API Key* for *Access Token*:

#### Send HTTP POST request to this URL
```
https://www.estatesales.net/token
```

#### Headers Values
```
Content-Type: application/x-www-form-urlencoded
```

#### Body Values
```
grant_type=refresh_token
refresh_token={refreshTokenvalue}
```

#### Sample Response
```
{
    "access_token": "abcdefghi123456789",
    "token_type": "bearer",
    "expires_in": 1800
}
```
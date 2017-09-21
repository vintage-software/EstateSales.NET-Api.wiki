# API Keys
* All API requests must set the host to: `https://www.estatesales.net`.
* All authenticated api requests must include the following header: `X_XSRF: X_XSRF`.
* API Keys may be generated in your EstateSales.NET Account: [https://www.EstateSales.NET/account/org/api-keys](https://www.EstateSales.NET/account/org/api-keys).
* API keys (also called a Refresh Token) will last indefinitely until revoked by the owner (revoking a key is as simple as deleting it at the above page).
* Refresh tokens will not authenticate a user. Instead they must be exchanged for an access token. They can be used repeatedly.
* Access tokens will last 30 minutes, at which point the refresh token must be used again to obtain a new access token.

## Exchange *Refresh Token* for *Access Token*:

```
POST /token  
Host: https://www.estatesales.net  
Content-Type: application/x-www-form-urlencoded
```

```
grant_type=refresh_token&refresh_token={refreshToken}
```

#### Sample Response
```
{
    "access_token": "abcdefghi123456789",
    "token_type": "bearer",
    "expires_in": 1800
}
```
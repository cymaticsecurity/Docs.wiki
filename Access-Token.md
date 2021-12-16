# Generate Access Token

## Generate a client
Sign into the [Cymatic portal](https://app.cymatic.io). Under settings, look for **API** section and generate a client. You will be provided with a clientId and secret. **DO NOT** share these credentials and please store them somewhere secure. 


| Client |
| ------------------------| 
| key : `xxx-xxx-xxx`     | 
| Secret : `shhh-a-secret`| 
---------------------------

## Generate Basic token

Once you have a key and secret pair, we need to encode them to **base64** with a **:** between them. 

```bash
echo -n '${key}:${secret}' | base64
```
the output string is our `access_token`.

## Request 
```bash
curl -X POST \
    -H "Authorization: Basic ${access_token}" \
    -d 'grant_type=client_credentials' \
    "https://sso-auth.cymatic.io/auth/realms/cymatic/protocol/openid-connect/token"
```

## Respond

```json
{
    "access_token": "aaa.bbb.ccc",
    "expires_in": 1799,
    "refresh_expires_in": 0,
    "token_type": "Bearer",
    "not-before-policy": 0,
    "scope": "api"
}
```
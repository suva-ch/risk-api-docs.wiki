# Client Secrets

The client_secret required for API access is specific to the Suva customer and must be created individually on mySuva.

# Token Endpoint-URLs

Production https://api.suva.ch/kundenportal/token

Staging https://apitest.suva.ch/kundenportal/token

# Classical Access Token Retrieval

To obtain an access token using client credentials, send a HTTP `POST` request to the token endpoint:

## Request
```http
POST {TokenURL} HTTP/1.1
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=openid&client_id={ClientID}&client_secret={ClientSecret}
```
Expected key/value pairs:  
```
grant_type=client_credentials
scope=openid
client_id={ClientID}
client_secret={ClientSecret}
```
  
## Response
```json
{
    "access_token": "<token_value>",
    "token_type": "Bearer",
    "expires_in": 3600
}
```

# JWT-Based Access Token Retrieval

In a JWT-based authentication flow, a signed JWT assertion is used instead of a client secret:

## Request
```http
POST {TokenURL} HTTP/1.1
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=openid&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer&client_assertion={EncodedJWT}
```

Expected key/value pairs:  
```
grant_type=client_credentials
scope=openid
client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
client_assertion={EncodedJWT}
```
  
The EncodedJWT is the client signed JWT token:

```
{
  "iss": "apikey-xxx",
  "sub": "apikey-xxx",
  "jti": "7cfda3b8-f61d-42df-8be0-b2fdc2723d92",
  "aud": "https://intg.suva.ch/auth/realms/kundenportal",
  "iat": 1762348787,
  "exp": 1762349087
}
```

with
| key                 | value |
|-------------------------|-----------------------|
| iss               | ID of API-Key (provided by Suva) |
| sub               | same as iss |
| jti               | random UUID |
| aud               | JWT audience - see below |
| iat               | current epoch seconds |
| exp               | current epoch seconds + 300 (lifetime) |

aud for stage: https://intg.suva.ch/auth/realms/kundenportal
aud for production: https://www.suva.ch/auth/realms/kundenportal

The JWT is signed with the client secret using HS512 - see sample code: 
https://github.com/suva-ch/risk-api-demo-python/blob/78b9ea1ad175520c1c0e464eb16e6a5facb88225/demoWithStubs.py#L62

## Response
```json
{
    "access_token": "<token_value>",
    "token_type": "Bearer",
    "expires_in": 3600
}
```

# Comparison: JWT Token vs. Classical Access Token

| Feature                 | Classical Access Token | JWT-Based Access Token |
|-------------------------|-----------------------|------------------------|
| Security               | Relies on client secret | Uses signed JWT for stronger security |
| Expiration             | Typically short-lived  | Can be self-expiring (embedded expiration time) |
| Request Overhead       | Simple key-value pair | Requires JWT signing and encoding |
| Token Verification     | Server verifies each request | Can be verified without server request (if public key is available) |
| Use Case               | Standard OAuth 2.0 flows | Enhanced security scenarios and microservices |

JWT-based access tokens provide enhanced security by embedding claims and expiration details within the token itself, reducing the need for repeated verification requests to the authorization server.

# Sample Code

see https://github.com/suva-ch/risk-api-demo-python/blob/main/demoWithStubs.py
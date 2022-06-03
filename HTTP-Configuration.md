Finally! You really came here to use the @celastrina/http and/jwt add-on's. Now that you understand the basics of the @celastrina/core we can configure our HTTP and JWT add-on settings. First and foremost, let's get this application secure using Microsoft OpenID via AAD (or ADB2C) and JWT.

### JWT OpenID Authentication and Authorization

First, either set up your corporate Azure AD with users, or create and set up an Azure ADB2C, now lets get to the configuration. For now, I'll assume you know how to do this but I will add some tutorial references later.

To configure JWT, you'll need the following information from your App Registration:

* The Issuer string, typically: https://login.microsoftonline.com/<_tenant_id_>/v2.0
* The audience (aud), typically the App or Client ID GUID: 4159431a-1294-4b0d-9e24-be38b07839d1
* The OpenID Configuration URL, typically: https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration

Now that we have those bits, lets configure the JWT add-on:

```
{
  "configurations": [
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;JWT"},
      "issuers": [{"$object": {"contentType": "application/vnd.celastrinajs.attribute+json;OpenIDJwtIssuer"},
           "issuer": "https://login.microsoftonline.com/mock_tenant/v2.0",
           "audiences": ["4159431a-1294-4b0d-9e24-be38b07839d1"],
           "assignments": ["default_user"],
           "configURL": "https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration"}],
      "parameter": {"$object": {"contentType": "application/vnd.celastrinajs.attribute+json;HTTPParameter"},
                    "parameter":  "header"},
      "name": "authorization",
      "scheme": "Bearer",
      "removeScheme": true
    }
  ]
}
```

As we learned above, because JWT is its own add-on, we have to include a new Configuration object. JWT is bearer token based, this token cane be in many places, including the header, a query param, or in the body of a request that allows such. Typically it is in the header but Celastrina support any of the three. Lets walk through the configuration

#### JWT

| Name | Type | Description |
| :--- | :---: | :--- |
| issuers | Array<Object> | An array of Issuer Objects. |
| parameter | HTTPParameter | An instance of HTTPParameter defining where the bearer token is located. |
| name | string | The name of the attribute(s) containing the bearer token at the location. For Query or Headers parameters, this is just a string name. For a body parameter, this is a dot-notation of the JSON object in the body, "authorization.token |
| scheme | string | The scheme name of the token, Header example: Authorization: **_Bearer_** ==hfdghsdjgdsgh****... |
| removeScheme | boolean | Instructs the Issuer to remove the scheme or not before processing the token, example: **_Bearer_** ==hfdghsdjgdsgh****... becomes _==hfdghsdjgdsgh****..._ before processing the JWT. |

#### Issuer

| Name | Type | Description |
| :--- | :---: | :--- |
| issuer | string | The issuer URL. |
| audiences | Array<string> | An array of audiences for this Issuer, typically the App Registrations App/Client ID. At this time, the current version of JWT does the equivellent of a MatchAny, such that, as long as any one of the JWT token audiences matches any one of the Issuer's audiences then the Issue presumes the request request satisfies this issuer. |
| assignments | Array<string> | An array of roles to assign to the subject should it be verified with this issuer. |
| configURL | string | The URL to the OpenID configuration for this issuer. |

#### HTTPParameter 

| Name | Type | Description |
| :--- | :---: | :--- |
| parameter | string | Can be one of "header", "query", or "body". Typically it is "header". |


The JWT add-on will add a special Authenticator JwtAuthenticator. This authenticator does the following:

1. Parses and Decodes the JWT token from the specified HTTPParameter location.
2. Gets the issuer claim (iss) from the decoded token and attempts to find a matching Issuer from the configuration.
3. If no match is found, the request fails authentication and then follows normal AuthN/Z processing in @celastrina/core.
4. If a match is found, the audience claim (aud) is pulled from the token and compared against the audiences configured for the issuer.
5. If not audience matches a 401 is returned.
6. If an audience matches the signature is verified with OpenID using the Configuration URL specified.
7. If the signature does not verify a 401 is returned.
8. If the signature verifies, the assignments specified in the Issuer configuration are applied to the Subject and normal AuthZ processing in @celastrina/core continues.

The assignments attribute of the Issuer acts similarly to the RoleFactory, allowing you to add roles based on which Issuer/Audience the JWT token is generated from. This is especially useful in an Enterprise where you have both an AAD and an ADB2C, allowing your employees to have admin roles, and your customers application roles.

The JWT add=on also includes a special Subject called the JwtSubject that maps common claims in the token to the Subject attributes. It will also grab roles claims from the JWT token and apply roles to the Subject Roles so the AD roles assigned through AAD/ADB2C will be applied as well.

### Cookie-based Session

In the spirit of REST based Microservices that are Cloud Scale and Cloud Native, your functions should be atomic, stateless, and as async as possible. To help facilitate the "stateless" requirement most modern applications rely on frameworks who store information in Session storage and/or cookies. Celastrina fully supports the concept of a server-side-only session in an encrypted cookie. I can't emphasize enough that this is a server-side-only session, as decrypting it on the client would defeat the purpose of encrypting it in the first place. ;) This is especially useful in long-running transactions where some state must be kept between requests and there is low trust in the client environment. The current version of Celastrina only supports AES encrypted session cookies but future versions will support non-encrypted as well.

To use Session cookies, we must configure the HTTP add-on:

#### AES Encrypted Session Cookie

```
{
  "configurations": [
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;HTTP"},
      "session": {
        "manager": {"$object": {"contentType": "application/vnd.celastrinajs.attribute+json;AESSessionManager"},
                      "parameter": "cookie",
                      "name":  "celastrinajs_session",
                      "options": {
                        "iv": "1234567890123456",
                        "key": "c2f9dab0ceae47d99c7bf4537fbb0c3a"
                      },
                      "createNew":  true
        }
      }
    },
  ]
}
```

#### AESSessionManager

| Name | Type | Description |
| :--- | :---: | :--- |
| parameter | string | Can only be "cookie" in this version. Standard HTTPParameter support is coming soon. |
| name | string | The cookie name to use. Follows W3 conventions for cookie names in the header. |
| createNew | boolean | If set to true, the SessionManager will create a new cookie if it cant find one. |
| options | Object | EncryptionOptions Object |

#### EncryptionOptions 

| Name | Type | Description |
| :--- | :---: | :--- |
| iv | string | Initialization Vector (IV) for the AES Key |
| key | string | The encryption key to use to decrypt/encrypt the session cookie. |

The AESSessionManager uses 256 bit AES encryption so the IV and Key are limited to those specifications within NodeJS Crypto libraries for 256 AES. While this feature is GA, it needs some improvement and is on slated for refactoring in later version. Please not in the example the IV and Key are in plain text. Obviously you would want to secure these values in keyvualt, likely replaceing the whole options object, or placing the AESSessionManager configuration in Vault entirely:

```
{
  "configurations": [
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;HTTP"},
      "session": {
        "manager": {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Property#",
                       "contentType": "application/vnd.celastrinajs.attribute+json;Property+AESSessionManager", 
                       "expand": true},
            "key": "config_encrypted_session_manager",
            "type": "object"}
        }
      }
    },
  ]
}
```

### Session Based Roles

Celastrina also provides a SessionRoleFactory that allows for additional Roles to be stored in session, including Encrypted sessions as defined above. As a security-conscious engineer, I like to expose as little as possible about the security in my application to the client. Encrypting roles in a session based cookie as apposed to in JWT is my personal preference. While enticing, JWT is not encrypted, only encoded then signed. Any claims are visible to the end user. While I get that JWT shouldn't be exchanged over anything other then HTTPS, and local session storage in browsers is the most secure its ever been, I am still irked about raw application role values being in JWT. I prefer to indicate in business process what "Actor(s)" the logged in user is playing without exposing the detailed role information like the technical role name. This can be jammed in the encrypted cookie where it can't be seen.

There are many cases where your bad actor is a legitimate end-user of your application, and while everything is transferred securely, seeing your JWT token, cookies, and local session storage are straight forward in any modern browser. I hope I've made my case to use an encrypted Session cookies and place application roles within them, if not, that's okay, just dont use this feature. If so, you can configure Session roles using the role factory in the Core configuration:

```
{
  "configurations": [
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;Core"},
        "roleFactory": 
            {"$object": 
               {"contentType": "application/vnd.celastrinajs.attribute+json;SessionRoleFactory"}}
      }
  ]
}
```

Obviously, you will also need to have the AESSessionManager configured in the HTTP add-on as well for this to work. From then on, placing your roles in the Session attribute named "roles" and an array of strings will instruct the HTTP add-on to load roles from Session into the Subject Roles prior to AuthN/Z.

### Putting it all Together

```
{
  "configurations": [
    {
      "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core#",
                  "contentType": "application/vnd.celastrinajs.config+json;Core"},
      "properties": {
        "cache": {
          "ttl": 5,
          "unit": "minutes"
        }
      },
      "resources": {
        "identity": {
          "mappings": [
            {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/PrincipalMapping#",
                         "contentType": "application/vnd.celastrinajs.attribute+json;PrincipalMapping"},
              "principal": "3d548bb0-bec7-48bc-a1c7-394aab27b8f8",
              "resource": "https://vault.azure.net"]
        }
      },
      "authentication": {
        "optimistic": true,
        "permissions": [
          {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Permission#",
                       "contentType": "application/vnd.celastrinajs.attribute+json;Permission"},
            "action": "put",
            "roles": [
              "administrator"
            ],
            "match": {"type": "MatchAny"}},
          {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Permission#",
                       "contentType": "application/vnd.celastrinajs.attribute+json;Permission"},
            "action": "post",
            "roles": [
              "accountant"
            ],
            "match": {"type": "MatchAny"}}]
      }
    },
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;HTTP"},
      "session": {
        "manager": {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Property#",
                       "contentType": "application/vnd.celastrinajs.attribute+json;Property+AESSessionManager", 
                       "expand": true},
            "key": "config_encrypted_session_manager",
            "type": "object"}
        }
      }
    },
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;JWT"},
      "issuers": [
          {"$object": {"contentType": "application/vnd.celastrinajs.attribute+json;OpenIDJwtIssuer"},
           "issuer": "https://login.microsoftonline.com/mock_tenant/v2.0",
           "audiences": ["4159431a-1294-4b0d-9e24-be38b07839d1"],
           "assignments": ["default_user"],
           "configURL": "https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration"}
      ],
      "parameter": {"$object": {"contentType": "application/vnd.celastrinajs.attribute+json;HTTPParameter"},
                    "parameter":  "header"},
      "name": "authorization",
      "scheme": "Bearer",
      "removeScheme": true
    }
  ]
}
```

# Next
[HTTP Function Add-On](https://github.com/celastrina/http-json/wiki/HTTP-Function-Add-On)
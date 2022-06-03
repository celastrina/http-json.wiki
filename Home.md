# celastrina

Celastrina is a JavaScript framework for simplifying server-less compute in Microsoft Azure Functions. Celastrina 
attempts to simplify the configuration and connectivity of common PaaS services in the Azure Platform with a special 
emphasis on security.

Celastrina is flexible enough to support small open-source efforts and can easily scale up to large enterprise 
deployments. Celastrina is committed to maintaining compatibility with JavaScript libraries released by Microsoft and 
will continue to adapt and grow with the Microsoft Azure eco-system.

## Quick Start

Creating your first JSON Based HTTP Function:

```
const {LOG_LEVEL, CelastrinaError, Configuration} = require(“@celastrina/core”);
const {HTTPAddOn, JSONHTTPContext, JSONHTTPFunction} = require(“@celastrina/http”);

class MyFirstFunction extends JSONHTTPFunction {
    constructor(config) {
        super(config);
    } 

    async _get(context) {
        context.log(“Welcome to Celastrina!”, LOG_LEVEL.INFO, “MyFirstFunction._get(context)”);
        context.send({name: “sample”, message: "This is a test."}); // Return whatever object you’d like
    }
}
 
const _config = new Configuration(“MyFirstFunction”);
const _httpconfig = new HTTPAddOn();
 
_config.setAuthorizationOptimistic(true); // Allow anon access, Celastrina defaults to pessimistic AuthN/AuthZ
_config.addOn(_httpconfig);
module.exports = new MyFirstFunction (_config);
```

You will need to make a few updates to your function.json. You’ll need to add an “entryPoint” attribute with the value “execute” and insure your in/out bindings are named “req” and “res” respectively.

```
{
    “entryPoint”: “execute”,
    “bindings”: [
        {
            “authLevel”: “function”,
            “type”: “httpTrigger”,
            “direction”: “in”,
            “name”: “req”,
            “methods”: [ “get”]
        },
        {
            “type”: “http”,
            “direction”: “out”,
            “name”: “res”
        }
    ]
}
```

## Celastrina Lifecycle

Celastrina overrides the default behavior of a NodeJS Function and wraps it in the execurte() method. Celastrina was designed to be a load-once, running many framework where bootstrapping the frameworks only occurs during a cold-start of the Azure Function. From there are configuration is cached, properties can be cached, and the function at that point is stateless as intended, processing requests with high performance. Keep in mind, an Azure Function App may fork addition processes to accommodate load, when this happens, a new instance of Celastrina will be bootstrapped and cached, processing requests until it is auto-scaled down. This is completely normal behavior so not unusual to see multiple bootstrap messages in the logs when your functions are under heavy load.

Once the execute method is invoked the following lifecycle takes place:

1. **initialize**: This initializes the Azure Context objects that were passed in to execute. Here a bootstrap lifecycle will be executed if this is the first time this Process is receiving a request. Bootstrapping will load configuration and prepare all the various managers and add-ons for use, then cache those configurations. Additionally, an implementer can override this method to do any initialization tasks.
2. **authenticate**: The Sentry attempts to AuthN the request via the Authenticator Chain.
3. **authorize**: The Sentry attempts to AuthZ the request using the Authorizor Chain.
4. **validate**: This is a where the implementer of a function can override this method and perform all payload validation prior to processing the request.
5. **load**: This is a where the implementer of a function can override this method and perform all data store lookups prior to processing the request. This is a great place to get objects from CosmosDB or Postgres.
6. **process**: This is where the implementer of a function should put your business process logic.
7. **save**: This is a where the implementer of a function can override this method and perform all data store commits after processing the request.
8. **terminate**: Opposite of initialize, this is a where the implementer of a function can override this method and perform any teardown.

There is a special lifecycle that can happen anywhere during the cycles above:

* exception: This is a where the implementer of a function can override this method and perform any exception business logic. If this happens before terminate, then the terminate lifecycle will run immediately after this. Any other unhandled or otherwise fatal exceptions are caught by Celastrina, logged, and then reported to the called as a 500.

Example:

```
class MyFirstFunction extends JSONHTTPFunction {
    constructor(config) {
        super(config);
    } 

    async initialize(context) {
        // load up my third party modules.
        super.initialize(context);
    }

    async load(context) {
        // Read some stuff from a data store and put it into context.
        super.load(context);
    }

    async save(context) {
        // Commit changed stuff to data store.
        super.save(context);
    }

    async _get(context) {
        // send back the requested document from the context.
    }

    async _post(context) {
        // Create a new document and place in context.
    }

    async _put(context) {
        // Update document in context.
    }

    async terminate(context) {
        // Tear-down my third party modules.
        super.terminate(context);
    }

    async exception(context) {
        // Process any exceptions, or don't, remove to perform default behavior.
        super.exception(context);
    }
}
```

While add-ons have access to the lifecycle methods through a different mechanism in the latest version, not all add-ons have adopted the approach, or perform actions that prevent the usage of the add-on lifecycle. It is best to call the sup operation before or after your code to ensure the proper lifecycle actions take place across all lifecycle methods.

JavaScript Events were considered for lifecycle operations however it was imperative that each lifecycle complete before the next one starts, this is while lifecycle methods were used instead of async event handlers.

### Dreaded content.done();
Unlike an Azure Function, Celastrina will call context.done when all lifecycles have completed, so there is no need to call context.done.

## General Configuration

Celastrina comes out-of-the-box with the ability to be configured at run-time via a common configuration JSON file. This 
configuration can be placed directly into your function configuration, or remotely managed via Azure App Configuration.

The root of the configuration is straight forward:

```
{
  "configurations": []
}
```

Core to Celastrina are the concepts of add-ons. Each add-on optionally has its own configuration object. To maintain configuration stability Celastrina uses name-spaced configurations. Name spacing follows a pattern similar to JSON schema, where each configuration object has a meta attribute named "$object", in it, is a string attribute called "contentType". These content types follow the W3 content-type header convention for vendor specific JSON, in the example of the HTTP add-on this would be:

* application/vnd.celastrinajs.config+json;Core
* application/vnd.celastrinajs.config+json;HTTP

Example:

```
{
  "configurations": [
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;Core"}
    },
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;HTTP"}
    }
  ]
}
```

All add-ons are derived from @celastrina/core and any application may use more then one add-on. The core handles common features across any Azure Function including property management, permissions, resource authorizations, function/add-on life-cycle, and logging, typically making "application/vnd.celastrinajs.config+json;Core" part of any Celastrina configuration. 

A typical unsecured HTTPS JSON based function might include the core, http, and captcha add-ons, making the configuration JSON look something like:

```
{
  "configurations": [
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;Core"}
    },
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;HTTP"}
    },
    {
      "$object": {"contentType": "application/vnd.celastrinajs.config+json;CAPTCHA"}
    }
  ]
}
```

with each add-ons configuration in their respective Configuration object. Because the core is essential to any Celastrina implementation, and the HTTP add-on is the most commonly used, this Wiki will cover both the Core and HTTP configurations. You may also get a better understanding of the core in the  repository wiki at [@celatrina/core](https://www.npmjs.com/package/@celastrina/core).



## HTTP Configuration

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

Celastrina also provides a SessionRoleFactory that allows for additional Roles to be stored in session, including Encrypted sessions as defined above. As a security-conscious engineer, I like to expose as little as possible about the security in my application to the client. Encrypting roles in a session based cookie as apposed to in JWT is my personal preference. While enticing, JWT is not encrypted, only encoded then signed. Any claims are visible to the end user. While I get that JWT should be exchanged over anything other then HTTPS, and local session storage in browsers is the most secure its ever been, I am still irked about raw application role values being in JWT. I prefer to indicate in business process what "Actor(s)" the logged in user is playing without exposing the detailed role information like the technical role name. This can be jammed in the encrypted cookie where it can't be seen.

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

## HTTP Add-on Lifecycle

The HTTP add-on overrides the process(context) lifecycle above. There it inspects the HTTP method of the request and automatically invokes an async function named after the HTTP method. So, a GET would invoke a method named "async _get(context)", POST, "async _post(context)", and so on. You can also override a catch-all function named "async unhandledRequestMethod(context)" to catch and requests that were configured by your Function App but not implemented in your code. Examples:

```
class MyFirstFunction extends JSONHTTPFunction {
    constructor(config) {
        super(config);
    } 

    async _get(context) {
        //
    }
    
    async _put(context) {
        //
    }

    async _post(context) {
        //
    }

    async unhandledRequestMethod(context) {
        // this is an unusual case but covers you if you added an allowed HTTP method to your
        // function.json but did not implement a method function in your object.
    }
}
```

## HTTP Function

There are two types of HTTP function available with the HTTP add-on. The JSONHTTPFunction and, of course, the HTTPFunction. When using raw HTML, use the HTTPFunction, if using JSON use JSONHTTPFunction. These functions use content-type aware Context object such that JSONHTTPFunction and HTTPFunction will use application/json and text/plain content-types respectively without intervention from the implementor. While not improbable, in today's day-and-age we are still heavily focused on XHR JSON, so this documentation will only focus on using JSONHTTPFunction. To use JSON, simple foolow the quick-start or do the following:

```
const {LOG_LEVEL, CelastrinaError, Configuration} = require(“@celastrina/core”);
const {HTTPAddOn, JSONHTTPContext, JSONHTTPFunction} = require(“@celastrina/http”);

class MyFirstFunction extends JSONHTTPFunction {
    constructor(config) {
        super(config);
    } 

    async _get(context) {
        context.log(“Welcome to Celastrina!”, LOG_LEVEL.INFO, “MyFirstFunction._get(context)”);
        context.send({name: “sample”, message: "this is a test." }); // Return whatever object you’d like
    }
}
 
const _config = new Configuration(“MyFirstFunction”, "MyFirstFunction_Config");
const _httpconfig = new HTTPAddOn();
 
_config.addOn(_httpconfig);
module.exports = new MyFirstFunction (_config);
```

If you've followed all the documentation above, you'll have a function that responds to an HTTP GET method with 200 OK:

```
{
    name: “sample”, 
    message: "this is a test."
}
```

### Header Parameters

To get a Request Header in a method function:

```
async _get(context) {
    let _value = await context.getRequestHeader("x-header-name");
    
    // you can also use a default value.

    _value = await context.getRequestHeader("x-header-name", "my_default_value");
}
```

To set a response header in a method function:

```
async _get(context) {
    let _value = await context.setResponseHeader("x-header-name", "my_header_value");
}
```

### Query Parameters

To get a query parameter in a method function:

```
async _get(context) {
    let _value = await context.getQuery("some_query_param");
    
    // you can also use a default value.

    _value = await context.getQuery("some_query_param", "my_default_value");
}
```

### Session Parameters

To get a session parameter in a method function:

```
async _get(context) {
    let _value = await context.session.getProperty("my-session-property");
    
    // you can also use a default value.

    _value = await context.session.getProperty("my-session-property", "my_default_value");
}
```

To set a session parameter in a method function:

```
async _get(context) {
    await context.session.setProperty("my-session-property", "my_session_value");
}
```

### Cookie Parameters

To get a cookie parameter in a method function:

```
async _get(context) {
    let _value = context.cookies["my-cookie-property"];
}
```

To set a cookie parameter in a method function:

```
async _get(context) {
    context.cookies.["my-cookie-property"] = "my_session_value";
}
```

The return type for all cookies is a Cookie Object.

### Input and Output Bindings

You can get/set Azure Function App binding via the context as well.

```
async _get(context) {
    let _value = await context.getBinding("my-binding");

    // you can also use a default value.

    _value = await context.getBinding("my-binding", "my_default_value");
}
```

To set a binding in a method function:

```
async _get(context) {
    await context.setBinding("my-cookie-property", "my_session_value");
}
```

### URI Bindings

To get a URI bindings in a method function:

```
async _get(context) {
    let _value = await context.getURIBinding("id");

    // you can also use a default value.

    _value = await context.getURIBinding("id", "my_default_value");
}
```

### Helper methods for sending responses

There are plenty of helper methods for sending responses to the caller:

```

    // Send a Validation Error with a 400 response code.
    context.sendValidationError(CelastrinaValidationError.newValidationError(...));

    // Send a redirect to the caller.
    context.sendRedirect("https://www.microsoft.com");

    // Send a 500 server error to the caller
    context.sendServerError(CelastrinaError.newError(...));

    // Send a 401 Not Authorized error.
    context.sendNotAuthorizedError(CelastrinaError.newError(...));

    // Send a 403 Forbidden.
    context.sendForbiddenError(CelastrinaError.newError(...));
    
    // and obviously, send a valid response.
    context.send({some: "value"});
```

## Other Helpful Context Functions
```
// Get the HTTP method
context.method;

// Get origin URL
context.url;

// Get the Azure Function App request object
context.request;

// Get the raw request.
context.raw;
```



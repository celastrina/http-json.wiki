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

Celastrina takes overrides the default behavior of a NodeJS Function and wraps it in the execurte() method. Celastrina was designed to be a load-once, running many framework where bootstrapping the frameworks only occurs during a cold-start of the Azure Function. From there are configuration is cached, properties can be cached, and the function at that point is stateless as intended, processing requests with high performance. Keep in mind, an Azure Function App may fork addition processes to accommodate load, when this happens, a new instance of Celastrina will be bootstrapped and cached, processing requests until it is auto-scaled down. This is completely normal behavior so not unusual to see multiple bootstrap messages in the logs when your functions are under heavy load.

Once the execute method is invoked the following lifecycle takes place:

1. **initialize**: This initializes the Azure Context objects that were passed in to execute. Here a bootstrap lifecycle will be executed if this is the first time this Process is receiving a request. Bootstrapping will load configuration and prepare all the various managers and add-ons for use, then cache those configurations. Additionally, an implementor can override this method to do any initialization tasks.
2. **authenticate**: The Sentry attempts to AuthN the request via the Authenticator Chain.
3. **authorize**: The Sentry attempts to AuthZ the request using the Authorizor Chain.
4. **validate**: This is a where the implementer of a function can override this method and perform all payload validation prior to processing the request.
5. **load**: This is a where the implementer of a function can override this method and perform all data store lookups prior to processing the request. This is a greate place to get objects from CosmosDB or Postgres.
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

## Core Configuration

### Configuring Properties

Celastrina gets application properties from many sources, including local App Service Configurations, Azure App Config, and Azure Key Vault. Celastrina can follow Key Vault references in App Service Configuration OR Azure App Configuration. Celastrina can also cache property values for a predetermined amount of time, allowing for increased performance at application runtime. These are all controlled by the PropertyManager.

The PropertyManager will attempt to resolve properties is the following manner depending on its underlying type:

#### AppSettingsPropertyManager

1. Check cache, if valid hit return from cache.
2. If invalid hit, check local App Settings.
3. If Vault Reference and vault enabled, follow reference and get from vault.
4. Cache using default or cache override rules.

#### AppConfigPropertyManager

1. Check cache, if valid hit return from cache.
2. If invalid hit, check App Configuration.
3. If vault reference
3. If Vault Reference and vault enabled, follow reference and get from vault.
4. Cache using default or cache override rules.
5. If not found, GOTO step 2 of [AppSettingsPropertyManager](https://github.com/celastrina/http-json/wiki#appsettingspropertymanager).

Celastrina will use the AppSettingsPropertyManager by default. To use the AppConfigPropertyManager either explicitly set the PropertyManager in code to the AppConfigPropertyManager:

```
const _config = new Configuration(“MyFirstFunction”);
_config.setPropertyManager(new AppConfigPropertyManager("store_name"));
```

Or create an App Setting in your Function App named "celastrinajs.core.property.appconfig.config" with the following JSON configuration:

```
{
    "store": "<store name>", 
    "label": "<label name>", 
    "useVault": <true or false>
}
```

Example:

```
{
    "store": "demo-celastrinajs-com", 
    "label": "development", 
    "useVault": true
}
```

| Name | Type | Description |
| :--- | :---: | :--- |
| store | String | The configuration store name of the App Configuration.|
| label | String | The label name of the configuration item. The default value is 'development'.|
| useVault | boolean | Tell the PropertyManager in Celastrina to follow references to Key Vault in App Configuration.|

For App Configuration and/or Key Vault to work, you must use either a System or User Managed Identity on this function and configure the apprpriate RBAC access in App Configuration and/or Access Policies in Key Vault.

#### Configuring Property Cache

The Core configuration has a section for configuring property cache under the "properties" attribute. Here you can control the global cache configuration and override individual properties cache.

#### Properties

| Name | Type | Description |
| :--- | :---: | :--- |
| cache | Object | An Object of type [Cache](https://github.com/celastrina/http-json/wiki#Cache) |

#### Cache

| Name | Type | Description |
| :--- | :---: | :--- |
| ttl | number | The numeric expression of the unit of time all properties will be cached unless overridden. |
| unit | string | The time unit, default is "minutes" |
| controls| string | Optional Array of [CacheControl](https://github.com/celastrina/http-json/wiki#CacheProperty) objects |

NOTE: The ttl and unit attributes must be within the limits of the [momentjs](https://momentjs.com/) specification.

#### CacheProperty

| Name | Type | Description |
| :--- | :---: | :--- |
| key | string | The key of the property to override. |
| ttl | number | Optional numeric expression of the unit of time all properties will be cached unless overridden. Required if not using noCache.|
| unit | string | The time unit, default is "minutes". Required if using ttl |
| noCache | boolean | Optional indicator to never cache this property and always go to the origin. Required if not using ttl OR noExpire. Value should always be **true**, otherwise omit the attribute. |
| noExpire | boolean | Optional indicator to never let the cache value for this attribute expire. Value should always be **true**, otherwise omit the attribute. |

NOTE: The ttl and unit attributes must be within the limits of the [momentjs](https://momentjs.com/) specification.

Example:

```
{
  "configurations": [
    {
      "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core#",
                  "contentType": "application/vnd.celastrinajs.config+json;Core"},
      "properties": {
        "cache": {
          "ttl": 5,
          "unit": "minutes",
          "controls": [
            {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/CacheProperty#",
                         "contentType": "application/vnd.celastrinajs.attribute+json;CacheProperty"},
              "key": "property-key-one",
              "ttl": 2,
              "unit": "minutes"},
            {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/CacheProperty#",
                         "contentType": "application/vnd.celastrinajs.attribute+json;CacheProperty"},
              "key": "property-key-two",
              "noCache": true},
            {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/CacheProperty#",
                         "contentType": "application/vnd.celastrinajs.attribute+json;CacheProperty"},
              "key": "property-key-three",
              "noExpire": true}]
        }
     }
  ]
}
```

#### Access Properties in Code

Once set up, you can access properties asynchronously from your App Settings or App Configuration in a Celastrina function using the context:

```
// Using the context helper
context.getProperty("property_key", "default_value_to_return");

// Using property manager
context.properties.getProperty("property_key", "default_value_to_return");
``` 

You can also attempt to coerce string properties into stronger atomic types:

```
// coerce to a number
context.properties.getNumber("property_key", 1024);
```

Additionally, you can also parse JSON by accessing properties as an Object:

```
// coerce to an Object
context.properties.getObject("property_key", null);
```

#### PropertyManager
| Function Name | Arguments | Return Type | Description |
| :--- | :--- | :---: | :--- |
| getProperty | {string} key | Promise<null &#124; string> | Returns a string value of the property. |
| | {null &#124; string} defaultValue=null | | |
| getRegExp | {string} key | Promise<null &#124; RegExp> | Returns a JavaScript RegExp object with the config string as the espression. |
| | {null &#124; string &#124; RegExp} defaultValue=null | | |
| getBoolean | {string} key | Promise<null &#124; boolean> | Returns a boolean based on the value of the string. If "true", returns true, otherwise false. Uses the rules from the default boolean constructor Boolean(""). |
| | {null &#124; boolean} defaultValue=false | | |
| getNumber | {string} key | Promise<null &#124; number> | Returns a number based on the value of the string. Uses the rules from the default number constructor Number(""). |
| | {null &#124; number} defaultValue=Number.NaN| | |
| getDate | {string} key | Promise<null &#124; Date> | Returns a JavaScript Date based on the value of the string. Uses the rules from the default date constructor Date(""). |
| | {null &#124; Date} defaultValue=new Date()| | |
| getObject | {string} key | Promise<Object> | Returns an Object based on the value of the string. Uses the rules from JSON.parse(""). |
| | {Object} defaultValue=null| | |

### Configuring Resources Authorizations

Resource Authorizations define how Celastrina functions will access other PaaS resources within Azure. The most common are System Managed, or User Managed Identities and are key to providing secure access across your application ecosystem. Celastrina also supports using Application Registrations with client secrets. IMHO, App Registrations should be limited for a few reasons:

* Its difficult to manage client secrets, whom should be using what secret, and when those secrets expire.
* Its represents a single identity that if compromised impacts ALL features of you application.
* Violated least-privileged access. Granting RBAC rights to an app registration elevated ALL users of the App Registration to the highest security level assigned, possibly allowing some features access to information or capabilities they shouldn't have.

Using System or User Managed Identities provides the most granular access to privileges and reduces your security footprint, ultimately strengthening your security posture.

#### System Managed Identities

Outside of both configuring your Function App to use System Managed Identities, and granting access to PaaS services, using System Managed identities is pretty straightforward, requiring no further configuration to Celastrina. To get an access token for a resource from a System Managed Identity simply use the ResourceManager from the context of your Celastrina function.

```
// Get a JWT access token for Microsoft Graph.
// Using the context helper.
let _jwt = await context.getAuthorizationToken("https://graph.windows.net/"); // Managed Identity.

// OR from the ResourceManager
let _jwt = await context.authorizations.getToken("https://graph.windows.net/"); // Managed Identity.

// Or through a ResourceAuthorization in the ResourceManager
let _auth = await context.authorizations.getResource(); // Defaults to System Managed Identity.
let _jwt = await _auth.getToken("https://graph.windows.net/");
```

#### User Managed Identities

You must first create a Managed Identity in Azure, then configure your Function App to use a User Managed Identity. You can configure multiple User Managed Identities for a Function App and configure Celastrina which Identity to use with which set of resources.

There are two ways to configure a User Managed Identity, programatically, or through the Configuration. First programmatically:

```
const _config = new Configuration(“MyFirstFunction”);

// Sync, can use await with getResource if in a Promise
let _rma = _config.resources.getResourceSync(); // ude default, Managed Identity
_rma.addResourceMapping("3d548bb0-bec7-48bc-a1c7-394aab27b8f8", "https://graph.windows.net/");

```

The above code instructs the Celastrina Resource Manager to allow the User Managed Identity with ID "3d548bb0-bec7-48bc-a1c7-394aab27b8f8" to use access tokens for the Microsoft Graph resource "https://graph.windows.net/". As stated before, the Managed Identity MUST be granted access via RBAC or Policy before tokens can be generated. To use the configuration:

```
{
  "configurations": [
    {
      "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core#",
                  "contentType": "application/vnd.celastrinajs.config+json;Core"},
      "resources": {
        "identity": {
          "mappings": [
            {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/PrincipalMapping#",
                         "contentType": "application/vnd.celastrinajs.attribute+json;PrincipalMapping"},
              "principal": "3d548bb0-bec7-48bc-a1c7-394aab27b8f8",
              "resource": "https://graph.windows.net/"}
           ]
        }
      }
  ]
}
```

Additionally, you may use a property reference to store the mapping in App Configuration, Key Vault, or App Settings, outside the Configuration:

```
{
  "configurations": [
    {
      "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core#",
                  "contentType": "application/vnd.celastrinajs.config+json;Core"},
      "resources": {
        "identity": {
          "mappings": [
            {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Property#",
                         "contentType": "application/vnd.celastrinajs.attribute+json;Property+PrincipalMapping"},
             "key": "config_principal_mapping",
             "type": "object"}
           ]
        }
      }
  ]
}
```

You will then add to either your App Settings or App Configuration (whichever one you used) the follow JSON named "config_principal_mapping":

```
{
    "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/PrincipalMapping#",
                "contentType": "application/vnd.celastrinajs.attribute+json;PrincipalMapping"},
    "principal": "3d548bb0-bec7-48bc-a1c7-394aab27b8f8",
    "resource": "https://graph.windows.net/"
}
```

Finally, you may replace the entire mappings array:

```
{
  "configurations": [
    {
      "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core#",
                  "contentType": "application/vnd.celastrinajs.config+json;Core"},
      "resources": {
        "identity": {
          "mappings": [
            {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Property#",
                         "contentType": "application/vnd.celastrinajs.attribute+json;Property+[PrincipalMapping]",
                         "expand": true},
             "key": "config_principal_mappings",
             "type": "object"}]
        }
      }
  ]
}
```

Note new content type of "application/vnd.celastrinajs.attribute+json;Property+", followed by the normal PrincipalMapping contentType. This tells the PropertyManager to load another property whose content type is "application/vnd.celastrinajs.attribute+json;PrincipalMapping". Additionally, not the square brackets around the target contentType "[PrincipalMapping]". This indicates an array. There is also a special directive in the meta-data called "expand" set to true. This effectively merges the array from the property reference with the mapping array that is there. Without this directive, the mappings array would be replaced with the new array, not merged. This allows you to merge multiple arrays in multiple properties into one array. Now, as above, you will then add to either your App Settings or App Configuration (whichever one you used) the follow JSON array named "config_principal_mappings":

```
[
    {
        "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/PrincipalMapping#",
                    "contentType": "application/vnd.celastrinajs.attribute+json;PrincipalMapping"},
        "principal": "3d548bb0-bec7-48bc-a1c7-394aab27b8f8",
        "resource": "https://graph.windows.net/"
    },
    {
        "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/PrincipalMapping#",
                    "contentType": "application/vnd.celastrinajs.attribute+json;PrincipalMapping"},
        "principal": "3d548bb0-bec7-48bc-a1c7-394aab27b8f8",
        "resource": "https://vault.azure.net"
    }
]
```

The current version of Celastrina only supports one user managed identity per resource. So configuring two or more User Managed Identities for a single resource like "https://graph.windows.net/" will result in only the last identity being allowed to request access tokens for Microsoft Graph. This limitation is deliberate as the access rights in Azure are extremely granular; it would be almost impossible for the ResourceManager to know if you want to a *.Read vs. *.Write against Microsoft Graph, or CosmosDB, etc... In cases where you might have READ ONLY and separate WRITE ONLY identities for a resource, seperate Function Apps with separate configurations would be required. This makes sense as a developer would have access to either if only using a single Function App and would be at their discretion as to use one privileged identity over the other appropriately, possibly lowering your security posture.

The reason why User Managed Identity Resource mapping are assigned to the same default ResourceAuthorization as the System Managed Identity is because Function Apps handle them the exact same way, using the local identity asserter. The only difference is a addition query parameter of the principal when using User Managed Identities.

#### App Registration Identities

In addition to System and User Managed Identities, Celastrina also supports App Registrations through OpenID connect. First, you must create an Azure App Registration for your application. Similar to User Managed Identities, you can configure App Registration Resource Authorizations either programatically, or through configuration. Programatically:

```
const _config = new Configuration(“MyFirstFunction”);
_config.resources.addResourceSync(new AppRegistrationResource("4e8998ea-960e-4b41-9cd5-a958f0b1a0f6", 
                                                              "https://login.microsoftonline.com",
                                                              "aca6efbd-fb89-4b1f-843c-9824be98c85b",
                                                              "*****~lkwV*****vK24XVB*****scPE4*****"))
                 .addResourceSync(new AppRegistrationResource("82e8763e-0f8a-4e62-b822-128116ec816e", 
                                                              "https://login.microsoftonline.com",
                                                              "6a8bf880-3959-40e8-8a23-a43fc77e28fe",
                                                              "*****~hgyd*****rG24ghj*****rtGH2*****"));
```

This is undesirable because it puts secrets directly in your code. Hopefully, this will fails SonarQube. The prefered way is through configuration:

```
{
  "configurations": [
    {
      "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core#",
                  "contentType": "application/vnd.celastrinajs.config+json;Core"},
      "resources": {
        "authorizations": [
           {
              "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/AppRegistrationResource#",
                          "contentType": "application/vnd.celastrinajs.attribute+json;AppRegistrationResource"},
              "id": "4e8998ea-960e-4b41-9cd5-a958f0b1a0f6",
              "authority": "https://login.microsoftonline.com",
              "tenant": "aca6efbd-fb89-4b1f-843c-9824be98c85b",
              "secret": "*****~lkwV*****vK24XVB*****scPE4*****"
           }
        ] 
      }
  ]
}
```

Notice the client secret in plain sight of the configuration. While this is an option, obviously you would not want to do this and use a property reference instead:

```
{
  "configurations": [
    {
      "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core#",
                  "contentType": "application/vnd.celastrinajs.config+json;Core"},
      "resources": {
        "authorizations": [
           {
              "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/AppRegistrationResource#",
                          "contentType": "application/vnd.celastrinajs.attribute+json;AppRegistrationResource"},
              "id": "4e8998ea-960e-4b41-9cd5-a958f0b1a0f6",
              "authority": "https://login.microsoftonline.com,
              "tenant": "aca6efbd-fb89-4b1f-843c-9824be98c85b",
              "secret": {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Property#",
                                     "contentType": "application/vnd.celastrinajs.attribute+json;Property"},
                         "key": "config_client_secret",
                         "type": "string"}
           }
        ] 
      }
  ]
}
```

The property "config_client_secret" would then contain a Vault reference either following standard vault reference configs for App Configuration, or using Celastrina Vault Reference for local Function App Settings which is the same as App config:

```
{
    "content_type": "application/vnd.microsoft.appconfig.keyvaultref+json;charset=utf-8",
    "uri": "full URL/URI to your secret in Key Vault."
}
```

Additionally, you could just place the entire authorization section in an array property reference using a Key Vault reference, effectively putting the entire authorizations configuration in Key Vault for security and performance, reducing the number of calls to Key Vault if you have multiple App Registrations to configure.

#### Compatibility with other Microsoft libraries that require access to resource authorizations

Celastrina's ResourceManager provides a compatibility interface to allow other Microsoft Javascript/Typescript packages to leverage the ResourceManager, per the Microsoft documentation, this is known as a TokenCredential. A classic example is using token based authorization in CosmosDB. To get a Token Credential, invoke the "getTokenCredential" of the resource manager and pass this into any Microsoft library that requires a credential.

Example:

```
// Using CosmosDB and a TokenCredential inside a Celastrina function.

const { CosmosClient } = require("@azure/cosmos");

const client = new CosmosClient({endpoint: "endpoint_url", 
    aadCredentials: await context.authorizations.getTokenCredential() }); // Default to System Managed Identity

```

### Permissions

Celastrina core supports permissioning using traditional concepts of a Sentry, Permissions, Subjects, and Roles. The @celatrina/core isn't much to write home about in terms of AuthN/AuthZ because the Core by itself, doesn't do much, but it lays out the foundation for other packages like @celastrina/http. By default, Celastrina is AuthZ pessimistic, meaning, the Sentry assumes you are not allowed to do anything if no authentication or authorization is provided. This is mostly to maintain a strong security posture and can be controlled at configuration time. 

When a function trigger is received the BaseFunction goes through AuthN/AuthZ via two lifecycle phases, Authentication and Authorization. These phases call corresponding functions within the Sentry, authenticate and authorize. There is also a special phase in the Sentry during authentication that applies custom roles (likes ones possibly in a Session Cookie) depending on the outcome of authentication, but before authorization. The Setry AuthN/AuthZ goes as follows:

#### Authentication (AuthN)
1. Creates an unauthenticated Subject and an Assertion to be used later during AuthN.
2. If there are no authenticators specified then the Subject is assumed to be anon, no further AuthN assertion is performed and the Sentry applies any other app-specific roles via the RoleFactory. At this point it is done and moves on to AuthZ.
3. If there are authenticators, the Sentry will walk through authenticator chain attempting to assert the Subject is authentic. For each Authenticator, if it does not authenticate and is required, authentication fails with a 401, if it is not required, then moves on to the next authenticator in the chain.
4. If all the authenticators fail to authenticate, and Celastrina is set for authentication optimistic, then the Sentry applies any other app-specific roles via the RoleFactory. At this point it is done and moves on to AuthZ.
5. If all the authenticators fail to authenticate, and Celastrina is set for authentication pessimistic, then authentication fails with a 401.
6. If any authenticator succeeds then the Sentry applies any other app-specific roles via the RoleFactory. At this point it is done and moves on to AuthZ.

#### Authorization (AuthZ)
1. A new Assertion is created for the Subject.
2. The Sentry will walk through the authorizor chain attempting to assert the Subject is authorized, or has a Permission for the action that is being performed.
3. If there are no other authorizors or no authorization can be asserted, and Celastrina is set for authentication optimistic, then AuthZ is complete, the Subject is effectively anon, and Celastrina will move on to its processing phases.
4. If there are no other authorizors or no authorization can be asserted, and Celastrina is set for authentication pessimistic, then AuthZ fails and returns a 403.
5. If any authorizor asserts this Subject, then Celastrina will move on to its processing phases.

The above AuthZ is facilitated by the Concept of a Permission. A Permission is the combination of an action to be performed, the Roles that can perform it, and how to match those roles to the action. The Permission object has an authorize method that compares the Subject Roles to the Permission Roles, and if the ValueMatch criteria are met, the Subject is assumed to have permission to perform the action specified.

There are 3 default types of ValueMatch in Celastrina: MatchAny, MatchAll, and MatchNone. They are fairly self explanatory but:

* MatchAny requires any one Subject Role must match any one Permission Role assignment to be granted permission for the action.
* MatchAll requires all Subject Roles match all Permission Role assignments to be granted permission for the action.
* MatchNone requires no Subject Role match any Permission Role assignments to be granted permission for the action.

The default action for Celastring is called "process", but for HTTP, this action must be the HTTP method being invoked, such as GET, POST, PUT, DELETE, etc... Permissions can be defined programmatically or in the configuration. Programmatically:

```
const _config = new Configuration(“MyFirstFunction”);
_config.permissions.addPermission(new Permission("get", ["role1", role2"], new MatchAny()))
                   .addPermission(new Permission("post", ["role3", role4"], new MatchAny()));
```

Through the configuration:

```
{
  "configurations": [
    {
      "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core#",
                  "contentType": "application/vnd.celastrinajs.config+json;Core"},
      "authentication": {
        "permissions": [
          {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Permission#",
                       "contentType": "application/vnd.celastrinajs.attribute+json;Permission"},
            "action": "POST",
            "roles": [
              "role-4",
              "role-5",
              "role-6"
            ],
            "match": {"type": "MatchAll"}},
          {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Permission#",
                       "contentType": "application/vnd.celastrinajs.attribute+json;Permission"},
            "action": "PUT",
            "roles": {
              "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Property#",
                          "contentType": "application/vnd.celastrinajs.attribute+json;Property"},
              "key": "mock_process-1-roles",
              "type": "object"
            },
            "match": {"type": "MatchAny"}},
          {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Property#",
                       "contentType": "application/vnd.celastrinajs.attribute+json;Property+Permission"},
            "key": "mock_permission",
            "type": "object"},
          {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/Property#",
                       "contentType": "application/vnd.celastrinajs.attribute+json;Property+[Permission]", 
                       "expand": true},
            "key": "mock_permission_expand",
            "type": "object"}]
      }
    }
  ]
}
```

Like the rest of the configuration you'll note that property replaces can be used in any combination, with this configuration explicitly defining a Permission, defining the next whose roles come from another property, then next permission completely from another property, and the append an array of permission from yet another property. For now, lets focus in on the Permission configuration itself:

#### Permission

| Name | Type | Description |
| :--- | :---: | :--- |
| action | string | The action this permission applies to. The default action in Celastrina is "process", but in HTTP add-on this corresponds to the HTTP Method being invoked: GET, PUT, POST, DELETE, etc... |
| roles | Array<string> | An array of strings representing the roles to match to perform this action. |
| match | ValueMatch | A ValueMatch object defining how to match Subject Roles against the Permission Roles. |

#### ValueMatch

| Name | Type | Description |
| :--- | :---: | :--- |
| type | string | Can be one of "MatchAny", "MatchAll", or "MatchNone". |

#### Authentication Optimism

You can set Celastrina to authentication optimistic or pessimistic in the configuration:

```
{
  "configurations": [
    {
      "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core#",
                  "contentType": "application/vnd.celastrinajs.config+json;Core"},
      "authentication": {
          "optimistic": true
      }
}
``` 
#### Role Factories

As stated earlier, you can specify a RoleFactory to retrieve Subject roles from things like cookies, or other claims in the Subject, or any other place you see fit during Authentication. The DefaultRoleFactory is used by @celastrina/core if no other value is specified, which basically does nothing. You can create your own role factory by Extending RoleFactory and specifying it programmatically or in configuration. Programatically:

```
const _config = new Configuration(“MyFirstFunction”);
_config.setRoleFactory(new MyCustomRoleFactory());
```

Or through configuration:

```
{
  "configurations": [
    {
      "$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core#",
                  "contentType": "application/vnd.celastrinajs.config+json;Core"},
      "authentication": {
          "roleFactory": {"$object": {"schema": "https://celastrinajs.com/schema/v1.0.0/config/Core/RoleFactory#",
                                    "contentType": "application/vnd.celastrinajs.attribute+json;RoleFactory"}}
      }
}
```

In this example the DefaultRoleFactory is used by specifying the content type of "application/vnd.celastrinajs.attribute+json;RoleFactory". You will need to create your own AttributeParser with unique content type to create your RoleFactory during configuration, but this will not be covered at this time.

### Putting it all Together

Now that we have a basic understanding of the core configuration, lets put it all together.

#### Basic function with property caching and no permissions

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
      },
      "authentication": {
        "optimistic": true
      }
    }
  ]
}
```

#### Authorized function with property caching

No permissions required for GET, Administrator permissions required for PUT, and Accountant permissions required for POST.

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
    }
  ]
}
```

#### Authorized function with property caching and Graph Resource

No permissions required for GET, Administrator permissions required for PUT, and Accountant permissions required for POST. Includes additional access to Key Vault for secrets used during PUT and POST.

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
    }
  ]
}
```

### Loading the Configuration from a Property

Now that we have our configuration we need to load it at runtime, to do that add an App Configuration named "celastrina_config" containing the JSON config as described in this section. You may alternatively skip the App Configuration directive and simple load the config by adding an Application Property named "celastrina_config" to your local Azure Function with the same JSON payload.

Once Azure App Configuration is configured as an Application Setting, you can now specify the Celastrina bootstrap configuration in Azure App Configuration. Defining which property to load is an done in a constructor argument in the Configuration object:

```
const _config = new Configuration(“MyFirstFunction”, "<your config property name>");
```

Example:

```
const _config = new Configuration(“MyFirstFunction”, "celastrina_config");
```

On bootstrap, Celastrina will securely connect to Azure App Configuration using the managed identity you configured, request configuration "celastrina_config", and begin bootstrapping from the JSON specified. Celastrina has a special life-cycle when bootstrapping from a JSON configuration that allows property replacement before the configuration is bootstrapped. This can be useful for allowing secure configuration items in Azure Key Vault or referencing other configurations.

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



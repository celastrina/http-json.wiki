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
        context.send({name: “sample”, message: }); // Return whatever object you’d like
        context.done();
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

## General Configuration

Celastrina comes out-of-the-box with the ability to be configured at run-time via a common configuration JSON file. This 
configuration can be placed directly into your function configuration, or remotely managed via Azure App Configuration.

The root of the configuration is straight forward:

```
{
  "configurations": []
}
```

Because Celastrina supports the concepts of add-ons, custom JSON content types are used for each configuration section, or element, 
of the configurations array. The contents types are as follows: 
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

The core configuration specifies how the @celastrina/core behaves, a necessary dependency for the HTTP add-ons. The rest of this section will discuss configuring 2celastrina/core and its supporting feature.

### Application Properties and Cache

Celastrina get get application properties from many sources, including local App Service Configurations, Azure App Config, and Azure Key Vault. Celastrina can follow Key Vault references in App Service Configuration OR Azure App Configuration. Celastrina can also cache properties for a predetermined amount of time.

It is recommended to use all three options in your application, going from local App Service Configuration -> Azure App Configuration -> Key Vault for secrets. To do this you must create a User Managed Identity and configure your Azure Function to use this identity. From there you must grant read RBAC permissions to your desired Azure App Configuration and Azure Key Vault. Once configured an authorized, you must instruct your Azure Function to use Azure App Configuration. To do this, add an Application Setting in your desired deployment slot named "celastrinajs.core.property.appconfig.config" with the following JSON:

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
| useValue | boolean | Tell the PropertyManager in Celastrina to follow references to Key Vault in App Configuration.|

From here you can add an App Configuration named "celastrina_config" containing the JSON config as described in this section. You may alternatively skip the App Configuration directive and simple load the config by adding an Application Property named "celastrina_config" to your local Azure Function with the same JSON payload.

Once Azure App Configuration is configured as an Application Setting, you can now specify the Celastrina bootstrap configuration in Azure App Configuration. Defining which property to load is an done in a constructor argument in the Configuration object:

```
const _config = new Configuration(“MyFirstFunction”, "<your config property name>");
```

Example:

```
const _config = new Configuration(“MyFirstFunction”, "celastrina_config");
```

On bootstrap, Celastrina will securely connect to Azure App Configuration using the managed identity you configured, request configuration "celastrina_config", and begin bootstrapping from the JSON specified. Celastrina has a special life-cycle when bootstrapping from a JSON configuration that allows property replacement before the configuration is bootstrapped. This can be useful for allowing secure configuration items in Azure Key Vault without containing the whole JSON configuration.

### Configuring Resources & Authorizations

...

### Configuring Authentication

...

#### Permission

...

## HTTP Configuration

...

### Cookie-based Session

...

### JWT OpenID Authentication and Authorization

...



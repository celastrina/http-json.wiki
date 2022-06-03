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



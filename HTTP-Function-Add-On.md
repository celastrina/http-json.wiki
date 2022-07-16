## HTTP Add-on Lifecycle

The HTTP add-on extends the process(context) lifecycle. There it inspects the HTTP method of the request and automatically invokes an async function named after the HTTP method. So, a GET would invoke a method named "async get(context)", POST, "async post(context)", and so on. You can also override a catch-all function named "async unhandledRequestMethod(context)" to catch any requests that were configured by your Function App but not implemented in your code. Examples:

```
class MyFirstFunction extends JSONHTTPFunction {
    constructor(config) {
        super(config);
    } 

    async get(context) {
        //
    }
    
    async put(context) {
        //
    }

    async post(context) {
        //
    }

    async unhandledRequestMethod(context) {
        // this is an unusual case but covers you if you added an allowed HTTP method to your
        // function.json but did not implement a method function in your object.
    }
}
```

## HTTP Function

There are two types of HTTP function available with the HTTP add-on. The JSONHTTPFunction and, of course, the HTTPFunction. When using raw HTML, use the HTTPFunction, if using JSON use JSONHTTPFunction. These functions use content-type aware Context object such that JSONHTTPFunction and HTTPFunction will use application/json and text/plain content-types respectively without intervention from the implementor. In today's day-and-age we are heavily focused on XHR JSON, so this documentation will only focus on using JSONHTTPFunction. To use JSON, simply follow the quick-start or do the following:

```
const {LOG_LEVEL, CelastrinaError, Configuration} = require(“@celastrina/core”);
const {HTTPAddOn, JSONHTTPContext, JSONHTTPFunction} = require(“@celastrina/http”);

class MyFirstFunction extends JSONHTTPFunction {
    constructor(config) {
        super(config);
    } 

    async get(context) {
        context.log(“Welcome to Celastrina!”, LOG_LEVEL.INFO, “MyFirstFunction._get(context)”);
        context.send({name: “sample”, message: "this is a test." }); // Return whatever object you’d like
    }
}
 
const _config = new Configuration(“MyFirstFunction”, "MyFirstFunction_Config");
const _httpconfig = new HTTPAddOn();
 
_config.addOn(_httpconfig);
module.exports = new MyFirstFunction (_config);
```

If you've followed all the documentation thus far you'll have a function that responds to an HTTP GET method with 200 OK:

```
{
    name: “sample”, 
    message: "this is a test."
}
```

### Header Parameters

To get a Request Header in a method function:

```
async get(context) {
    let _value = await context.getRequestHeader("x-header-name");
    
    // you can also use a default value.

    _value = await context.getRequestHeader("x-header-name", "my_default_value");
}
```

To set a response header in a method function:

```
async get(context) {
    let _value = await context.setResponseHeader("x-header-name", "my_header_value");
}
```

### Query Parameters

To get a query parameter in a method function:

```
async get(context) {
    let _value = await context.getQuery("some_query_param");
    
    // you can also use a default value.

    _value = await context.getQuery("some_query_param", "my_default_value");
}
```

### Session Parameters

To get a session parameter in a method function:

```
async get(context) {
    let _value = await context.session.getProperty("my-session-property");
    
    // you can also use a default value.

    _value = await context.session.getProperty("my-session-property", "my_default_value");
}
```

To set a session parameter in a method function:

```
async get(context) {
    await context.session.setProperty("my-session-property", "my_session_value");
}
```

### Cookie Parameters

To get a cookie parameter in a method function:

```
async get(context) {
    let _value = context.cookies["my-cookie-property"];
}
```

To set a cookie parameter in a method function:

```
async get(context) {
    context.cookies.["my-cookie-property"] = "my_session_value";
}
```

The return type for all cookies is a Cookie Object.

### Input and Output Bindings

You can get/set Azure Function App binding via the context as well.

```
async get(context) {
    let _value = await context.getBinding("my-binding");

    // you can also use a default value.

    _value = await context.getBinding("my-binding", "my_default_value");
}
```

To set a binding in a method function:

```
async get(context) {
    await context.setBinding("my-cookie-property", "my_session_value");
}
```

### URI Bindings

To get a URI bindings in a method function:

```
async get(context) {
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

# Next
[Captcha Add-On](https://github.com/celastrina/http-json/wiki/HTTP-Function-Add-On)
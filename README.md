# WebApi Framework
The WebApi Framework allows you to build a REST Api in DataFlex with the help of drag and drop features within the DataFlex Studio. You can expose fields in your api similarly to how you expose data in a DataFlex application, using the entry_item command.

![Code Sample](./Code%20sample.png)

## Swagger UI
The WebApi Framework generates documentation for your REST Api in the format of the OpenApi specification. The OpenApi specification can then be used in tools like Swagger (https://swagger.io/) and Postman (https://www.postman.com/) to easily test your api and/or share it with a consumer of your REST api.

The Swagger UI web control ships as a separate package, **Web API Swagger UI**, which depends on the Web API Framework. Install it only if you want the control; the framework package itself installs no JavaScript files. The control turns the OpenApi specification into a readable and easy to understand user interface.

Swagger UI is capable of describing the following aspects of your REST api:

- Available endpoints.
- What format data format is supported by the server (XML/JSON).
- The data the client is expected to send along with his/her request.
- The data the client can expected in response.
- Status codes.
- Available filters (query parameters).
- What security scheme is used (BasicAuth, JWT Bearer).

![Swagger Example](./Swagger.png)
![Filters Example](./Filters.png)
![Example Responses](./Example%20response.png)

## Overview
- The [Sample](Web%20API%20Sample) folder contains a sample workspace which contains a REST api built with the library.
- The [Library](Web%20API%20Library) folder contains the Web API Framework package (`DataFlex-dev/Web API Framework`).
- The [Swagger UI](Web%20API%20Swagger%20UI) folder contains the optional Swagger UI package (`DataFlex-dev/Web API Swagger UI`): the `cSwaggerUI` control and the javascript files it needs in AppHtml.
- The [AppSrc\config](Web%20API%20Library\AppSrc\config) folder contains DataFlex Studio Create New templates for common Web API Framework objects.
- The [Help](Web%20API%20Library\Help) folder contains a markdown file that serves as documentation for the WebApi framework.

## Usage
To use the WebApi Framework in your workspace perform the following actions:
- DataFlex 26: add `DataFlex-dev/Web API Framework` to your workspace dependencies. Add `DataFlex-dev/Web API Swagger UI` as well if you want the Swagger UI web control; it installs the javascript files and registers them as html includes.
- DataFlex 25: attach `Web API Library/WebAPIFramework-25.0.sws`. For the Swagger UI web control also attach `Web API Swagger UI/WebAPISwaggerUI-25.0.sws`, copy the [WebApi](Web%20API%20Swagger%20UI\AppHtml\WebApi) folder to the AppHtml folder of your application and add the lines below to your index.html
```
<script src="WebApi/swagger-ui-bundle.js"></script>
<script src="WebApi/swagger-ui-standalone-preset.js"></script>
<script src="WebApi/SwaggerDocumentation.js"></script>
<link rel="stylesheet" type="text/css" href="WebApi/swagger-ui.css">
```

### Note
>The example workspace makes use of the [JsonWebToken library](https://github.com/DataFlex-dev/JsonWebToken). If you intend to use the JWT authentication in your own application, make sure to copy the l8w8jwt DLLs from the [example Programs folder](https://github.com/DataFlex-dev/Web-API-Framework/tree/production/stable/Web%20API%20Sample/Programs) to the Programs folder of your own workspace. 
>Also, make sure you never use the private/public keys provided by this library in your production environment.

Now the WebApi Framework can be used within your web application.


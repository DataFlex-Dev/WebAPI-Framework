# Web API Swagger UI

Web control that shows the OpenAPI specification of your Web API Framework API as an interactive Swagger UI page.

## Install

- **DataFlex 26:** add `DataFlex-dev/Web API Swagger UI` to your workspace dependencies. The JavaScript and CSS files are installed and included for you.
- **DataFlex 25:** follow the manual steps in the [main README](../README.md#usage).

## Example

```dataflex
Use cWebView.pkg
Use cWebPanel.pkg
Use WebApi\cSwaggerUI.pkg

Object oOpenApiView is a cWebView
    Set psCaption to "API documentation"

    Object oWebMainPanel is a cWebPanel
        Object oSwaggerUI is a cSwaggerUI
            Set psOpenApiUrl to "/Api/OpenApi"
        End_Object
    End_Object
End_Object
```

`psOpenApiUrl` is relative to your application's URL and must point to your API's OpenAPI endpoint.

## Swagger UI is blank?

Open the `psOpenApiUrl` address directly in the browser. It should return JSON.

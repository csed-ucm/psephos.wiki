# OpenAPI

As our API is built using [FastAPI](https://fastapi.tiangolo.com/), we can use [OpenAPI](https://swagger.io/docs/specification/about/) to document our API. OpenAPI is a specification for describing RESTful APIs. It allows us to describe the API in a human-readable format and generate documentation and client libraries automatically.

Another great advantage of using OpenAPI is abundance of tools that support it. For example, we can use [Swagger UI](https://swagger.io/tools/swagger-ui/) to generate a beautiful documentation for our API. We can also use [Postman](https://www.postman.com/) to generate client libraries for our API.

One particular advantage that is not necessarily obvious is that you can generate clients (sometimes called SDKs ) for your API, for many different programming languages.

There are many tools to generate clients from OpenAPI.

A common tool is [OpenAPI Generator](https://openapi-generator.tech/)

If you are building a frontend, a very interesting alternative is [openapi-typescript-codegen](https://github.com/ferdikoomen/openapi-typescript-codegen)
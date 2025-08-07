# OpenAPI Documentation

As our API is built using [FastAPI](https://fastapi.tiangolo.com/), we can use [OpenAPI](https://swagger.io/docs/specification/about/) to document our API. OpenAPI is a specification for describing RESTful APIs. It allows us to describe the API in a human-readable format and generate documentation and client libraries automatically.

## Accessing Interactive Documentation

Once your API server is running, you can access the interactive OpenAPI documentation at:

- **Swagger UI**: `http://localhost:9000/docs`
- **ReDoc**: `http://localhost:9000/redoc`

These interfaces provide:
- Complete API endpoint documentation
- Interactive request/response testing
- Schema definitions
- Authentication testing

## Benefits of OpenAPI

### Automatic Documentation Generation
- Self-updating documentation that stays in sync with your code
- Interactive documentation that allows testing endpoints directly
- Multiple format outputs (JSON, YAML, HTML)

### Client Code Generation
You can generate client libraries for many programming languages using tools like:

- **[OpenAPI Generator](https://openapi-generator.tech/)** - Supports 40+ languages
- **[openapi-typescript-codegen](https://github.com/ferdikoomen/openapi-typescript-codegen)** - Excellent for frontend TypeScript projects

### Tool Integration
OpenAPI specifications work with many development tools:

- **[Postman](https://www.postman.com/)** - Import OpenAPI specs for API testing
- **[Insomnia](https://insomnia.rest/)** - Alternative API testing tool
- **Code editors** - Many support OpenAPI for autocompletion and validation

## Getting the OpenAPI Schema

You can download the OpenAPI schema in JSON format using:

```bash
unipoll-api get-openapi
```

Or access it directly at: `http://localhost:9000/openapi.json`

This JSON file can be imported into various tools or used to generate client libraries for your applications.

# swagger-multifile-example

Example of an OpenAPI 3.0 (OAS 3.0) specification for mobile and web applications, split into smaller YAML files. It describes a sample blog service.

## Project structure

```
openapi.yaml              info, servers, tags, security and the list of paths
paths/                    one file per part of the API: blog, config, health, media, user
components/
  parameters.yaml         headers, query and path parameters
  responses.yaml          error responses
  securitySchemes.yaml
  schemas/                data models, one file per topic
redocly.yaml              lint rules
```

`openapi.yaml` points to each path, and the path files point directly to the component they need:

```yaml
schema:
  $ref: '../components/schemas/Post.yaml#/Post'
```

OpenAPI allows `$ref` only in certain places. `info`, `servers`, `tags`, `security` and whole groups such as `components/schemas` are not among them, so they are written out here. The `spec-strict-refs` rule in `redocly.yaml` checks this.

[More about the OpenAPI Specification](https://spec.openapis.org/oas/v3.0.4.html)

## Validate and bundle

You need Node.js 22.13 or later.

```sh
npm ci
npm run validate
npm run bundle
```

`bundle` writes one file, `swagger.bundle.yaml`, for tools that do not read multi-file specifications. You can open it in [Swagger Editor](https://editor.swagger.io) or import it into Postman.

## Checklist before production

Consider these topics before you use this project as the base of a production API:

- [ ] Application architecture. This project is an example for a **monolith** API. For **microservices**, give each service its own `openapi.yaml`, and refine health info, versioning and logging.
- [ ] Versioning in this project is managed in base path (e.g. `/api/v1`), but there are alternatives, like header (e.g. `Accept: application/vnd.example.v1+json`) custom header (e.g. `Api-Version: 1` or `Accept-Version: 1`) or query parameter (e.g. `?v=1`)
- [ ] Authentication endpoints are also dummy, refine with your flow or with your SSO service.
- [ ] Refine other security, e.g. based on [OWASP REST recommendations](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [ ] Error handling is based on standard HTTP error codes and furthermore on custom error codes defined as examples in status 400 response. Find more in `components/responses.yaml`.
- [ ] Refine naming conventions (URIs, custom headers, parameters).
- [ ] Check response formatting like ISO 8601 for date-time, type and structure of unique ids etc.
- [ ] Collection handling, pagination, filtering. Using named URIs for frequent queries.
- [ ] Details of localization handling (currently `Accept-Language` header is set to every endpoint).
- [ ] Request/response logging (e.g. headers for session, correlation).
- [ ] Caching with **expiration model** (`Cache-control` and/or `Expires` headers) or **time based validation model** (`Last-Modified` header on server and `If-Modified-Since` header on client side) or **content based validation model** (`ETag` header from server and `If-None-Match` in client request).
- [ ] Media management, proxy service etc.
- [ ] Add the endpoints you need and remove the ones you don't.

Feedback is welcomed, if you use this base project.

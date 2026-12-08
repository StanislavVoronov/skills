# Type generation

## Files and names

- Export the hook and two aliases, `<Operation>Input` and `<Operation>Response`, from `<operation-kebab-case>.ts`. Keep the request function and query options private to the file. A read operation with no inputs still exports `<Operation>Input = void`, and its request function takes no input argument. A mutation requires a typed variables object. If a mutation declares no inputs, report it and omit generation for that operation pending clarification.
- Derive `<Operation>` in PascalCase and the filename in kebab-case from `operationId`. If the ID is absent, use the method and path, for example `GET /client/{clientId}` becomes `GetClientByClientId` and `get-client-by-client-id.ts`. Resolve naming collisions deterministically using the method and path.
- Reuse named models and enums reachable through `$ref` in `schemas.ts`. Import them with `import type` from the operation files. Keep operation-specific inline types in their operation file and export them only when another file needs them. Use `export type` for public contracts and type-only re-exports from the generated `index.ts`.

## Resolve the schema first

- Read the declared OpenAPI version. For Swagger 2.0, use `definitions`, `in: body` parameters, and the response's `schema` as the equivalents of OpenAPI 3's shared schemas, request bodies, and response schemas.
- Resolve internal and external `$ref` values for models, parameters, request bodies, and responses. Resolve relative references against the document that contains them, respecting the schema base URI where the spec defines one. Keep recursive model references as named types. If a reference is unavailable, report it and omit generation for the affected operation until it can be resolved.
- Merge parameters on the path item with those on the operation. For the same `in` and `name`, use the operation-level definition. Preserve the original wire names in the resulting types.

## Request types

- `path` contains all declared path parameters. The group and each parameter are required.
- `query` groups query parameters. A field without `required: true` is optional. The whole group is optional only when all query parameters are optional.
- `payload` uses the request body's schema, including shared references. The field is required exactly when the body is marked required. Omit the field from the option object when an optional body is absent.
- Include only groups declared by the operation. For a read operation with all input groups optional, allow the caller to omit the input object. For a mutation, require the variables object while preserving the schema's optional fields. Map other declared inputs only through supported client options and report any required inputs or serialization that the client cannot support.
- Use the media type the existing client sends. Prefer JSON (`application/json` or a `+json` media type) when its payload contract is JSON. For other encodings, confirm the client's body type and serialization before generating.

## Response types

- Use the body schemas of declared successful responses (explicit 2xx codes and `2XX` when supported). Select the media type actually decoded by the client. Include distinct successful body types as a union and reuse named models.
- Use `void` for a documented no-content response such as HTTP 204. Include `void` in the union if a successful operation can return either a body or no content. When a body is documented but its shape is unspecified, use `unknown` and note the missing schema.
- Keep documented errors outside the success type. Use the existing client's return contract in the request function, including any wrapper it returns, and let the hook infer its result from that function.

## Map schema shapes

| OpenAPI or JSON Schema | TypeScript |
| --- | --- |
| `string`, including wire formats such as `date-time` and `uuid` | `string` unless the client demonstrably decodes it into a different type |
| `integer`, `number`, `boolean` | `number`, `number`, `boolean` |
| `enum` or `const` | Literal union or literal type |
| `array` with `items` | `Array<Item>` |
| Object with `properties` and `required` | Required fields from `required`; other fields use `?` |
| Map with a schema in `additionalProperties` | `Record<string, Value>` for a pure map |
| `oneOf` / `anyOf`; `allOf` | Union; intersection of compatible shapes |
| Explicitly unconstrained schema | `unknown` |

- Treat presence and nullability separately. Use `name?: string` when it can be omitted and `name: string | null` when it must be present but can be null. In OpenAPI 3.0, evaluate `nullable` with the schema's explicit type and other constraints. In 3.1, follow the JSON Schema type union or null branch.
- Preserve literal discriminator values and derive request and response variants when `readOnly` or `writeOnly` changes the contract. Keep shared shapes when both directions agree.
- Preserve wire formats and use the schema's required flags even if a field has a `default`. Report constraints TypeScript cannot fully represent, such as numeric ranges, string patterns, or exclusive `oneOf` matching. For objects with both fixed properties and typed extra keys, avoid an index signature that conflicts with the fixed property types.
- Do not use `any` or replace an unsupported schema with `unknown` silently. Explain the specific limitation and keep the supported types precise.

## Example

For `getClient`, suppose `clientId` is a required path parameter, `includeInactive` is an optional boolean query parameter, and HTTP 200 references `Client`. In `schemas.ts`, assume `nickname` is required and nullable in the schema:

```ts
export type Client = {
  id: string;
  nickname: string | null;
};
```

In `get-client.ts`, reuse the model for the response. Place the request function, query options, and hook in this file after the types:

```ts
import type { Client } from './schemas';

export type GetClientInput = {
  path: { clientId: string };
  query?: { includeInactive?: boolean };
};

export type GetClientResponse = Client;
```

Additional specification details: [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.1.html), [OpenAPI 3.0](https://spec.openapis.org/oas/v3.0.4.html), [Swagger 2.0](https://spec.openapis.org/oas/v2.0.html).

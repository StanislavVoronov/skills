---
name: generate-tanstack-request-hooks
description: Use when generating strict TypeScript API functions and TanStack Query hooks from an OpenAPI or Swagger YAML schema while reusing an existing project's api package.
---

# Generate TanStack Request Hooks

Generate a typed API layer from the supplied YAML schema without creating a second HTTP client.

## Inputs

Identify before generating:

- the OpenAPI YAML file and requested operations;
- the exact package used by `import { api } from '<package>'`;
- any output directory supplied by the user and the project's existing naming conventions;
- the real return type and option contract of `api.get`, `api.post`, `api.put`, `api.patch`, and `api.delete`.

If the package source or types are available, inspect them instead of guessing.

## Dependencies

Before generating, check that `@tanstack/react-query` and the specified `api` import resolve from the project package that will own the output. A working local alias or workspace package supplies the client without a registry install. For example, the demo resolves `@demo/api` to a local TypeScript file.

Use the project's package manager and existing version conventions. If dependencies are already declared but missing from the installation, run the project's normal install. Add any missing external packages as runtime dependencies of the package that owns the output. Use the package name for installation when the import refers to a subpath.

Verify that both imports resolve after installation. If installation fails, report the specific blocker before generating.

## Output contract

Use the output directory specified by the user. Resolve relative paths from the project root. If the user does not specify a directory, use `src/requests/`. Put all generated files in the chosen directory.

For each OpenAPI operation, create one request file under `api/` and one hook file under `hooks/`. Use the project's naming conventions for filenames. For example, `getClient` can use `api/get-client.ts` and `hooks/use-get-client.ts`.

Keep reusable schema and operation types in the type layer, and keep shared cache-key factories in a separate module. Expose public functions, hooks, and types through `index.ts`.

Preserve OpenAPI required, optional, nullable, enum, array, and referenced-schema semantics. Reuse shared `components.schemas` types. Do not use `any`.

Each operation input groups values by transport location:

```ts
interface UpdateClientInput {
  path: { clientId: string };
  payload: UpdateClientPayload;
}
```

## Existing API client

Import the client from the requested package and use its method matching the HTTP verb:

```ts
import { api } from '@company/api';

export const updateClient = (input: UpdateClientInput) =>
  api.patch<Client>('/client/$clientId', {
    path: input.path,
    payload: input.payload,
  });
```

Prefer named path placeholders when the client supports them. Convert an OpenAPI path such as `/client/{clientId}` to `/client/$clientId` and pass a typed object such as `path: { clientId }`. Match each object key to its placeholder name. If the existing client accepts only positional placeholders, use its `$1`, `$2` convention and pass the values from left to right in a `path` array.

Pass OpenAPI parameters declared with `in: query` through the client's `query` option, including on non-GET operations when the schema defines them.

For POST, map the OpenAPI `requestBody` to the typed input's `payload` and forward it as `api.post<ResponseType>(url, { payload: input.payload })`. Apply the same `payload` mapping to other methods when they define a request body. For an optional body, omit `payload` when the caller provides no value.

The client owns HTTP method selection and payload serialization. Do not add `method`, JSON `body`, or duplicate content headers unless inspection of that client's contract proves they are required. Do not generate `fetch`, Axios, or another client.

## TanStack Query layer

- GET operations expose a reusable `queryOptions` factory and a `useQuery` hook in the operation's hook file.
- POST, PUT, PATCH, and DELETE operations expose `useMutation` hooks.
- Generate request functions, queries, and mutations without `AbortSignal`. Call request functions from `queryFn` without forwarding the query context's signal.
- Query keys are deterministic and include every path or query value that changes the response.
- Use key factories so mutations can update or invalidate the relevant detail and list scopes.
- Mutation functions accept one typed variables object.
- Preserve existing project conventions for error types, hook options, cache updates, and invalidation when present.

## Verification

Run the project's formatter, type checker, and relevant tests. For each requested operation, check the separate request and hook files, typed inputs and response, the API method, and the `path`/`query`/`payload` mapping. Check that the generated files contain neither `AbortSignal` nor a duplicate HTTP client.

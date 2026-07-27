# GraphQL — From Basics to Hyper-Advanced (10x Dev Notes)

> Not "what the syntax is" but *how execution actually works, why the schema is the hard part, what it costs, how it fails, and how you debug it at 3am*. Read top-to-bottom once, then use as reference.
>
> **Markers:** 🎯 high-leverage / interview point · ⚠️ production footgun · 🔴 cost or performance blow-up · 📐 number, limit or default worth memorizing

## Contents

1. **Foundations: The Type System, SDL & the Execution Model** — what GraphQL is and is not, the full type system, nullability blast radius, the spec's execution algorithm, the response envelope, transport
2. **Schema Design & API Modelling** — the schema as a product surface, Relay connections, mutation payloads, errors-as-data, custom scalars, evolution without versioning
3. **Resolvers, Execution Internals & the N+1 Problem** — the resolver contract, the execution tree, DataLoader mechanics, field-level auth, where the latency really goes
4. **Servers, Tooling & Advanced Schema Features** — schema-first vs code-first, codegen, directives, subscription transports, `@defer`/`@stream`, uploads, platform options
5. **Federation & Schema Composition at Scale** — when not to federate, Federation v2 mechanics, entities and every directive, query plans, operating a federated graph
6. **Security, Performance & Caching** — the "client chooses the work" threat model, complexity limiting, trusted documents, authorization failures, the five caching layers
7. **Clients, Testing, Observability & Production Practice** — normalized caching internals, fragment colocation, codegen in CI, schema governance, observability, runbooks
8. **Appendix** — gap coverage, SDL and spec reference, ecosystem map, decision tables, troubleshooting index, interview rapid-fire, a 90-day plan

---

## 1. Foundations: The Type System, SDL & the Execution Model

### 1.1 What GraphQL actually is

GraphQL is three things bolted together and nothing else: **a query language**, **a type system** for describing the data that language can address, and **an execution algorithm** that turns a query plus a schema plus some resolver functions into a JSON-shaped result. It is a written specification (the current working draft lives at `spec.graphql.org/draft`; the last dated release is the October 2021 edition, and the spec has been in continuous draft since). `graphql-js` is the reference implementation, not the definition.

🎯 The single most useful mental model: **GraphQL is an interpreter for a tree-shaped RPC call.** Every field in your query is a function invocation. The query is the call tree. The response is that same tree with return values substituted in. Everything else — schemas, fragments, federation, DataLoader — is scaffolding around that one idea.

What GraphQL is *not*:

- **Not a database or a query planner.** There is no storage engine, no join optimizer, no index. `graphql-js` will happily execute a query that issues 4,000 sequential SQL statements. Nothing in the spec prevents it (see section 3).
- **Not a framework.** Apollo Server, Yoga, gqlgen, Strawberry are frameworks. The spec defines none of them.
- **Not a transport.** The word "HTTP" appears in the GraphQL specification approximately never. HTTP semantics were spun out into a *separate* document, the **GraphQL-over-HTTP specification**, which only reached a stable-ish state in 2023–2024 (§1.10).
- **Not REST-with-a-body, and not versionless magic.** Field deprecation is a spec feature; API evolution discipline is entirely yours (section 2).

Here is the deliberate-omission list, and it matters more than anything else in this section, because *every* hard problem in the rest of this book is a direct consequence of a box the spec left empty:

| Concern | Spec says | Consequence you inherit |
|---|---|---|
| Transport | Nothing (separate GraphQL-over-HTTP spec) | You choose GET/POST, status codes, batching, media types (§1.10) |
| Authentication | Nothing | Auth lives in transport middleware; authorization lives in resolvers or a layer above them (section 6) |
| Authorization | Nothing | No `@auth` in the spec. Every `@auth`/`@requiresScopes` directive you've seen is vendor-specific |
| Caching | Nothing | No cache keys, no TTL, no ETag semantics. HTTP caching largely evaporates (section 6) |
| Batching / N+1 | Nothing | DataLoader exists because the execution algorithm resolves fields independently (section 3) |
| Pagination | Nothing | Relay Connections are a *convention* from a separate Relay spec, not GraphQL (section 2) |
| File upload | Nothing | The `multipart/form-data` "GraphQL multipart request" spec is a community spec |
| Rate limiting / cost | Nothing | Depth limits, complexity scoring, token bucket — all yours (section 6) |
| Subscriptions transport | Defines *semantics* only | `graphql-ws`, SSE, `subscriptions-transport-ws` (dead) are community protocols (section 7) |
| `@defer` / `@stream` | Still not in a ratified spec edition | Incremental delivery ships in `graphql-js` 17 (alpha), Yoga, Apollo Router — but you're on pre-release rails (section 4) |

⚠️ Read that table again before you argue with a vendor about "the GraphQL way" of doing auth. There isn't one.

### 1.2 The honest case for and against

**What it genuinely solves.**

*Over- and under-fetching, measured.* Take an order-detail screen: order header, 12 line items each with product name and thumbnail, the customer, and their default shipping address. A conventional REST decomposition is `GET /orders/:id`, `GET /orders/:id/lines`, then N product lookups (or one `?ids=` batch if you were disciplined), plus `GET /users/:id` and `GET /users/:id/addresses`. That's 4–5 round trips minimum, ~16 with naive product fetches. On a 4G connection at 120ms RTT, five sequential dependent round trips is 600ms of pure latency before a byte of rendering. One GraphQL query is 120ms. 📐 The number that matters is **dependent round trips**, not requests: parallelizable REST calls cost far less than the diagram suggests.

*Payload size.* The same screen's REST responses returned 84KB because `/products/:id` returns the full product document (description, 40 variant records, SEO fields). The GraphQL query asked for `id name thumbnailUrl price` and returned 6KB. That 14× ratio is typical for mobile clients hitting resource-shaped REST endpoints.

*Many clients, one backend.* This is the real reason Facebook built it and the real reason it survives. When iOS, Android, web, a partner API and three internal dashboards all need overlapping-but-different slices of the same graph, REST degenerates into either a pile of `?include=` / `?fields=` sprawl or per-client BFFs that drift. A typed schema plus per-client queries makes divergence explicit and cheap.

*A machine-readable contract.* Introspection (§1.9) means codegen, editor autocomplete, breaking-change detection in CI, and mock servers come free. This is a bigger productivity effect than the network savings, and it is the thing REST + OpenAPI approximates but rarely achieves, because OpenAPI documents drift from the implementation and introspection *cannot* — it is generated from the executable schema.

*Aggregation.* Fronting six microservices, a legacy SOAP endpoint and a search cluster with one graph is a genuinely good use of the technology (section 5).

**What it costs.**

Server complexity is the honest headline: you now own an interpreter. Caching is the sharpest edge — a `POST /graphql` with an opaque body defeats CDNs, browser caches, and every piece of infrastructure that understands URLs (section 6 covers persisted queries + GET as the escape hatch). N+1 is not a possibility but a *default* (section 3). Security surface expands: a single query can be a denial-of-service weapon in a way `GET /users/123` cannot. Observability tooling shows you one endpoint with a p99; you need field-level tracing to see anything (section 7). And the tooling weight is real — codegen pipelines, schema registries, gateway processes.

🔴 A concrete blow-up: a 40-line query with three nested `[Order!]!` → `[OrderLine!]!` → `Product` levels, each with `first: 100`, addresses at most 100 × 100 × 100 = 1,000,000 nodes. GitHub's public GraphQL API caps a single call at **500,000 nodes** and meters at **5,000 rate-limit points per hour** for exactly this reason. If you expose a public graph without a cost model, you have shipped a query-shaped remote code execution for your database.

**When something else is simply better.**

| Situation | Better choice | Why |
|---|---|---|
| One TypeScript client, one TypeScript server, one team, monorepo | **tRPC** | You get end-to-end types with zero schema layer, zero codegen, zero resolver indirection. GraphQL's entire value-add here is the part you already had |
| Service-to-service, latency-critical, internal | **gRPC** | Binary framing, HTTP/2 multiplexing, streaming, generated clients in 10 languages. GraphQL's flexibility is a liability when both ends ship together |
| Public API consumed by curl, webhooks, CDNs, and integrators of wildly varying skill | **REST** | HTTP caching works, every tool speaks it, `curl` is the SDK, and rate limiting is per-endpoint and obvious |
| Bulk export, file transfer, streaming logs | **REST/gRPC** | GraphQL responses are a single JSON document assembled in memory |
| One screen, one shape, changing weekly | **BFF endpoint** (REST or RPC) | Ship a `GET /screens/order-detail` and move on. This is GraphQL's use case *minus* the interpreter |

**Taking "we moved back to REST" seriously.** The genre of blog post is not a fad; the reasoning is usually sound and usually the same: *the team had one first-party client*. Under that condition GraphQL's benefits (client divergence, over-fetching across many consumers, aggregation) are all zero and its costs (interpreter, N+1 discipline, cost limiting, cache loss, codegen pipeline) are all fully paid. React Server Components and server actions ate the "typed data-fetching for my own web app" job outright — if the component fetches its own data on the server, there is no network contract to design. 🎯 The defensible position in 2026: **GraphQL's value scales with the number of independent consumers of your data and the heterogeneity of their needs; its cost is roughly fixed.** One consumer: don't. Two consumers on the same release train: probably don't. Five clients you don't control, or twenty backend services you must aggregate: yes, and use federation (section 5).

### 1.3 The type system

SDL (Schema Definition Language) became a normative part of the spec in 2018 — before that it was a `graphql-js` convenience. Everything below is expressible in SDL or programmatically; they are the same object model.

**Scalars.** Five are built in, and their exact semantics bite people:

| Scalar | Serialized as | Exact semantics | Footgun |
|---|---|---|---|
| `Int` | JSON number | **Signed 32-bit**: −2,147,483,648 … 2,147,483,647 | 📐 Anything larger *fails serialization at runtime*, not at schema time |
| `Float` | JSON number | **IEEE-754 double**. Spec forbids `NaN` and `Infinity` | Accepts `Int` literals on input (coercion up); loses precision past 2^53 |
| `String` | JSON string | UTF-8 sequence of characters | No length bound; no format |
| `Boolean` | JSON `true`/`false` | — | Not coerced from `0`/`1`/`"true"` |
| `ID` | JSON **string** | Accepts `String` *or* `Int` on input; always serializes as a string | 🎯 `id: 123` in and `"123"` out. Clients doing `===` comparisons against numbers break |

⚠️ There is no `Int64`, no `Date`, no `DateTime`, no `JSON`, no `URL`, no `Decimal`. A `totalCents: Int!` on a B2B order that crosses $21.4M nulls itself. Use `String` for money and 64-bit IDs, or a custom scalar. The `graphql-scalars` package (The Guild) ships battle-tested `DateTime`, `BigInt`, `UUID`, `EmailAddress`, `JSON`. Custom scalars are three functions: `serialize` (internal → JSON, output), `parseValue` (JSON variable → internal, input), `parseLiteral` (AST literal → internal, input). Miss `parseLiteral` and inline literals silently fail while variables work — a classic 3am bug. (`graphql-js` 17 adds `parseConstLiteral` and deprecates the old signature.)

```graphql
scalar DateTime @specifiedBy(url: "https://scalars.graphql.org/andimarek/date-time")

type User {
  id: ID!
  email: String!
  createdAt: DateTime!
  orders(first: Int = 20, after: String, status: OrderStatus): [Order!]!
}
```

**Object types** are named collections of fields. **Fields take arguments**, arguments are typed with *input* types, may have default values, and may be `@deprecated(reason: "...")` — deprecation on arguments and input fields was added later than on fields/enum values and is supported in `graphql-js` 16+.

**Enums** are named string-ish constants. In a query document they are written *bare*: `status: ACTIVE`, never `status: "ACTIVE"`. 🎯 But as a **variable** value they arrive as JSON strings and coerce fine. This asymmetry — literal must be unquoted, variable must be quoted — is the most common "but it works in my client and not in curl" bug in GraphQL.

**Interfaces and unions** are the two abstract types. An interface is a field contract that implementing object types must satisfy (and, since the 2020 spec revision, interfaces may implement other interfaces). A union is a bare "one of these object types", with **no common fields** — you cannot select anything on a union except `__typename` and fields inside a type condition.

```graphql
interface Node  { id: ID! }
interface Actor implements Node { id: ID!, displayName: String! }

type User           implements Actor & Node { id: ID!, displayName: String!, email: String! }
type ServiceAccount implements Actor & Node { id: ID!, displayName: String!, scopes: [String!]! }

union SearchResult = User | Order | Product

type PaymentFailure { code: String!, retryable: Boolean! }
union ChargeResult  = Payment | PaymentFailure
```

**Input object types** are a separate kind. They have no resolvers, no interfaces, no unions, and can only contain input types (scalars, enums, other input objects, wrappers). 🎯 Output objects and input objects live in disjoint universes — this is why you cannot reuse `type User` as an argument and why every schema ends up with `UserInput` twins. Input objects may be recursive, but a *non-null recursive* input field is an infinite structure and `graphql-js` rejects it at schema build. The `@oneOf` input-object directive (exactly one field must be provided) was accepted into the spec draft in 2024 and ships in `graphql-js` 17 / HotChocolate 13+ / graphql-ruby; see section 2 for how to model result unions and polymorphic inputs.

**Wrapper types** are the only structural types: `List` and `NonNull`. They compose, and reading them right-to-left in SDL is how you keep sane:

| SDL | Meaning | Legal values |
|---|---|---|
| `[String]` | nullable list of nullable strings | `null`, `[]`, `["a", null]` |
| `[String]!` | non-null list of nullable strings | `[]`, `["a", null]` — never `null` |
| `[String!]` | nullable list of non-null strings | `null`, `[]`, `["a"]` — never `["a", null]` |
| `[String!]!` | non-null list of non-null strings | `[]`, `["a"]` — nothing else |
| `[[Int!]!]!` | matrix, nothing nullable anywhere | `[[1,2],[3]]` |

📐 `NonNull` cannot wrap `NonNull`; `String!!` is a syntax error. Everything else nests arbitrarily.

Nullability defaults differ wildly by ecosystem, and this is where a polyglot org gets an inconsistent schema:

| Stack | Default for a plain field | Opt out |
|---|---|---|
| SDL / `graphql-js` | **nullable** | add `!` |
| graphql-ruby (class API) | none — `null:` is a required keyword | explicit always |
| Strawberry / Python | `str` → `String!` (**non-null**) | `Optional[str]` |
| async-graphql / Rust | `T` → `T!` (**non-null**) | `Option<T>` |
| HotChocolate 13+ / C# | driven by nullable reference types (**non-null** by default) | `string?` |
| gqlgen / Go | from your SDL | — |

### 1.4 Nullability is the most consequential decision in your schema

Here is the rule that makes or breaks production GraphQL: **when a field resolver throws or returns `null` for a `NonNull` field, the error propagates to the nearest *nullable* ancestor and nulls it.** If there is no nullable ancestor, `data` itself becomes `null`. Executors call this **null bubbling** or **null propagation**, and it is not optional — it is in `CompleteValue`.

Worked example. Schema:

```graphql
type Query { order(id: ID!): Order }
type Order  { id: ID!, placedAt: DateTime!, lines: [OrderLine!]!, customer: User! }
type OrderLine { sku: String!, quantity: Int!, product: Product! }
type Product { id: ID!, name: String! }
```

One product lookup out of twelve fails because the product-catalog service 503s. Trace the bubble: `product: Product!` errors → `Product!` is non-null so the error rises to the enclosing `OrderLine` → the list is `[OrderLine!]!`, so a null element is illegal, so the whole list is invalid → `lines` is `[OrderLine!]!` on `Order`, non-null, so the error rises to `Order` → `order: Order` is nullable, so it stops there.

```json
{
  "data": { "order": null },
  "errors": [{
    "message": "Product catalog unavailable",
    "path": ["order", "lines", 7, "product"],
    "locations": [{ "line": 9, "column": 9 }],
    "extensions": { "code": "UPSTREAM_UNAVAILABLE" }
  }]
}
```

🔴 **One flaky product lookup destroyed the order header, the customer, and the eleven line items that worked.** The client renders an error page for a transient failure in a thumbnail.

Change one character — `product: Product` — and the blast radius collapses to a single field:

```json
{
  "data": { "order": { "id": "ord_88", "lines": [ /* ... */, { "sku": "SKU-7", "product": null }, /* ... */ ] } },
  "errors": [{ "message": "Product catalog unavailable", "path": ["order","lines",7,"product"] }]
}
```

🎯 The interview-grade statement: **`!` is not a validation constraint, it is a blast-radius declaration.** It says "if this is missing, my parent is meaningless."

Practical rules serious teams converge on:

1. **Non-null the things that are structurally guaranteed**: `id: ID!`, enum discriminators, `__typename`-adjacent fields, and fields backed by a column that is `NOT NULL` *in the same row you already loaded*.
2. **Nullable anything that crosses a network boundary**: another service, a search cluster, a third-party API. Every remote call is a future outage; `!` converts it into a cascading one. In federation this is doubly true (section 5).
3. **List shape: prefer `[T!]!`** — empty list, never null, never holes — *for lists whose elements come from the same fetch as the parent*. Prefer `[T]!` when elements are individually resolved from a flaky source, so one bad element nulls itself instead of the list.
4. **Non-null is a one-way door on output, and the opposite on input.** Output: nullable → non-null is safe for clients (they already handle null); non-null → nullable is breaking. Input arguments: non-null → nullable is safe; nullable → non-null is breaking. Get the direction backwards in a schema-check CI rule and you'll block safe changes and wave through breaking ones.
5. **Mutation payloads should be nullable at the top** so you can return `{ data: { placeOrder: null }, errors: [...] }` instead of nulling the entire response — or better, return a union/result type and never rely on the `errors` array for expected failures (section 2).

**How to debug a bubble at 3am.** Look at `errors[].path` — it names the field that *raised*. Look at `data` — it shows you where the null *landed*. The chain of `!` between those two points is your bug. In `graphql-js`, `GraphQLError.originalError` holds the thrown exception; Apollo Server 4 wraps resolver throws, so use `unwrapResolverError` from `@apollo/server/errors` in `formatError` before you log, or you will log `GraphQLError: Product catalog unavailable` with a useless stack. Yoga's `maskedErrors` will replace your message with `Unexpected error.` in production — configure it deliberately or you'll be debugging blind.

### 1.5 The three root operation types

A schema has up to three entry points, conventionally `Query`, `Mutation`, `Subscription`, but nameable via `schema { query: RootQuery, ... }`. Only `Query` is required.

- **Query**: top-level fields may be executed **in parallel** in any order. `graphql-js` executes them in document order but does not await sequentially — treat ordering as undefined.
- **Mutation**: 🎯 **top-level fields execute *serially*, in document order.** Field 2 does not begin until field 1's value is fully completed. This is the only ordering guarantee in the entire specification. Its scope is *exactly one level deep*: everything nested below a top-level mutation field executes with normal (parallel) query semantics.
- **Subscription**: a subscription operation's selection set must contain **exactly one** root field (`SingleFieldSubscriptions` validation rule). That field returns an event stream; each event is then executed as if it were a query.

```graphql
mutation Checkout($cart: ID!, $card: ID!) {
  reserveInventory(cartId: $cart) { ok }   # runs first, to completion
  chargeCard(cartId: $cart, cardId: $card) { transactionId }  # then this
  sendReceipt(cartId: $cart) { queued }    # then this
}
```

⚠️ This is *not* a transaction. If `chargeCard` fails you have reserved inventory and no rollback. Serial execution buys you ordering, nothing else. And the guarantee evaporates one level down: `chargeCard { refunds { ... } }` sub-fields race normally. Most teams' rule is **one mutation per request**; multi-root mutations look clever and produce unrecoverable partial states.

### 1.6 Documents, operations, variables, fragments and directives

A **document** is a list of executable definitions: operations and fragments. If a document has more than one operation, every one must be named and the request must specify `operationName` — otherwise validation fails (`LoneAnonymousOperation`).

```graphql
query OrderDetail($orderId: ID!, $withHistory: Boolean! = false, $lineLimit: Int = 25) {
  order(id: $orderId) {
    ...OrderHeader
    lines(first: $lineLimit) { ...LineFields }
    history @include(if: $withHistory) { at, event }
    customer {
      name: displayName          # alias
      recentOrders: orders(first: 3, status: DELIVERED) { id }
    }
  }
}

fragment OrderHeader on Order     { id, placedAt, total }
fragment LineFields  on OrderLine { sku, quantity, product { id, name } }
```

**Variables.** Declared on the operation, typed with input types only (`VariablesAreInputTypes`), may carry defaults. Coercion rules worth memorizing:

- A missing variable with a default uses the default. A missing variable with **no** default and a non-null type is a **request error** — 📐 the response has *no* `data` key at all, not `data: null`.
- Explicit `null` for a `String!` variable is an error; *omitting* it is only an error if it has no default. This distinction — `null` vs absent — is how you build partial-update mutations, and it is why `graphql-js` internally distinguishes "not provided" from "provided as null" and most ORM mapping layers get it wrong.
- `Int` accepts JSON integers in 32-bit range. ⚠️ In JavaScript, JSON `1.0` parses to the number `1` and `Number.isInteger(1.0)` is `true`, so `1.0` sails through an `Int` argument. In Python/Java it will be rejected. Do not rely on either behavior.
- `Float` accepts integers. `String` does **not** accept numbers. `ID` accepts strings and integers.
- **List input coercion wraps**: for `[String!]`, the value `"SKU-1"` coerces to `["SKU-1"]`. 🎯 A great feature and a great trap — a bug that sends a scalar instead of a one-element array will never be caught by validation.
- Input objects reject unknown fields (`UniqueInputFieldNames` + coercion), which is how you catch a renamed field in CI.

**Fragments** exist for two reasons: reuse, and *colocation* — Relay and Apollo let a component declare its own data requirements as a fragment, and the framework composes them into one query at build time (section 7). Fragments have a **type condition**; a spread only applies when the runtime type matches. **Inline fragments** are the same thing without a name, and are how you select on unions and interfaces:

```graphql
query Search($q: String!) {
  search(query: $q) {
    __typename
    ... on User    { id, displayName, email }
    ... on Product { id, name, price }
    ... on Order   { id, total, customer { displayName } }
  }
}
```

`__typename` is a meta-field available on every object, interface and union (not at the root of a subscription). 🎯 **Always request `__typename` on abstract types** — it is how every client cache does normalization and how your generated TypeScript discriminated unions get their tag. Apollo Client and urql inject it automatically; hand-written `fetch` clients do not.

**Query directives.** The spec defines exactly two executable directives: `@skip(if: Boolean!)` and `@include(if: Boolean!)`. They are evaluated during `CollectFields`, *before* resolvers run, so a skipped field costs nothing. ⚠️ If both appear and disagree, `@skip` wins (`@skip: true` excludes regardless of `@include`). `@defer` and `@stream` are *not* in a ratified edition as of 2026 (§1.1). Everything else — `@cacheControl`, `@key`, `@live`, `@auth` — is vendor-defined and must be declared in the schema.

**Operation naming discipline.** Name every operation, uniquely, across your whole client codebase. 🎯 Anonymous operations make APM traces useless (every span is `POST /graphql`), break persisted-query allowlists, break per-operation rate limits, and make schema usage reports blind. Apollo Server and Yoga both expose the operation name for tracing; `graphql-eslint`'s `unique-operation-name` and `require-id-when-available` rules enforce this in CI.

### 1.7 The execution algorithm

Four phases, and every production incident maps onto exactly one of them.

**1. Parse.** Source text → AST (`Document` → `OperationDefinition` → `SelectionSet` → `Field`…). Lexer + recursive-descent parser. Failures here are **syntax errors** and are request errors. `graphql-js` `parse()` accepts `maxTokens` (📐 added in 16.6 — set it, e.g. 5,000; the parser is a documented DoS vector because deeply nested selection sets can blow the stack before validation ever runs).

**2. Validate.** The AST is checked against the schema by a set of static rules. This is *the* feature that distinguishes GraphQL from "JSON RPC with a schema": a malformed query is rejected before a single resolver runs. `graphql-js` exports these as `specifiedRules`:

| Rule (grouped) | Catches |
|---|---|
| `ExecutableDefinitions`, `UniqueOperationNames`, `LoneAnonymousOperation`, `SingleFieldSubscriptions` | Document/operation shape; type definitions smuggled into a request; multi-root subscriptions |
| `KnownTypeNames`, `FieldsOnCorrectType`, `ScalarLeafs` | Typos in type/field names; selecting sub-fields on a scalar; failing to select sub-fields on an object |
| `FragmentsOnCompositeTypes`, `UniqueFragmentNames`, `KnownFragmentNames`, `NoUnusedFragments`, `PossibleFragmentSpreads`, `NoFragmentCycles` | Fragment on a scalar; spreading `... on User` inside a `Product` selection (impossible overlap); infinite fragment recursion |
| `KnownArgumentNames`, `UniqueArgumentNames`, `ValuesOfCorrectType`, `ProvidedRequiredArguments`, `UniqueInputFieldNames` | Argument typos, literals of the wrong type, missing required args |
| `UniqueVariableNames`, `NoUndefinedVariables`, `NoUnusedVariables`, `VariablesAreInputTypes`, `VariablesInAllowedPosition` | `$x` used but not declared; a `String` variable passed to a `String!` argument |
| `KnownDirectives`, `UniqueDirectivesPerLocation` | `@include` on a fragment definition; two `@skip` on one field |
| `OverlappingFieldsCanBeMerged` | Two selections with the same response key that would produce conflicting values |
| `MaxIntrospectionDepth` | 📐 Added in `graphql-js` 16.9.0 as a security fix — introspection types are mutually recursive and a hand-written introspection query could previously be made to explode |

🔴 `OverlappingFieldsCanBeMerged` is the one to know: it is **worst-case exponential** in query size, and it was the subject of a real CVE-class DoS in multiple implementations. `graphql-js` memoizes it heavily, but a 10KB adversarial query with hundreds of overlapping fragment spreads can still burn CPU *during validation*, before any depth or complexity limit you wrote in a resolver ever executes. Validation results must be cached by document hash in production (Apollo Server and Yoga both ship a parse/validate LRU; Yoga's `useParserAndValidationCache` is on by default, Apollo's document store defaults to 📐 ~30MiB).

Two rules you usually *add*: `NoSchemaIntrospectionCustomRule` and `NoDeprecatedCustomRule` are exported by `graphql-js` but are deliberately **not** in `specifiedRules`.

**3. Coerce variables** (`CoerceVariableValues`). Failures are request errors, not field errors (§1.8). Apollo Server 4 shipped `status400ForVariableCoercionErrors` to opt into the spec-correct behavior; treat it as on.

**4. Execute.** The spec's own function names, which are worth learning because every executor's stack traces use them:

- **`CollectFields(objectType, selectionSet, variables)`** — walks the selection set, evaluates `@skip`/`@include`, resolves fragment spreads and inline fragments against the runtime type, and returns an ordered map from **response key** (alias or field name) to the list of AST field nodes that share it. This is where aliases become distinct entries and where `id id id` collapses into one.
- **`ExecuteSelectionSet` / `ExecuteGroupedFieldSet`** (renamed in recent drafts) — iterates that ordered map. For a mutation's root set, `serial = true` and it awaits each entry; otherwise entries proceed concurrently.
- **`ExecuteField`** — coerces argument values, calls the resolver with `(source, args, context, info)`, then hands the result to `CompleteValue`.
- **`CompleteValue(fieldType, fields, result, path)`** — the recursive heart:
  - `NonNull(T)` → complete as `T`; if the result is `null`, **raise a field error** (this is the bubble).
  - `null` result → `null`.
  - `List(T)` → iterate; each item completes as `T` with `path` extended by its integer index. Non-iterable result → field error.
  - Leaf (scalar/enum) → call `serialize`; a throw here is a field error. 🎯 This is why `Int` overflow shows up as a *runtime* error deep in a response, not as a type error.
  - Abstract (interface/union) → `ResolveAbstractType` via the type's `resolveType`, or each object type's `isTypeOf`, then recurse.
  - Object → `CollectSubfields` (which *merges* the sub-selection sets of every field node sharing the response key — this is why `order { id } order { total }` yields one object with both) → `ExecuteSelectionSet`.

Two consequences that explain nearly everything downstream. First, **the response shape mirrors the query shape exactly**, including key order: response maps preserve the order in which `CollectFields` first encountered each response key, so the JSON keys come back in document order. Clients can rely on this; JSON parsers in most languages don't preserve it, which is why it rarely matters in practice but does for streaming/patching clients. Second, **each field is resolved independently with no knowledge of its siblings** — which is precisely why the N+1 problem exists and why DataLoader's per-tick batching works (section 3).

### 1.8 The response envelope

A response is a JSON map with at most three keys, and the rules are precise:

- **`data`** — the result. Present unless the request failed *before* execution began. 🎯 `data: null` means execution started and a non-null field at the root bubbled all the way up. **`data` absent entirely** means a request error: parse failure, validation failure, or variable coercion failure. Distinguishing these two is the single best signal for triage — absent `data` is *the client's fault* (or a deploy skew), `data: null` is *your server's fault*.
- **`errors`** — a non-empty list if anything went wrong. Each entry must have `message`; should have `locations` (line/column in the source document) and, for field errors, `path` (a list of field names and list indices from the root). Vendor detail belongs in `extensions` (Apollo puts `code`, e.g. `GRAPHQL_PARSE_FAILED`, `GRAPHQL_VALIDATION_FAILED`, `BAD_USER_INPUT`, `INTERNAL_SERVER_ERROR`, from the `ApolloServerErrorCode` enum). ⚠️ Apollo Server 4 **removed** the v3 error classes (`ApolloError`, `UserInputError`, `AuthenticationError`); you now throw `new GraphQLError(msg, { extensions: { code: 'BAD_USER_INPUT' } })`. Migration guides that tell you otherwise are for v3.
- **`extensions`** — a free-form map, the only spec-blessed vendor extension point. Tracing, cost scores, deprecation warnings, cache hints.

**Partial data is the norm, not the exception.** A response with 90% of `data` populated and two entries in `errors` is well-formed and expected. Clients that do `if (res.errors) throw` discard valid data; clients that ignore `errors` render corrupted UI. Handle both.

**The 200-with-errors problem.** Historically every GraphQL response was HTTP 200 regardless of content, because the original `express-graphql` did that and every client learned to treat non-200 as a network failure. This broke load balancers, alerting, retry middleware and anything counting 5xx. The **GraphQL-over-HTTP spec** fixes it with content negotiation:

| Accept / response media type | Status behavior |
|---|---|
| `application/json` (legacy) | 📐 **200 for everything** including validation errors — required, for backward compatibility |
| `application/graphql-response+json` (new) | **200** if execution began (field errors and all); **400** for request errors — malformed JSON, missing `query`, parse/validation/variable-coercion failures; **405** for a mutation over GET; **415** for a bad request content type |

⚠️ Flipping your server to the new media type will break old clients that hard-fail on 4xx. Roll it out behind client version detection. Yoga follows the spec by default; Apollo Server 4+ negotiates on `Accept`.

### 1.9 Introspection

The schema describes itself through three meta-fields: `__schema` and `__type(name:)` on the query root, and `__typename` anywhere. Behind them sit `__Type`, `__Field`, `__InputValue`, `__EnumValue`, `__Directive`, and the `__TypeKind` enum (`SCALAR OBJECT INTERFACE UNION ENUM INPUT_OBJECT LIST NON_NULL` — note that wrappers are *kinds*, so a type reference is a linked list you unwrap via `ofType`).

```graphql
query TypeShape {
  __type(name: "Order") {
    kind
    fields(includeDeprecated: true) {
      name  isDeprecated  deprecationReason
      type { kind name ofType { kind name ofType { kind name } } }   # unwrap [Order!]!
    }
  }
}
```

Essentially the entire ecosystem is built on this one query: GraphiQL and Apollo Sandbox autocomplete, `graphql-codegen`, `apollo rover graph introspect`, `get-graphql-schema`, Insomnia/Postman schema awareness, `graphql-eslint`, automated mock servers, and schema-diff tools in CI. 🎯 The `introspectionFromSchema` + `buildClientSchema` pair in `graphql-js` round-trips a schema through introspection — that's how tools reconstruct SDL from a live endpoint. Note the round-trip is *lossy*: introspection exposes descriptions, deprecations and directive *definitions*, but **not directive applications** on schema elements, which is exactly why federation composition needs the `_service { sdl }` field instead of plain introspection (section 5).

Introspection is a **discoverability feature, not a security boundary**. Disabling it in production hides the schema from GraphiQL and from your own tooling; it does not stop field-suggestion leakage ("Did you mean `emailAddress`?"), does not stop clairvoyance-style schema reconstruction, and does not make an unauthorized field safe to call. The real controls are authorization and persisted documents (section 6).

### 1.10 GraphQL over HTTP

The request body for POST is a JSON object with four recognized keys: `query` (required; a *document*, despite the name — mutations go here too), `operationName`, `variables`, `extensions`.

```bash
curl https://api.example.com/graphql \
  -H 'content-type: application/json' \
  -H 'accept: application/graphql-response+json' \
  -d '{"query":"query O($id:ID!){order(id:$id){id total}}",
       "operationName":"O","variables":{"id":"ord_88"}}'
```

**GET** puts the same keys in the query string, with `variables` and `extensions` URL-encoded JSON: `/graphql?query=...&operationName=O&variables=%7B%22id%22%3A%22ord_88%22%7D`. 🎯 GET is the *only* way to get CDN and browser caching, which is why automatic persisted queries (APQ) use `GET` + `extensions.persistedQuery.{version:1, sha256Hash}` and fall back to a POST carrying the full document when the server answers `PersistedQueryNotFound`. Servers must reject mutations over GET (405) — otherwise a `<img src>` becomes CSRF. ⚠️ Also reject `content-type: text/plain` and simple-form content types on POST, or you have a CSRF hole via a simple request that skips preflight; Apollo Server 4 enables CSRF prevention by default (requires a preflight-triggering header such as `apollo-require-preflight` or a JSON content type).

**Batching** — sending a JSON *array* of requests — is not in any spec. Apollo Server 4 supports it behind `allowBatchedHttpRequests: true` (📐 default **false**), because a batch is a free complexity multiplier for an attacker; if you need it, cap the array length. And `application/graphql` as a request content type is a dead end — never standardized, dropped from the spec draft. Use `application/json`.

### 1.11 End to end

SDL, a query, the exact response, and a server with no framework at all.

```graphql
# schema.graphql
type Query     { order(id: ID!): Order }
type Order     { id: ID!, total: Float!, status: OrderStatus!, lines: [OrderLine!]!, customer: User! }
type OrderLine { sku: String!, quantity: Int!, product: Product }
type Product   { id: ID!, name: String! }
type User      { id: ID!, displayName: String! }
enum OrderStatus { PENDING PAID SHIPPED DELIVERED CANCELLED }
```

```graphql
query OrderDetail($id: ID!) {
  order(id: $id) {
    id
    status
    lineCount: lines { sku, product { name } }   # alias
    customer { displayName }
  }
}
```

```json
{
  "data": {
    "order": {
      "id": "ord_88",
      "status": "PAID",
      "lineCount": [
        { "sku": "SKU-1", "product": { "name": "Aeron Chair" } },
        { "sku": "SKU-2", "product": null }
      ],
      "customer": { "displayName": "Dana Ruiz" }
    }
  },
  "errors": [
    { "message": "Catalog timeout", "path": ["order", "lineCount", 1, "product"],
      "locations": [{ "line": 5, "column": 29 }] }
  ]
}
```

Note three things in that response: keys are in document order; the alias `lineCount` appears in both `data` and the error `path` (paths use **response keys**, not field names — 🎯 a detail that trips people writing error-mapping middleware); and because `product: Product` is nullable, the failure cost exactly one field.

A server in `graphql` alone — no Apollo, no Yoga — so you can see parse/validate/execute as separate, replaceable steps:

```ts
// server.ts — Node 20+, `npm i graphql` (v16). tsx server.ts
import { createServer } from "node:http";
import {
  buildSchema, parse, validate, execute, specifiedRules,
  getOperationAST, GraphQLError,
} from "graphql";
import { readFileSync } from "node:fs";

const schema = buildSchema(readFileSync("./schema.graphql", "utf8"));

const db: any = {
  orders:   { ord_88: { id: "ord_88", total: 1299.0, status: "PAID", customerId: "u_1" } },
  lines:    { ord_88: [{ sku: "SKU-1", quantity: 1, productId: "p_1" },
                       { sku: "SKU-2", quantity: 2, productId: "p_boom" }] },
  products: { p_1: { id: "p_1", name: "Aeron Chair" } },
  users:    { u_1: { id: "u_1", displayName: "Dana Ruiz" } },
};

// buildSchema gives us no resolvers, so we attach them via rootValue + plain objects,
// relying on graphql-js's defaultFieldResolver for property lookups (a field whose value
// is a function is *called*; anything else is returned as-is).
const rootValue = {
  order: ({ id }: { id: string }) => {
    const o = db.orders[id];
    if (!o) return null;
    return {
      ...o,
      lines: () => db.lines[o.id].map((l: any) => ({
        ...l,
        product: () => db.products[l.productId] ?? (() => {
          throw new GraphQLError("Catalog timeout",
            { extensions: { code: "UPSTREAM_UNAVAILABLE" } });
        })(),
      })),
      customer: () => db.users[o.customerId],
    };
  },
};

const DOC_CACHE = new Map<string, ReturnType<typeof parse>>();

createServer(async (req, res) => {
  const send = (status: number, body: unknown) => {
    res.writeHead(status, { "content-type": "application/graphql-response+json" });
    res.end(JSON.stringify(body));
  };
  if (req.method !== "POST") return send(405, { errors: [{ message: "POST only" }] });

  const chunks: Buffer[] = [];
  for await (const c of req) chunks.push(c as Buffer);
  const { query, variables, operationName } = JSON.parse(Buffer.concat(chunks).toString());
  if (typeof query !== "string") return send(400, { errors: [{ message: "Missing 'query'" }] });

  // 1. PARSE (cached: parsing is pure CPU and identical documents repeat constantly)
  let document = DOC_CACHE.get(query);
  if (!document) {
    try { document = parse(query, { maxTokens: 5000 }); }
    catch (e) { return send(400, { errors: [e] }); }   // request error → no `data` key
    DOC_CACHE.set(query, document);
  }

  // 2. VALIDATE against the schema
  const errors = validate(schema, document, specifiedRules);
  if (errors.length) return send(400, { errors });     // request error → no `data` key

  // 2b. GraphQL-over-HTTP: mutations must not be reachable over GET
  const op = getOperationAST(document, operationName);
  if (!op) return send(400, { errors: [{ message: "Could not determine operation" }] });

  // 3 + 4. COERCE VARIABLES and EXECUTE (v16 takes a single options object)
  const result = await execute({
    schema, document, rootValue, variableValues: variables, operationName,
    contextValue: { requestId: crypto.randomUUID() },
  });

  // Field errors → 200 with partial data. Variable coercion errors → no `data` key → 400.
  return send("data" in result ? 200 : 400, result);
}).listen(4000, () => console.log("http://localhost:4000"));
```

📐 `graphql-js` 16 removed the positional-argument form of `execute`/`subscribe`/`graphql` — if you find `execute(schema, document, root, ctx, vars)` in a tutorial, it is written for v15 or earlier.

Everything a real server adds on top of these 60 lines — a persisted-document lookup before `parse`, a complexity rule appended to `specifiedRules`, a DataLoader instance minted per request into `contextValue`, a `formatError` that unwraps and redacts, an APQ cache, tracing hooks around `execute` — is layered onto exactly these four phases. Frameworks are opinionated wrappers around this loop (section 4); resolvers and the N+1 problem live inside `ExecuteField` (section 3); everything about protecting this loop from hostile input is section 6.


---

## 2. Schema Design & API Modelling

A GraphQL schema is simultaneously a type system, a wire contract, a permissions boundary, a cache key space and a product roadmap. Once a mobile client ships against it you cannot take anything back for the lifetime of that build, and unlike REST there is no `/v2` escape hatch. Every decision in this section is therefore close to permanent, which is why the discipline is all front-loaded.

### 2.1 Your schema is not your ORM

The most common failure mode is the schema generated — mentally or literally — from database tables. It is productive on day one and a tax forever, because the client now reassembles your normalized storage on every screen.

```graphql
# ANTI-PATTERN: the database, exported over HTTP
type Order {
  id: Int!  user_id: Int!  shipping_address_id: Int   # foreign keys, i.e. joins you pushed downstream
  status: Int!            # 0=cart,1=paid,2=shipped,3=refunded. Documented in Notion.
  created_at: String!     # ISO string, sometimes epoch millis, depends on the writer
  total_cents: Int  currency: String
  metadata: JSON          # 40 undocumented keys live here
  order_line_items: [OrderLineItem]
}
```

To render an order confirmation the client must fetch orders, extract `product_id`s, call `product` N times, call `address(id: shipping_address_id)`, map `status: 2` to "Shipped", divide `total_cents` by 100 while guessing the currency's minor-unit exponent (JPY has zero decimals, KWD has three), and parse `created_at` with a regex. Each is a bug reimplemented, differently, on iOS, Android and web.

```graphql
type Order implements Node {
  id: ID!
  number: String!                 # human-facing "ORD-2026-0041827"
  status: OrderStatus!  placedAt: DateTime  total: Money!
  buyer: User!                    # an edge, not a foreign key
  lineItems: [OrderLineItem!]!  shippingAddress: Address
  refundable: Boolean!            # a computed business rule, not a column
}
enum OrderStatus { CART PENDING_PAYMENT PAID SHIPPED DELIVERED REFUNDED CANCELLED }
```

🎯 The tell for a table-shaped schema is `*_id` scalar fields: a foreign key in a GraphQL schema is a missing edge, and removing that join from the client is the entire value proposition of the graph. The second tell is business logic in a client — `refundable: Boolean!` is one boolean on the wire replacing a 30-line rule ("delivered under 30 days ago, not final-sale, not already refunded") that will otherwise drift across three codebases. ⚠️ Every time you expose the *inputs* to a decision rather than the decision, you have exported policy to code you do not deploy. The third tell is `metadata: JSON` (see §2.9). The method that works: start from screens. Take the three highest-traffic views, write the exact query each one wants to issue, then write the types that make those queries expressible. If a screen needs four round trips or client-side arithmetic, the schema is wrong — not the client.

### 2.2 Naming and shape conventions

These are not aesthetics. Codegen, Relay's compiler, normalized caches and linters all assume them; violating them costs you tooling.

| Element | Convention | Example | Counter-example |
|---|---|---|---|
| Type / interface / union / enum | `PascalCase` | `OrderLineItem` | `order_line_item` |
| Field / argument | `camelCase` | `shippingAddress` | `shipping_address` |
| Enum value | `SCREAMING_SNAKE_CASE` | `PENDING_PAYMENT` | `PendingPayment` |
| Query field | the noun you want | `order(id:)`, `orders` | `getOrder`, `fetchOrders` |
| Mutation | `verbNoun`, business intent | `cancelOrder` | `updateOrder`, `orderUpdate` |
| Input / payload type | `<Mutation>Input` / `Payload` | `CancelOrderInput` | `OrderCancelArgs` |
| Connection | `<Type>Connection` | `OrderConnection` | `OrderList`, `OrderPage` |
| Boolean | reads as a claim | `isArchived`, `canRefund` | `archived_flag` |

Two rules people break constantly. **No type-name prefixes on fields:** `Order.orderStatus` is redundant, you are already inside `Order`. **No verb prefixes on query fields:** every query field is a "get" by definition, so reserve verbs for mutations where the verb carries information (`cancel` vs `refund` vs `archive` are three business events with different authorization and audit trails). Use a bare list (`tags: [Tag!]!`) only when the set is small, bounded and owned by the parent. 📐 Heuristic: if a collection can exceed ~50 items or is unbounded by domain, it is a connection. ⚠️ The expensive version of this mistake is shipping `User.orders: [Order!]!` in year one and finding in year three that your top account has 400,000 orders — converting a list to a connection is breaking, so you end up with a deprecated `orders` beside `ordersConnection` forever.

Standardize a root `viewer` (or `me`) returning the authenticated principal: it gives clients an unambiguous entry point and makes authorization structural, since `viewer { orders(first: 20) }` cannot leak another tenant's data while `orders(userId:)` invites it. Enforce all of this in CI with `@graphql-eslint/eslint-plugin` (`naming-convention`, `no-typename-prefix`, `strict-id-in-types`, `require-deprecation-reason`) or `graphql-schema-linter`. Conventions that are not machine-checked decay within two quarters.

### 2.3 Nullability doctrine

Non-null is not documentation, it is a runtime error-propagation rule. If a resolver for a `String!` returns null or throws, the executor cannot place null there, so it nulls the **parent** field; if the parent is also non-null it nulls that too, up to the nearest nullable ancestor — possibly `data` itself. 🎯 This is non-null propagation and it is the best interview question in this section: *what happens when a resolver for a `Foo!` field throws?*

Concretely: `Query.orders: [Order!]!` and `Order.seller: Seller!`. One flaky call to the seller service in one of 20 orders nulls `seller`, which bubbles to that `Order`, which the `[Order!]` list cannot hold, which bubbles to `orders`, which is non-null, which bubbles to `data`. 🔴 A single downstream 500 turns a 20-item page into a blank screen; had `seller` been nullable the user would have seen 19 perfect orders and one missing a name.

Rules of thumb. **Non-null** for identity and structural invariants (`id: ID!`, enum status, `createdAt` on an immutable record, all of `PageInfo`). **Non-null** for list containers, because "no orders" is `[]` not `null` — prefer `[Order!]!` over `[Order]` and delete two null checks per item from every client. **Nullable** for anything resolved by a separate system, service or permission check: a field that can fail *independently of its parent* should be nullable, because that nullability is your blast-radius fuse. **Nullable** for genuinely optional domain data (`shippingAddress` on a digital order). Counter-examples worth internalizing: `Query.viewer: User` must be **nullable**, because anonymous requests exist and `User!` forces you to invent a fake user or fail the whole query. `Node.id: ID!` must be **non-null**, because an object without identity is not an object. `Order.total: Money!` is non-null if computed from data you already loaded, and should be nullable if it needs a tax-service call that can time out. 🎯 The question is never "can this be null in the database" — it is "can this fail on its own, and do I want that failure to erase its siblings". ⚠️ Federation raises the stakes: a non-null field owned by subgraph B, requested inside an entity owned by subgraph A, means B's outage nulls A's entity (see section 5).

Debugging at 3am: when a client reports `"data": null` with one error, read `errors[0].path`. That path points at the *originating* field, not the field that ended up null; walk upward through the schema counting `!`s until you find the first nullable ancestor — that is where the damage stopped. Apollo GraphOS traces and Yoga's error logs both preserve `path`; read it before you read a resolver.

📐 The evolution asymmetry, exactly: output `T` → `T!` is **safe**, output `T!` → `T` is **breaking**; input `T!` → `T` is **safe**, input `T` → `T!` is **breaking**. Outputs are covariant, inputs contravariant. When in doubt ship the output nullable — you can strengthen later, never weaken.

### 2.4 Pagination, done properly

#### Offset pagination and why it fails

`orders(limit: 20, offset: 100000)` is trivial and wrong at scale for two independent reasons.

🔴 **Cost.** `OFFSET n` means "produce n rows and throw them away". On a 12M-row `orders` table indexed on `(created_at DESC)`, `LIMIT 20 OFFSET 0` returns in ~0.4 ms; `OFFSET 100000` reads and discards 100,000 index entries and lands around 45–120 ms; `OFFSET 1000000` is over a second. Latency grows linearly with page number while payload stays constant. ⚠️ **Correctness.** The window is a position in a mutating set. Three new orders arriving while the user is on page 1 make page 2 re-show three rows; three deletions skip three rows that are never rendered. On infinite scroll that is duplicate React keys and silently missing records — the "the item I was looking for isn't in the list" bug nobody can reproduce.

#### Cursor (keyset / seek) pagination

A cursor encodes a *position in a sort order*, not an index, so paging becomes a `WHERE` clause served by the same index as the `ORDER BY`:

```sql
-- page N; cursor decoded to (placed_at = $2, id = $3)
SELECT id, placed_at, total_cents, status FROM orders
WHERE buyer_id = $1
  AND (placed_at, id) < ($2, $3)     -- row-value comparison; stays index-friendly
ORDER BY placed_at DESC, id DESC
LIMIT 21;                            -- first + 1: the extra row is how you learn hasNextPage
```

📐 With a composite index on `(buyer_id, placed_at DESC, id DESC)` this is O(page size) at any depth: page 1 and page 50,000 both return in ~0.5 ms. 🎯 The tiebreaker is mandatory — `placed_at` alone is not unique, and two rows written in the same millisecond will make one permanently invisible or permanently duplicated. Always append the primary key to both `ORDER BY` and cursor, and use the row-value form rather than `a < $1 OR (a = $1 AND b < $2)`, which defeats the index on older planners.

#### The Relay Cursor Connections specification

Relay's connection spec is the de facto standard assumed by Apollo Client's `relayStylePagination`, Relay itself, urql's cursor exchanges, Strawberry's `relay.ListConnection`, graphql-ruby's `connection_type`, Hot Chocolate's `[UsePaging]` and async-graphql's `connection::query`. Deviating means writing your own cache handlers.

```graphql
type Query {
  orders(
    first: Int = 20  after: String     # forward: take N after this opaque cursor
    last: Int        before: String    # backward pagination
    status: OrderStatus                # domain args are fine and encouraged
    sortBy: OrderSort = PLACED_AT_DESC
  ): OrderConnection!
}
type OrderConnection { edges: [OrderEdge!]! pageInfo: PageInfo! totalCount: Int }
type OrderEdge {
  node: Order!  cursor: String!
  addedToCollectionAt: DateTime      # relationship data lives on the EDGE, not the node
}
type PageInfo {
  hasNextPage: Boolean! hasPreviousPage: Boolean!
  startCursor: String endCursor: String   # nullable: an empty page has no first or last edge
}
``` Details separating a correct implementation from a plausible one. The spec requires `edges`, not `nodes`; the edge exists so relationship-scoped data (`friendedAt`, `role`, `addedToCollectionAt`) has a home that is not the node — a convenience `nodes: [Order!]!` alongside is fine. 🎯 When paginating forward the spec explicitly permits `hasPreviousPage: false` even when prior items exist, because computing it may be expensive, so a client rendering a "previous" button off that field relies on undefined-ish behaviour. Servers that declare `startCursor: String!` blow up on empty results. `first` and `last` together is an error, not a merge. And 🔴 a connection with no page-size argument means "all 400,000": always ship a default and a hard cap. 📐 100 is the near-universal maximum (GitHub, Shopify, Stripe).

#### Why cursors are opaque

A cursor is a `String` documented as meaningless. That encapsulation is what lets you migrate offset → keyset → snapshot pagination with no schema change, because nobody parsed one. ⚠️ The moment a client decodes a cursor, your storage layout becomes public API.

```ts
type Cursor = { v: 1; sort: 'PLACED_AT_DESC'; placedAt: string; id: string };

export const encodeCursor = (c: Cursor) =>
  Buffer.from(JSON.stringify(c), 'utf8').toString('base64url'); // base64url: no +/= to escape

export function decodeCursor(raw: string, expectedSort: string): Cursor {
  let c: Cursor;
  try { c = JSON.parse(Buffer.from(raw, 'base64url').toString('utf8')); }
  catch { throw new GraphQLError('Malformed cursor', { extensions: { code: 'BAD_USER_INPUT' } }); }
  if (c.v !== 1) throw new GraphQLError('Unsupported cursor version', { extensions: { code: 'BAD_USER_INPUT' } });
  if (c.sort !== expectedSort)                   // changing sortBy must invalidate cursors
    throw new GraphQLError('Cursor does not match the requested sort order',
      { extensions: { code: 'BAD_USER_INPUT' } });
  return c;
}
```

⚠️ Base64 is encoding, not encryption — `atob` reverses it in one line, so never put a tenant id, an unauthorized user id or a token in a cursor. If a forged cursor would become an arbitrary `WHERE` clause (it would), append an HMAC over the payload and verify on decode. 📐 A trap: `graphql-relay-js`'s `connectionFromArray` emits `base64("arrayconnection:" + index)` — offsets wearing a costume, carrying every offset pathology; it is only appropriate for a small array already in memory. The resolver then clamps `first` to your maximum, over-fetches by one, slices, and derives `pageInfo` from the slice: `hasNextPage = rows.length > first`, `hasPreviousPage = after !== null`, `startCursor`/`endCursor` from the first and last surviving edges. (`@pothos/plugin-relay` gives you `builder.node()`, `t.connection()` and `resolveCursorConnection`; Pothos v4 moved those options under a `relay` builder key and omits `clientMutationId` by default, where v3 used `relayOptions`.)

#### Total counts

🔴 `totalCount` looks free and is not. `SELECT count(*) FROM orders WHERE buyer_id = $1` on Postgres is an index-only scan proportional to matching rows — ~1 ms at 200 rows, ~180 ms at 2M, worse under MVCC visibility pressure — and on a search-backed connection it is a second query to Elasticsearch. A feed requesting `totalCount` on every page has doubled pagination cost to render a number nobody reads. So: make it **nullable** so you may decline to compute it, never put it inside `PageInfo` (non-null, therefore always resolved), offer `approximateTotalCount` from `pg_class.reltuples` or an ES estimate when the UI needs "about 12,000 results", and for feeds prefer `hasNextPage` outright. 🎯 The best answer to "how many results are there" is usually "here are the first 20 and there are more."

| Approach | Deep-page cost | Stable under writes | Jump to page N | Use when |
|---|---|---|---|---|
| Offset/limit | O(offset), degrades linearly | ❌ duplicates & skips | ✅ | Admin grids over small tables where a human clicks "page 7" |
| Bare keyset cursor | O(page size) | ✅ | ❌ | Internal APIs no Relay-style client will ever consume |
| Relay Cursor Connections | O(page size) | ✅ | ❌ | Public APIs, normalized caches, anything expected to live 5 years |
| Snapshot cursor (pinned read timestamp, ES `search_after` + PIT) | O(page size) + snapshot retention | ✅ fully consistent | ❌ | Exports, reconciliation, "download all my data" | Offset paging is genuinely acceptable for an internal admin grid over a 50k-row table. It is unacceptable for a public API or infinite scroll. Both in one schema is fine if the names are honest (`ordersConnection` vs `ordersPage`).

### 2.5 Global object identification

```graphql
interface Node { id: ID! }
type Query {
  node(id: ID!): Node
  nodes(ids: [ID!]!): [Node]!    # inner nullable: a missing or unauthorized id yields null
}
```

What this buys is not aesthetic. Normalized caches key on `__typename` + `id` — Apollo Client's `InMemoryCache` (`keyFields`) and urql's Graphcache both do — so if two queries return the same order they must produce the same cache key or the UI holds two divergent copies. Relay's `@refetchable`, `useRefetchableFragment` and store updates all route through `node(id:)`, so without `Node` you cannot use large parts of Relay. And cache invalidation and subscriptions gain a universal address.

```ts
export const toGlobalId = (type: string, id: string) =>
  Buffer.from(`${type}:${id}`, 'utf8').toString('base64url');
export function fromGlobalId(gid: string): { type: string; id: string } {
  const raw = Buffer.from(gid, 'base64url').toString('utf8');
  const i = raw.indexOf(':');              // indexOf, not split — local ids may contain ':'
  if (i < 1) throw new GraphQLError('Invalid id', { extensions: { code: 'BAD_USER_INPUT' } });
  return { type: raw.slice(0, i), id: raw.slice(i + 1) };
}
```

`graphql-relay-js` ships `toGlobalId`/`fromGlobalId`/`nodeDefinitions`; Hot Chocolate has `AddGlobalObjectIdentification()`; graphql-ruby has `global_id_field`. The pitfalls are all real incidents. ⚠️ **Renaming a type invalidates every id you ever issued** — `Order` → `PurchaseOrder` kills bookmarks, deep links and client-persisted ids, so either never rename node types or keep a permanent alias table in `fromGlobalId`. ⚠️ **Base64 is not a security boundary:** sequential integer ids leak volume and enable enumeration, and 🎯 the classic vulnerability is authorizing `Query.order` carefully while leaving `Query.node` open because it "just does a lookup" — `node` must run identical authorization. ⚠️ **Standard base64 emits `+`, `/`, `=`**, which break in URLs; use `base64url` from day one because retrofitting is breaking. ⚠️ **`ID` is a String on the wire but accepts integer literals**, so `node(id: 41823)` coerces to `"41823"`. 🔴 In a federated graph two subgraphs must not mint different global ids for the same entity; decide the scheme before you federate.

Entities with independent identity and lifetime implement `Node`. Value objects — `Money`, an embedded `Address`, `PageInfo`, connection/edge/payload types — do not; they have nothing to refetch, and giving them ids invites clients to cache them as entities.

### 2.6 Mutation design

CRUD mutations push semantics into the client. `updateOrder(input: { status: CANCELLED })` and `updateOrder(input: { status: REFUNDED })` have different authorization, side effects, idempotency and audit requirements but share a resolver, which becomes a switch statement over half your business rules. Model the verbs the domain actually has: `placeOrder`, `cancelOrder`, `requestRefund`, `updateShippingAddress`, `applyDiscountCode`. 🎯 The test: can you write a meaningful audit-log line from the mutation name alone? "User X cancelled order Y" — yes. "User X updated order Y" — useless. The cost is field count; a mature SaaS surface runs 150–400 mutations, and that is fine, because each is small, individually testable and individually authorizable.

```graphql
input CancelOrderInput { orderId: ID!  reason: CancellationReason!  clientRequestId: UUID! }
type CancelOrderPayload {
  order: Order                      # nullable: null when the mutation failed
  deletedOrderId: ID                # for deletes, so caches can evict (Relay's @deleteRecord)
  userErrors: [UserError!]!         # always present, empty on success
}
type UserError { message: String! field: [String!] code: UserErrorCode! }
```

A single `input` argument means variables are one object, so `mutation Cancel($input: CancelOrderInput!)` never changes signature as the input evolves, codegen produces one named type, and adding an optional field is a one-line diff instead of a new argument at every call site — Shopify, GitHub and Stripe's GraphQL surfaces all do this. A payload type rather than a bare entity gives you somewhere to put errors and collateral results: `cancelOrder: Order` has no room for "the refund we created". `clientMutationId: String` is Relay-classic vestigial; omit it.

🎯 **Return everything you mutated, including collateral damage.** The number one cause of "the UI didn't update" is a mutation that changed three entities and returned one. A `PlaceOrderSuccess` should carry `order: Order!`, `orderEdge: OrderEdge!` (so Relay can `@appendEdge` into `viewer.orders`) and `cart: Cart!` (emptied as a side effect — return it or the UI shows stale items). Relay's `@appendEdge` / `@prependEdge` / `@deleteEdge` / `@deleteRecord` (Relay 12+) consume exactly those shapes. Some schemas also expose `query: Query!` on the payload so clients re-select arbitrary state in one round trip; it works, but ⚠️ it makes write cost unbounded and defeats complexity analysis, so apply the same cost limits you apply to `Query`.

Mobile clients retry and networks partition; without an idempotency key a retried `placeOrder` charges twice. Take a client-generated `clientRequestId: UUID!`, then `INSERT INTO mutation_results (client_request_id, actor_id, response) … ON CONFLICT DO NOTHING`, returning the stored response when the insert affects zero rows. 📐 24 hours is the common retention window (Stripe's REST idempotency keys use it); size it to your maximum client retry horizon. ⚠️ Scope the key by actor — a global key namespace lets one tenant poison another's mutation by guessing a UUID.

```graphql
input CancelOrdersInput { orders: [CancelOrderRequest!]!  atomicity: BulkAtomicity! = BEST_EFFORT }
# results: one entry per input, same order, per-item errors. userErrors: request-level only.
type CancelOrdersPayload { results: [CancelOrderResult!]!  userErrors: [UserError!]! }
```

📐 Cap the list — 100 is sane, 1,000 is where you should be offering an async job instead. 🔴 An uncapped bulk mutation is the easiest DoS in any GraphQL API: 100,000 ids is one HTTP request and a 40-minute transaction. Make `atomicity` explicit, because clients cannot infer whether item 47 failing rolls back items 1–46. For genuinely large jobs return a job handle the client polls or subscribes to; Shopify's `bulkOperationRunMutation` is the reference implementation. ⚠️ Root-level mutation fields in one operation execute **serially in document order** (the spec mandates it) while everything below the root runs in parallel — but serial is not transactional, and there is no rollback of `a` when `b` fails. If you need atomicity across two operations, that is one mutation, not two.

### 2.7 Errors as data vs GraphQL errors

The top-level `errors` array is a transport-and-execution channel: untyped (`message` plus a free-form `extensions`), invisible to your generated TypeScript, and used by the executor to report bugs. Putting "this discount code expired" there means your typed client has an untyped hole exactly where the product logic lives.

| Failure | Channel | Rationale |
|---|---|---|
| Discount expired, out of stock, card declined, weak password | **Errors as data** (`userErrors` or a result union) | Expected, enumerable, part of the domain; each needs specific UI |
| Field validation (malformed email, quantity ≤ 0) | **Errors as data**, or eliminate via scalars/enums | Prefer making it unrepresentable in the schema first |
| Not authenticated / not authorized | **GraphQL error**, `UNAUTHENTICATED` / `FORBIDDEN` | Cross-cutting; handled once in a client link, not per-mutation |
| Malformed query, unknown field, bad variable type | **GraphQL error** (you have no choice) | Programmer error, caught in CI |
| Downstream timeout, DB down, unhandled exception | **GraphQL error**, `INTERNAL_SERVER_ERROR`, masked | Exceptional; should page someone; must not leak internals |
| Rate limited / cost limit exceeded | **GraphQL error**, `RATE_LIMITED` + retry hints | Protocol-level |

🎯 One line: **if a product manager wrote a spec sentence for it, it is data; if it wakes an engineer up, it is an error.**

`userErrors: [UserError!]!` is the pragmatic default — it is what Shopify's Admin API uses across thousands of mutations and it evolves painlessly. The stricter alternative forces exhaustive client handling:

```graphql
interface Error { message: String! }
type PlaceOrderSuccess { order: Order! payment: Payment! }
type OutOfStockError implements Error { message: String! unavailable: [OrderLineItem!]! }
type PaymentDeclinedError implements Error { message: String! declineCode: DeclineCode! retryable: Boolean! }
type CartExpiredError implements Error { message: String! expiredAt: DateTime! }
union PlaceOrderResult = PlaceOrderSuccess | OutOfStockError | PaymentDeclinedError | CartExpiredError
```

```graphql
mutation PlaceOrder($input: PlaceOrderInput!) {
  placeOrder(input: $input) {
    __typename
    ... on PlaceOrderSuccess { order { id number status total { formatted } } }
    ... on OutOfStockError { unavailable { product { name } quantity } }
    ... on PaymentDeclinedError { declineCode retryable }
    ... on Error { message }        # forward-compatible fallback for future members
  }
}
```

🎯 That trailing `... on Error { message }` is the whole trick: because every error member implements `Error`, adding `FraudSuspectedError` next quarter still renders a message in old clients instead of an empty object. Without it, adding a union member silently degrades every deployed build. The union's payoff is in codegen — a discriminated union on `__typename` makes an exhaustive `switch` fail to compile when a member appears, which is either exactly what you want (checkout, payments, account deletion) or exactly what you don't (every client must ship before the server can add a case). Choose per-mutation. Either way, **error codes must be an enum, not a `String`** — you get exhaustiveness, introspection, and a schema check that catches an accidental rename. For genuine GraphQL errors, standardize `extensions`:

```ts
throw new GraphQLError('You do not have permission to cancel this order', {
  extensions: { code: 'FORBIDDEN', requiredPermission: 'orders:cancel', traceId: ctx.traceId },
});
```

Apollo Server 4 replaced the AS3 `ApolloError` subclasses (`AuthenticationError`, `ForbiddenError`, `UserInputError`) with plain `GraphQLError` + `extensions.code`, exposing built-ins via `ApolloServerErrorCode` from `@apollo/server/errors`. ⚠️ AS4 masks unexpected errors as `INTERNAL_SERVER_ERROR` in production by default, as does Yoga via `maskedErrors`. If staging shows "Unexpected error", that is the mask, not the bug — go read `originalError` in the server log.

### 2.8 Abstract types: interfaces vs unions

An interface is a contract ("every member has these fields"); a union is a tagged sum ("one of these, with nothing in common").

| Signal | Interface | Union |
|---|---|---|
| Members share fields clients want without narrowing | ✅ | ❌ |
| Members are the same *kind* of thing / a polymorphic entity hierarchy | ✅ | ❌ |
| Members are unrelated shapes sharing a slot (search results, feed items, result-or-error) | ❌ | ✅ |
| A new member must not break old queries | ✅ if they select interface fields | ⚠️ only with an `Error`-style fallback interface |

```graphql
interface Product implements Node { id: ID! name: String! price: Money! availability: Availability! }
type PhysicalProduct implements Product & Node {
  id: ID! name: String! price: Money! availability: Availability!
  weightGrams: Int! dimensions: Dimensions!
}
type DigitalProduct implements Product & Node {
  id: ID! name: String! price: Money! availability: Availability!
  downloadSizeBytes: BigInt! licenseType: LicenseType!
}
union SearchResult = PhysicalProduct | DigitalProduct | Collection | Article | Store
```

📐 Interfaces implementing interfaces (`interface Product implements Node`) landed in the 2021 spec / graphql-js 15.1; tooling that rejects `implements A & B` predates it.

**`__typename` discipline.** It is a non-null meta-field on every object, interface and union; Apollo Client and Graphcache inject it automatically, Relay requires it on abstract types. Always select it when querying an abstract type, and ⚠️ never let a `__typename` change for a given object across its lifetime — a `PhysicalProduct` that becomes a `DigitalProduct` invalidates every normalized cache entry and every client `switch`. If a "type" can change, it is a field (`kind: ProductKind!`), not a type. 🎯 The most common abstract-type bug is a missing `resolveType` (or `isTypeOf`), which graphql-js reports as `Abstract type "Product" must resolve to an Object type at runtime`. Wire it to your discriminator column explicitly rather than duck-typing on which fields happen to be present. ⚠️ Adding a union member or a new interface implementation is *dangerous*, not breaking: old documents still validate, but their inline fragments no longer match, so clients receive `{"__typename":"NewThing"}` and render nothing. Always leave them a branch to hit.

### 2.9 Custom scalars

A custom scalar is three functions and a promise:

```ts
import { GraphQLScalarType, GraphQLError, Kind } from 'graphql';

export const DateTime = new GraphQLScalarType<Date, string>({
  name: 'DateTime',
  description: 'RFC 3339 UTC timestamp, e.g. 2026-07-27T14:03:22.518Z',
  specifiedByURL: 'https://scalars.graphql.org/andimarek/date-time',  // @specifiedBy; graphql-js 16+
  serialize(value) {                       // server -> client, whatever the resolver returned
    if (!(value instanceof Date) || Number.isNaN(value.getTime()))
      throw new GraphQLError('DateTime must serialize a valid Date');
    return value.toISOString();
  },
  parseValue(value) {                      // client -> server via VARIABLES (already JSON-parsed)
    if (typeof value !== 'string') throw new GraphQLError('DateTime must be a string');
    const d = new Date(value);
    if (Number.isNaN(d.getTime())) throw new GraphQLError(`Invalid DateTime: ${value}`);
    return d;
  },
  parseLiteral(ast) {                      // client -> server via a LITERAL in the document text
    if (ast.kind !== Kind.STRING) throw new GraphQLError('DateTime must be a string literal');
    return this.parseValue!(ast.value);    // delegate so the two paths cannot drift
  },
});
```

🎯 Three functions, three call sites, and `parseLiteral` is the one everyone forgets because tests use variables — it only fires when a client hardcodes a value in the query text. 📐 Errors thrown from `parseValue`/`parseLiteral` surface as coercion errors *before* execution begins, so bad input never reaches a resolver. Don't hand-roll these: `graphql-scalars` ships `DateTimeResolver`, `URLResolver`, `EmailAddressResolver`, `UUIDResolver`, `BigIntResolver`, `NonEmptyStringResolver` and dozens more with matching typedefs.

| Scalar | Wire form | Watch out for |
|---|---|---|
| `DateTime` | RFC 3339, always UTC `Z` | `Date`, `DateTime` and `LocalDate` are three scalars; conflating them causes off-by-one-day bugs |
| `Date` | `YYYY-MM-DD` | Sending a birthday as `DateTime` shifts the day for half the planet |
| `URL` | absolute URI | Enforce a scheme allowlist — a `javascript:` URL in a `URL` field is stored XSS |
| `EmailAddress` | string | RFC 5322 is far more permissive than your regex; validate loosely, verify by sending mail |
| `BigInt` / `Long` | **string**, never a number | 📐 JSON numbers are IEEE-754 doubles; `Number.MAX_SAFE_INTEGER` is 9,007,199,254,740,991 (2⁵³−1) |

📐 Built-in `Int` is **signed 32-bit**: −2,147,483,648 to 2,147,483,647. Money in cents therefore overflows at $21,474,836.47, and it overflows by throwing a serialization error mid-response the day an enterprise customer places a $22M order. Built-in `Float` is a double, so currency arithmetic in it is malpractice. Model money as an object type — `type Money { amount: String! currency: CurrencyCode! formatted: String! }` — where `amount` is an exact decimal string, `currency` an ISO 4217 enum and `formatted` is server-rendered for the request locale ("€1.249,99"). 🎯 A scalar is opaque to tooling; an object type is queryable, extensible and self-documenting. Use scalars for atomic values whose internals clients never need; use object types the moment a client wants a *part* of the value. **Why `JSON` is usually a smell.** It defeats every property that justifies GraphQL's complexity: no introspection, no validation, no field-level authorization, no deprecation, no usage metrics, no codegen types, no partial selection, no schema check. 🔴 It is also a payload bomb — clients cannot select a subset, so a 40 KB settings blob rides along on every list item. Legitimate uses: genuinely user-defined key/value bags (Stripe-style customer `metadata`), passthrough of a third-party webhook body you do not own, structured log payloads. Everything else is a type you have not written yet. Every custom scalar is a contract outside the type system, so every consumer must implement it: graphql-codegen needs a `scalars` mapping, JVM clients need a coercer, and tools that only understand built-ins degrade to `String`. `@specifiedBy(url:)` and the community specs at scalars.graphql.org exist to make that survivable. 📐 Budget 6–12 custom scalars for an entire company graph; thirty is a smell.

### 2.10 Input design

Input objects are not output objects: their fields can only be scalars, enums, other input objects and lists thereof — no interfaces, no unions, no arguments. That is why "just reuse the output type" never works and why `AddressInput` sits next to `Address`; sharing would let clients send you computed fields. Put defaults in the schema, not the resolver (`first: Int = 20`, `sortBy: OrderSort = PLACED_AT_DESC`): they are introspectable, they show up in generated docs, and they let a non-null argument be omitted. ⚠️ Changing a default is a silent breaking change — clients that omit the argument get different behaviour with no error and no version bump. Treat it with the ceremony of a field removal.

⚠️ `null` and *absent* are different, and this eats a week of every team's life. `updateShippingAddress(input: { note: null })` means "clear the note"; `input: {}` means "leave it alone". graphql-js preserves the difference (an omitted field is absent from the JS object), so `'note' in input` is the check, not `input.note != null` — but codegen'd TypeScript collapses both into `note?: string | null`. If patch semantics matter, use explicit intent (`clearNote: Boolean`) or `@oneOf`:

```graphql
input ProductLookupInput @oneOf { id: ID  sku: String  slug: String }
type Query { product(by: ProductLookupInput!): Product }
```

Exactly one field must be supplied and it must be non-null; every field must be declared nullable in SDL. 📐 Status as of 2026: `@oneOf` is merged into the spec draft and implemented in graphql-js v17 (still on an alpha/RC line), Hot Chocolate, graphql-java, async-graphql and graphql-ruby. On graphql-js 16 you emulate it — declare the fields nullable and validate "exactly one" in the resolver with `BAD_USER_INPUT`. Do not invent your own directive name for it.

**Where validation belongs**, in priority order. (1) **The type system** — an enum instead of a `String`, a `NonEmptyString` scalar instead of a length check; anything here is enforced before execution, visible in introspection, and costs zero resolver code. (2) **A declarative layer beside the schema** — `graphql-constraint-directive` (`@constraint(minLength: 1, maxLength: 280, pattern: "…")`, implemented as a `mapSchema` transform) or a zod schema at the top of the resolver, for min/max, regex and cross-field rules. (3) **The domain layer** for rules that need data ("this discount applies to this customer's segment", "quantity ≤ available stock"). 🎯 The failure mode is doing (3) in the resolver: the day someone adds a queue consumer or an admin tool, the rule is gone. Resolvers translate and delegate; they are not the last line of defence. **Enormous filter inputs.** The seductive design is a generic `where` DSL — `AND`/`OR`/`NOT` plus 90 generated field filters, as Hasura, PostGraphile and Prisma-style generators produce. Inside a controlled internal environment it is genuinely productive. 🔴 As a public or multi-team API it is a disaster: every query is an unpredictable plan (an `OR` across six unindexed relations is a sequential scan on a 40M-row table), authorization must be enforced row-level inside a generated SQL builder, complexity analysis cannot estimate cost from query shape, and you can never deprecate anything because the filter surface *is* your database schema. You have re-invented "send us SQL" with worse ergonomics and no planner visibility. The disciplined alternative is a small named filter — `status: [OrderStatus!]`, `placedAfter`, `placedBefore`, `minTotal` — where every field maps to an index you have load-tested, so a new filter becomes a design conversation plus a migration. 📐 Past ~15 filter fields you have started building a database engine.

### 2.11 Schema evolution without versioning

GraphQL's answer to `/v2` is: never break, always deprecate, measure usage, remove on a schedule. It works only if you build the machinery.

**Additive change is free.** New types, fields, optional arguments, nullable input fields and mutations cannot break a client, because clients only receive fields they explicitly selected. 🎯 That property — a REST endpoint that adds a field ships it to every consumer, while a GraphQL field nobody selects costs nobody anything — is the deepest structural advantage GraphQL has, and also why your schema *will* reach 4,000 fields, so field-count discipline must come from review rather than from pain.

The taxonomy below is exactly what graphql-js's `findBreakingChanges` / `findDangerousChanges` (in `graphql/utilities`) encode. Run them in CI.

| Change | Class |
|---|---|
| Remove or rename a type, field, enum value, union member | Breaking |
| Output field `T!` → `T`; change a field to an unrelated type (even `Int` → `Float`) | Breaking |
| Output field `T` → `T!`; add a nullable argument; input field `T!` → `T` | Safe |
| Add a non-null argument or input field without a default; input field `T` → `T!` | Breaking |
| Add an enum value | **Dangerous** — exhaustive client switches hit an unhandled case |
| Add a union member or interface implementation | **Dangerous** — old inline fragments silently stop matching |
| Change an argument's default value | **Dangerous** — silent behaviour change for omitting clients |

"Dangerous" means validation still passes and behaviour changes anyway — the worst category, because CI is green and the bug ships.

```graphql
type Order {
  total: Money!
  totalCents: Int! @deprecated(reason: "Use `total`, which carries currency. Removal: 2026-11-01.")
  placedAt: DateTime
  createdAt: DateTime @deprecated(reason: "Renamed to `placedAt`. Removal: 2026-11-01.")
}
```

📐 `@deprecated`'s `reason` defaults to `"No longer supported"`, which tells a client nothing — enforce a real one naming the replacement and a date (`require-deprecation-reason`). 📐 `@deprecated` applies to fields and enum values, and since the 2021 spec revision / graphql-js 16 also to **arguments and input fields**. Deprecated fields are hidden from introspection by default (`includeDeprecated: false`), so tooling steers clients away automatically. Then measure, because a deprecation without usage data is a permanent field. Apollo GraphOS reports per-field, per-client-name execution counts from its trace pipeline; GraphQL Hive does the same from its usage reporter. Both answer "who called `Order.totalCents` in the last 30 days, from which client version" — then you contact the top consumers by name, not by posting in #eng. 📐 A workable SLA: 90 days for internal clients, 180+ for a public API, and "until the oldest supported build is out of the field" for mobile, which can be 12 months.

**Schema checks in CI** are the enforcement layer. `rover graph check` / `rover subgraph check` (Apollo GraphOS) and `hive schema:check` each do two things: a static diff classifying every change, and — critically — an *operation check* validating the proposed schema against real operations observed in production over a recent window. 🎯 The operation check is what makes "breaking" actionable: removing a field nobody executed in 30 days is auto-approved; removing one used by 4,000 daily operations is blocked with the client names attached. `graphql-inspector diff` gives you the static half for free if you are not on a registry.

**Trusted documents change the calculus entirely.** If clients can only execute pre-registered operations (Apollo's `persistedQueries: { ttl: null }`, or `@graphql-yoga/plugin-persisted-operations`), the set of documents that can ever reach your server is a finite artifact in your build system. You can compute which fields are reachable and delete the rest *today*, with certainty rather than a 90-day statistical bet — and arbitrary-query attacks disappear. Mechanics are in sections 6 and 7. **Renaming safely:** add the new field, resolve both from one code path so they cannot drift, deprecate the old one naming the replacement, watch usage, remove. 🔴 Never "rename" by changing a field's meaning in place — a field whose semantics silently changed is worse than a removed field, because nothing errors and every consumer is now quietly wrong. If the meaning changes, the name must change.

### 2.12 Subscriptions design

Subscriptions are a schema-design decision long before a transport decision (transport, `graphql-ws` and scaling belong to section 4). **Subscription** for low-latency server-initiated events where the client is already on screen: order tracking, chat, live auctions, job progress. **Polling** for anything where 5–30 seconds of staleness is fine — a 30-second poll from 10,000 clients is 333 rps against a cache, whereas 10,000 persistent sockets holding server state is a different operational animal. **Webhook** for server-to-server events and anything that must survive the recipient being offline. 🎯 Subscriptions have no durability story by default: a client that reconnects has missed everything in between unless you designed for it.

`orderUpdated(orderId: ID!): Order` is the naive shape and usually wrong — the client cannot tell what changed, so it re-renders everything, and you cannot filter or authorize by change type. Model events instead:

```graphql
type Subscription { orderEvents(orderId: ID!): OrderEvent! }
union OrderEvent = OrderStatusChanged | OrderShipped | OrderRefunded
type OrderShipped {
  order: Order!            # the full current entity: normalized caches merge it for free
  carrier: Carrier!  trackingNumber: String!
  occurredAt: DateTime!
  sequence: BigInt!        # monotonic per stream; clients detect gaps after a reconnect
}
```

🎯 **Send an event, not a diff.** A diff (`{ changedFields: [...], newValues: {...} }`) forces every client to implement patch application, cannot be merged by a normalized cache, and breaks irrecoverably if one message drops. An event carrying the affected entity is idempotent — applying it twice is harmless and a client that missed three messages converges on the next one. `occurredAt` plus a monotonic `sequence` is your entire recovery protocol, at a cost of two fields. ⚠️ Authorization runs at subscribe time and that is not sufficient: the `subscribe` phase executes once, and every subsequent event runs only `resolve`, so a user removed from an organization keeps receiving events until they disconnect. For anything sensitive, re-check authorization per event and publish a revocation event that terminates the stream. 🔴 Long-lived subscriptions also outlive access tokens — decide explicitly whether expiry kills the stream (usually yes), because nothing does it for you. 🔴 Fan-out is multiplicative: 50,000 concurrent viewers each receiving 2 events/second is 100,000 GraphQL executions per second, every one running your resolvers and serializing a payload. The classic blow-up is filtering in the resolver rather than the topic — if every server receives every event and discards 99.9%, you have built an O(clients × events) system. Make the filter both a subscription argument *and* part of the pub/sub topic key (`order:{id}:events`) so the broker routes. 📐 Cap concurrent subscriptions per connection (5–10), per user (20–50) and per server, and set a maximum lifetime that forces resubscription and reauthentication.

### 2.13 Schema modularity and ownership

A single `schema.graphql` is fine to about 1,500 lines and unmanageable after that — not because of parsing, but because of merge conflicts and unclear ownership. Organize by **domain module**, never by GraphQL construct:

```
src/graph/
  orders/    schema.graphql  resolvers.ts  loaders.ts  orders.test.ts
  catalog/   schema.graphql  resolvers.ts
  identity/  schema.graphql  resolvers.ts
  shared/    scalars.graphql  pagination.graphql   # DateTime, Money, Node, PageInfo, Error
```

⚠️ The anti-layout is `types/`, `queries/`, `mutations/`, `resolvers/`: four directories to touch for one feature, and four places for two teams to collide. Modules extend the roots rather than redefining them — `mergeTypeDefs` from `@graphql-tools/merge` plus `loadFilesSync` in SDL-first setups, `builder.queryFields()` / `builder.mutationFields()` per module in Pothos, or `graphql-modules` if you want each module to carry its own DI scope and be forbidden from resolving types it does not declare. Ownership is the point: one module, one `CODEOWNERS` entry, one on-call rotation. 🎯 The moment two teams need to edit the same type's fields for unrelated reasons, you have found either a missing module boundary or the beginning of a federation story. Stay monolithic while the schema fits one deployable owned by one to three teams; move to federation when independent deploy cadence outweighs in-process resolution, when a single type genuinely needs fields from separately-owned services, or when nobody runs the full test suite locally any more. 📐 Below roughly 5 teams and 50k lines of graph code, federation costs more than it saves. Section 5 takes it from here.

### 2.14 A worked schema: order checkout

The domain is a marketplace where buyers order physical and digital products, pay, track fulfilment and request refunds. First the version most teams ship:

```graphql
# ANTI-PATTERN — every line is a permanent decision going wrong
type Query {
  getOrders(userId: Int!, limit: Int, offset: Int): [Order]  # verb prefix; offset paging; unbounded;
                                                             # userId argument = authz by client input
  getOrder(id: Int!): Order                                  # Int id, not global, not Node
}
type Mutation {
  updateOrder(id: Int!, data: JSON!): Order                  # CRUD + JSON + no error channel
  deleteOrder(id: Int!): Boolean                             # a Boolean tells the client nothing
}
# …returning the table-shaped `Order` from §2.1: Int id, String status, Float money, JSON metadata.
```

Now the production version, with the reasoning inline:

```graphql
interface Node { id: ID! }
interface Error { message: String! }
scalar DateTime @specifiedBy(url: "https://scalars.graphql.org/andimarek/date-time")
scalar UUID
type Money { amount: String! currency: CurrencyCode! formatted: String! }

type Order implements Node {
  id: ID!
  number: String!                 # non-null: assigned at creation, immutable, human-facing
  status: OrderStatus!            # enum, non-null: an order always has exactly one status
  placedAt: DateTime              # NULLABLE: a CART has not been placed yet
  buyer: User!                    # non-null edge: an order without a buyer is corrupt data
  lineItems: [OrderLineItem!]!    # bounded by domain (max 200) -> list, not connection
  shippingAddress: Address        # NULLABLE: digital-only orders have none
  payment: Payment                # NULLABLE: separate service; its outage must not null the order
  tax: Money                      # NULLABLE: external tax engine, can time out
  subtotal: Money!
  total: Money!
  refundable: Boolean!            # server-owned rule, not client arithmetic
  events(first: Int = 20, after: String): OrderEventConnection!   # unbounded -> connection
}
enum OrderStatus { CART PENDING_PAYMENT PAID PARTIALLY_FULFILLED FULFILLED CANCELLED REFUNDED }

type OrderLineItem implements Node {
  id: ID!  quantity: Int!  lineTotal: Money!
  product: Product!               # interface: physical | digital | plan
  unitPrice: Money!               # snapshotted AT PURCHASE TIME, never read through product.price
}

type Query {
  node(id: ID!): Node
  viewer: User                    # nullable: anonymous requests are legal
  order(id: ID!): Order           # nullable: not found / not authorized
  orders(first: Int = 20, after: String,          # scoped to viewer — no userId argument
         filter: OrderFilter, sortBy: OrderSort = PLACED_AT_DESC): OrderConnection!
}

type Mutation {
  placeOrder(input: PlaceOrderInput!): PlaceOrderResult!         # union: checkout is high-stakes
  cancelOrder(input: CancelOrderInput!): CancelOrderPayload!     # userErrors: long-tail mutation
  requestRefund(input: RequestRefundInput!): RequestRefundPayload!
}

# clientRequestId is the idempotency key: a retried checkout must not double-charge.
input PlaceOrderInput { cartId: ID!  paymentMethodId: ID!  shippingAddress: AddressInput  clientRequestId: UUID! }

union PlaceOrderResult =
    PlaceOrderSuccess | OutOfStockError | PaymentDeclinedError | CartExpiredError | AddressInvalidError
type PlaceOrderSuccess { order: Order!  orderEdge: OrderEdge!  cart: Cart! }
type CancelOrderPayload { order: Order  userErrors: [UserError!]! }
enum UserErrorCode { NOT_FOUND ALREADY_CANCELLED ALREADY_SHIPPED NOT_CANCELLABLE INVALID_INPUT }

type Subscription { orderEvents(orderId: ID!): OrderEvent! }   # authorized at subscribe AND per event
```

The transferable decisions. **`orders` takes no `userId`** — scope reads by the authenticated principal, because an argument selecting whose data you see is an authorization bug waiting for a curious user. **`payment` and `tax` are nullable while `buyer`, `status` and `total` are not** — the nullable ones cross a service boundary that fails independently, and that single distinction is the difference between a degraded order card and a blank screen. **`unitPrice` is snapshotted on the line item**, because a resolver reading `product.price` retroactively rewrites history on every catalog change; 🎯 this is the most common correctness bug in e-commerce schemas and it is a modelling bug, not a resolver bug. **`lineItems` is a list and `events` is a connection**, decided at design time, before either can hurt. **Checkout returns a union while cancellation returns `userErrors`** — match ceremony to stakes. **Everything with independent identity implements `Node`; `Money`, `PageInfo`, edges and payloads do not.** And growth is planned for: every error implements `Error`, every abstract type is queried with `__typename`, every enum has room, and every filter field maps to an index that already exists.


---

## 3. Resolvers, Execution Internals & the N+1 Problem

A GraphQL schema is a type graph; a GraphQL server is a *tree-walking interpreter* over that graph. Once you internalise that execution is a depth-first walk that calls one function per field per parent object, every performance characteristic, every N+1, and every weird null in your response becomes predictable. This section is about that interpreter.

### 3.1 The resolver contract, exactly

Every field in an object type has an optional `resolve` function with the same four-argument signature. In `graphql-js` it is invoked as `resolveFn(source, args, contextValue, info)`.

```ts
import type { GraphQLResolveInfo } from 'graphql';

type Resolver<TSource, TArgs, TContext, TResult> = (
  source: TSource,        // whatever the PARENT field's resolver returned
  args: TArgs,            // coerced + validated arguments for THIS field
  context: TContext,      // one object per request, identical for every field
  info: GraphQLResolveInfo, // the AST, the schema, and where you are in the tree
) => TResult | Promise<TResult>;
```

🎯 The single most important thing to understand: **`source` is not "the GraphQL object", it is whatever the parent resolver literally returned.** GraphQL has no object identity, no ORM hydration, no proxying. If `Query.order` returns a Postgres row `{ id, customer_id, placed_at }`, then `Order.customer`'s `source` is that raw row — `source.customer_id`, not `source.customer`. The GraphQL type is a *view* over an internal shape you choose. Teams that force their resolvers to return objects "shaped like the schema" throw away the one degree of freedom that makes resolvers cheap: passing a fat internal record down so children can read from it for free.

`args` are already coerced against the argument definitions before your resolver runs (`coerceArgumentValues` in the execution layer): variables substituted, input objects recursively coerced, defaults applied, enums mapped to their internal values, custom scalars run through `parseValue`/`parseLiteral`. 📐 If `args.first` is declared `Int! = 25` you will never see `undefined`, never see a string, and never see `2^31` — the `Int` scalar rejects anything outside signed 32 bits. Validating "is this an Int" inside a resolver is dead code.

### 3.2 The default resolver, and why most fields need no code

Fields without a `resolve` fall back to `defaultFieldResolver`, which is about ten lines:

```js
export const defaultFieldResolver = function (source, args, contextValue, info) {
  if (isObjectLike(source) || typeof source === 'function') {
    const property = source[info.fieldName];
    if (typeof property === 'function') {
      return source[info.fieldName](args, contextValue, info); // `this` === source
    }
    return property;
  }
};
```

Two consequences worth memorising. First, plain property lookup means that in a well-designed schema **80–95% of fields have no resolver at all** — `User.email`, `Order.placedAt`, `Product.priceCents` are all satisfied by the shape the parent already returned. Only fields that cross a boundary (another table, another service, a computation) need code. Second, if the property *is* a function, it is invoked with `(args, context, info)` — the source is `this`, not the first argument. ⚠️ This is why passing class instances with methods as resolver return values half-works and then breaks the moment you convert a method to an arrow-function property, or spread the instance into a plain object (`{...user}` drops prototype methods, and the field silently becomes `null`).

⚠️ The default resolver is also the reason `field_name` vs `fieldName` bugs are silent: `source['placedAt']` on a row with `placed_at` returns `undefined`, which becomes `null`, which is a perfectly valid response for a nullable field. No error, no log. Snake-case databases need either a mapping layer at the edge of your data access, or `graphql-js`'s `fieldResolver` option overridden globally with a camel/snake bridge (fast to write, and a permanent source of confusion — prefer normalising in the data layer).

### 3.3 Return values: what `graphql-js` will accept

A resolver may return: a scalar, an object, `null`/`undefined`, an array, a `Promise`, **any thenable**, an array containing promises, or (for list fields, since `graphql-js` 16) an `AsyncIterable`. The runtime check is duck-typed — `typeof value?.then === 'function'`. 

⚠️ "Any thenable" is a live grenade. A Knex query builder is a thenable. A Mongoose `Query` is a thenable. Returning `db('users').where({id})` without `await` works, which trains people to think it's a value; then someone writes `if (!result.length)` on the builder and gets truthy nonsense, or the builder gets awaited twice and issues two queries.

For lists, `completeListValue` iterates and, if any element is a promise, does the equivalent of `Promise.all` over the completed items — so returning `ids.map(id => loader.load(id))` is idiomatic and fully concurrent. 🎯 Returning an array of promises is usually *better* than `await Promise.all(...)` yourself, because the execution engine also gets to start completing the non-promise elements immediately.

### 3.4 The execution tree

For a query operation, `graphql-js` does roughly this:

1. `collectFields` walks the selection set of the current type, resolving fragment spreads and inline fragments and evaluating `@skip`/`@include`, producing a map **keyed by response key** (the alias, or the field name) to a list of AST nodes.
2. For each entry it calls `executeField`: coerce args → build `info` → call `resolve` inside a `try/catch` → `completeValue`.
3. `completeValue` unwraps `NonNull` (throwing if the value is null), handles lists recursively, `serialize`s leaf types, calls `resolveType` for interfaces/unions, and for object types calls `collectSubfields` and recurses.
4. Sibling fields are **started synchronously in order and awaited together** — the engine builds an object of promises and resolves it in one pass. Depth-first in structure, concurrent in time.

📐 Root-level **mutation** fields are the one exception: `executeFieldsSerially` chains them with a promise reduce, so `mutation { a b c }` runs `a` fully, then `b`, then `c`. Everything *below* a root mutation field is parallel again. This is spec-mandated, and it is the only ordering guarantee GraphQL gives you.

🎯 **A resolver runs once per parent object, per response key.** That sentence is the entire origin of N+1. `collectFields` merges duplicate selections under the same response key, so `user { name name }` calls `User.name` once; but `a: user { name }` and `b: user { name }` are two response keys and therefore two full subtrees, two `Query.user` calls, two `User.name` calls.

Concrete counting. Schema:

```graphql
type Query  { orders(first: Int! = 25): [Order!]! }
type Order  { id: ID!, placedAt: DateTime!, customer: User!, items: [OrderItem!]! }
type OrderItem { quantity: Int!, product: Product! }
type Product { id: ID!, name: String!, priceCents: Int! }
type User   { id: ID!, name: String!, email: String! }
```

```graphql
query Dashboard { orders(first: 25) { id customer { name } items { quantity product { name priceCents } } } }
```

With 25 orders averaging 3 line items, resolver invocations are: `Query.orders` ×1, `Order.id` ×25, `Order.customer` ×25, `Order.items` ×25, `OrderItem.quantity` ×75, `OrderItem.product` ×75, `Product.name` ×75, `Product.priceCents` ×75, `User.name` ×25. **401 resolver calls**, of which 400 come from a query whose text mentions each field exactly once. Field count, not query length, drives cost.

#### Error propagation and nulling out parents

When a resolver throws or rejects, `executeField` catches it, wraps it with `locatedError` (attaching `path` and `locations`), and:

- if the field's type is **nullable**, the field becomes `null`, the error is pushed onto `result.errors`, and *execution of siblings continues*;
- if the field's type is **non-null**, the null cannot be represented, so the error propagates up to the nearest nullable ancestor, which becomes `null` — recursively, up to `data: null` if every ancestor is non-null.

🎯 This is why `[Order!]!` is a hand grenade: one broken order nulls the entire list. `[Order!]` (nullable list of non-null items) still nulls the whole list; only `[Order]` lets a single bad element become `null` while its siblings survive. Nullability is an availability decision, not a typing preference (see section 2 for the modelling side).

📐 At 3am, read `errors[i].path` first. It is the exact response path including list indices — `["orders", 7, "customer", "name"]` tells you *which* order broke, which the message almost never does.

### 3.5 The `info` argument: look-ahead and its price

`info` is `{ fieldName, fieldNodes, returnType, parentType, path, schema, fragments, rootValue, operation, variableValues }`. `path` is a linked list (`{ prev, key, typename }`) — `responsePathAsArray(info.path)` flattens it.

The legitimate uses are narrow and valuable:

**Projection / look-ahead.** Select only the columns the client asked for, and decide up-front whether to `JOIN`.

```ts
import { parseResolveInfo, simplifyParsedResolveInfoFragmentWithType } from 'graphql-parse-resolve-info';

const orders: Resolver = async (_root, args, ctx, info) => {
  const parsed = parseResolveInfo(info)!;
  const { fields } = simplifyParsedResolveInfoFragmentWithType(parsed, info.returnType);
  const columns = ['id']; // always fetch the key
  if (fields.placedAt) columns.push('placed_at');
  if (fields.customer) columns.push('customer_id');   // needed for the child loader
  return ctx.db.selectOrders(columns, {
    limit: args.first,
    joinItems: Boolean(fields.items),                  // one query instead of two
  });
};
```

⚠️ `parseResolveInfo` is not free and it is not simple: it must resolve fragment spreads, inline fragments on interfaces, `@skip`/`@include` with variables, and duplicated response keys. Rolling your own `info.fieldNodes[0].selectionSet.selections.map(s => s.name.value)` is the classic wrong version — it breaks the first time a client sends a fragment, and it breaks silently by fetching too few columns.

🔴 The real cost of heavy `info` use is maintainability, not CPU. A projection layer couples your SQL to your schema shape: rename a field, add an interface, introduce `@defer`, and the projection quietly drops a column that a downstream resolver needed. The defensible rule: **use `info` to make things faster, never to make them correct.** Every resolver must still work if look-ahead returns nothing useful (i.e. `SELECT *` is always a valid fallback). If a resolver *breaks* when projection is disabled, you have built a query compiler with none of the tests a query compiler needs.

### 3.6 Context: what goes in, what must never go in

The context is created **once per request**, before execution, and handed unchanged to every resolver.

```ts
// Apollo Server 4
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';

interface Ctx {
  viewer: Viewer | null;
  db: Db;                  // pool handle, shared — fine
  loaders: ReturnType<typeof createLoaders>; // per request — mandatory
  traceId: string;
  now: Date;               // one clock per request kills a whole class of flaky tests
}

const server = new ApolloServer<Ctx>({ schema });

await startStandaloneServer(server, {
  context: async ({ req }) => {
    const viewer = await authenticate(req.headers.authorization);
    return {
      viewer,
      db,
      loaders: createLoaders(db, viewer), // NEW OBJECT EVERY REQUEST
      traceId: req.headers['x-trace-id'] as string ?? crypto.randomUUID(),
      now: new Date(),
    };
  },
});
```

Belongs in context: the authenticated principal, per-request DataLoaders, the tracing span/trace id, a DB handle or an open transaction, a request-scoped memo cache, the request clock, feature-flag evaluations resolved once.

Must never be in context: anything constructed at module scope that holds data. Above all, a DataLoader.

```ts
// ☠️ THE BUG. Module scope = process lifetime = shared across all users, forever.
const userLoader = new DataLoader(batchUsers);
const resolvers = { Order: { customer: (o) => userLoader.load(o.customer_id) } };
```

⚠️ Two failure modes, both nasty. (1) **Unbounded memory**: the loader's cache map is per-process and never evicted; it becomes a leak shaped like your users table. (2) **Cross-request staleness and leakage**: a mutation updates user 42, but every subsequent request in that process serves the cached row until restart — and if your batch function scopes rows by the caller's tenant (`where tenant_id = $2`), the first tenant to load key `42` populates the cache for *every* tenant. That is a data-leak CVE, not a performance bug. The whole design of DataLoader assumes a lifetime of one request; its cache is deliberately not an LRU because it is deliberately not long-lived.

⚠️ **Subscriptions break this rule structurally.** With `graphql-ws`, the `context` option is evaluated once per *WebSocket connection*, not per event. A DataLoader placed there lives for the life of the socket — hours. Build subscription context so that loaders are created per emitted event (see 3.14).

### 3.7 N+1, from first principles

Naive resolvers for the schema in 3.4:

```ts
const resolvers = {
  Query:     { orders: (_r, a, { db }) => db.any('select * from orders order by placed_at desc limit $1', [a.first]) },
  Order:     { customer: (o, _a, { db }) => db.one('select * from users where id = $1', [o.customer_id]),
               items:    (o, _a, { db }) => db.any('select * from order_items where order_id = $1', [o.id]) },
  OrderItem: { product:  (i, _a, { db }) => db.one('select * from products where id = $1', [i.product_id]) },
};
```

Query count: `1` (orders) `+ 25` (customer) `+ 25` (items) `+ 75` (product) = **126 SQL statements for one HTTP request.** The general form is `1 + N + N + N*M`.

Now the numbers that matter. Assume a 0.9 ms indexed point lookup including 0.4 ms app↔DB round trip, a connection pool of 20, and 200 requests/second of this one query.

| | Naive | DataLoader |
|---|---|---|
| SQL statements per request | 126 | 4 |
| DB statements/sec at 200 rps | 25,200 | 800 |
| Pool checkouts per request | 126 | 4 |
| p50 latency (pool uncontended) | ~9 ms (7 waves of 20) | ~3.6 ms |
| p99 under load | 400 ms+ (queueing on the pool) | ~8 ms |

🔴 Notice that p50 barely moves. **N+1 is a throughput and tail-latency bug, not a median-latency bug** — which is exactly why it survives code review and staging and detonates in production. The 126 statements are issued concurrently, so on an idle system the request looks fine; on a busy one, 126 pool checkouts per request means the pool is the bottleneck, requests queue, and — the part that gets people fired — the pool is *shared*, so a slow GraphQL endpoint takes down the unrelated REST endpoints in the same process.

🎯 Interview framing: the cause is not "GraphQL is chatty", it is that **a resolver is a function of one parent object and therefore cannot see its siblings.** Every fix works by re-introducing sibling awareness: DataLoader does it in time (defer to the end of the tick and look at all keys), look-ahead does it in space (read the AST and fetch the whole subtree up front).

### 3.8 DataLoader: how the batching actually works

```ts
import DataLoader from 'dataloader';

export const createLoaders = (db: Db) => ({
  userById: new DataLoader<string, User>(async (ids) => {
    const rows = await db.any<User>('select * from users where id = any($1)', [ids as string[]]);
    const byId = new Map(rows.map(r => [r.id, r]));
    return ids.map(id => byId.get(id) ?? new Error(`User ${id} not found`));
  }),
});
```

The scheduling is the part people hand-wave. `.load(key)` does three things: consult the cache map (`cacheKeyFn(key)` → cached `Promise`), otherwise push the key onto the current batch and create a deferred promise, and — if this is the first key of a new batch — schedule the dispatch. The default scheduler in Node is, verbatim in spirit:

```js
Promise.resolve().then(() => process.nextTick(dispatchBatch));
```

🎯 That `Promise.resolve().then(...)` is the whole trick. It enqueues a microtask, so *all* synchronously-reachable `.load()` calls, plus everything the current microtask queue drains into, land in the same batch. Because `graphql-js` starts sibling fields synchronously and only awaits at the end, all 25 `Order.customer` resolvers call `.load()` before the queue drains — one `WHERE id = ANY($1)`.

📐 Defaults worth memorising: `batch: true`, `cache: true`, `maxBatchSize: Infinity`, `cacheKeyFn: key => key` (identity — **object keys are compared by reference**, so `{userId, currency}` keys never hit the cache without a custom `cacheKeyFn`), `cacheMap` = a plain `Map` with no eviction.

Tuning knobs and when they matter:

- `maxBatchSize` — 🔴 with 5,000 keys you generate `WHERE id = ANY($1)` with a 5,000-element array; Postgres plans it fine but network and planner time grow, and some drivers cap bind parameters (📐 the SQL Server / older MySQL practical ceiling is around 2,100 parameters; Postgres caps at 65,535 bind params, which you hit fast when you expand an `IN` list instead of using an array). Set `maxBatchSize: 500` and DataLoader will split into several batch calls dispatched in the same tick.
- `batchScheduleFn` — replace the default to widen the window: `fn => setTimeout(fn, 10)` batches across resolvers that are separated by an `await` on unrelated I/O. Costs a hard 10 ms of latency per batch. Only worth it in front of a genuinely expensive downstream (a per-call-priced third-party API), never in front of your own database.
- `cacheMap: null` disables per-request caching while keeping batching — the right choice inside a mutation where you must see your own writes.

**Errors.** Two distinct paths, and they behave differently:

| Failure | What DataLoader does | Cache after |
|---|---|---|
| Batch function rejects / throws | Every key in the batch rejects with that error | Keys are **cleared** — a retry re-fetches |
| Batch returns an `Error` in slot *i* | Only key *i* rejects | Key *i* stays cached **as a rejected promise** |
| Batch returns wrong-length array | All keys reject with DataLoader's own contract error | n/a |

⚠️ That second row is a real footgun: a transient per-key error (a downstream 503 mapped to an `Error` value) poisons that key for the rest of the request. If you retry, `.clear(key)` first. And ⚠️ returning `null` for a missing row is usually *correct* (a nullable field legitimately becomes `null`); returning an `Error` is correct only when absence is genuinely exceptional. Choose deliberately — the difference shows up in the client as `null` versus a top-level error.

**Priming.** After a list fetch, prime the by-id loader so child resolvers hit cache:

```ts
const orders = await db.any('select * from orders limit $1', [args.first]);
for (const o of orders) ctx.loaders.orderById.prime(o.id, o);
```

📐 `prime` is a **no-op if the key is already cached** — to overwrite you must `clear(key).prime(key, value)`. `prime(key, new Error(...))` primes a rejection.

**Clearing after mutations.** Inside a mutation resolver, after you write, `ctx.loaders.userById.clear(id)` — otherwise the `user` field you return in the mutation payload serves the pre-mutation row loaded earlier in the same request. This is the #1 "my mutation returns stale data" bug.

### 3.9 DataLoader patterns that are not "load by id"

**The order bug.** The batch function must return an array of exactly `keys.length`, **in the same order as `keys`**. `SELECT ... WHERE id = ANY($1)` returns rows in whatever order the planner likes, drops rows for missing ids, and returns *fewer* rows on duplicates. `return rows;` is the single most common DataLoader bug and it manifests as users seeing each other's data — the map-back through a `Map` keyed by id (as in 3.8) is not optional.

**One-to-many** loaders need *grouping*, not lookup, and every key must get an entry even when it has no rows:

```ts
itemsByOrderId: new DataLoader<string, OrderItem[]>(async (orderIds) => {
  const rows = await db.any(
    `select * from order_items where order_id = any($1) order by order_id, line_no`,
    [orderIds as string[]]);
  const grouped = new Map<string, OrderItem[]>(orderIds.map(id => [id, []]));
  for (const r of rows) grouped.get(r.order_id)!.push(r);
  return orderIds.map(id => grouped.get(id)!);   // [] for orders with no items
}),
```

⚠️ You cannot naively paginate a one-to-many batch. `LIMIT 10` applies to the *whole* batched result set, not per parent. The correct shape is a window function:

```sql
select * from (
  select oi.*, row_number() over (partition by order_id order by line_no) as rn
  from order_items where order_id = any($1)
) t where rn <= $2
```

…which is also why "just add a `first:` argument to every connection field" is a much bigger engineering task than it looks (see section 2 for connection modelling).

**Composite keys** need a `cacheKeyFn`, because identity comparison on objects always misses:

```ts
type PriceKey = { productId: string; currency: string };
priceFor: new DataLoader<PriceKey, Money>(
  async (keys) => { /* one query with a VALUES join over (productId, currency) */ },
  { cacheKeyFn: (k) => `${k.productId}|${k.currency}` },
),
```

**Authorization-scoped keys.** If a batch function filters by tenant, the tenant must be part of the loader's construction (per-request, per-viewer) or part of the cache key. Never both patterns in the same codebase — pick one and lint for it.

### 3.10 Beyond DataLoader

DataLoader converts `1 + N + N*M` into "one query per relationship *level*". For the dashboard query that is 4 round trips issued in 3 sequential waves (orders → {customers, items} → products). A single well-written SQL statement would be 1 round trip. Whether that matters depends on your DB RTT and depth.

| Strategy | Round trips (dashboard query) | Resolver purity | Where it wins | Where it hurts |
|---|---|---|---|---|
| Naive per-field | 126 | perfect | prototypes only | everywhere |
| DataLoader | 4 (3 waves) | perfect | default answer; heterogeneous backends; microservices | deep graphs over a high-RTT DB; can't push filters/sorts down |
| Look-ahead projection + `JOIN` at the root | 1–2 | destroyed at the root field | shallow, high-traffic, read-heavy endpoints | schema/SQL coupling; combinatorial branches |
| Query-compiling ORM (Prisma `relationLoadStrategy: "join"`, Drizzle relational queries) | 1–2 | high (declarative `include`) | Postgres-centric teams | ORM must be able to express the filter; opaque plans |
| Whole-query compilers (Hasura, PostGraphile) | 1 | n/a — no resolvers | CRUD-shaped read APIs over one DB | custom business logic lives outside; hard to unify multiple sources |
| Denormalised read model (materialised view, ES/Redis projection) | 1 | perfect | expensive aggregations, feed/dashboard endpoints | eventual consistency, backfills, dual writes |

Notes on the real libraries: **Prisma** batches `findUnique` calls issued in the same tick automatically (its own DataLoader-equivalent), and `relationLoadStrategy: "join"` compiles relations into Postgres `LATERAL` joins instead of separate queries. **`join-monster`** genuinely does compile a GraphQL query into one SQL statement via `@sqlJoin`-style config, but it has been effectively unmaintained since ~2021 — evaluate accordingly rather than reaching for it out of habit. **Root prefetching** (resolve the whole subtree in `Query.orders`, stash it on the returned objects, let default resolvers read it) is the poor man's version and works well for one or two hot endpoints.

🎯 The honest tradeoff: DataLoader preserves *resolver locality* — any field can be reached from any parent and still be efficient, which is what makes a large federated graph tractable (section 5). Query planning gives you the optimal plan for the queries you anticipated. Most mature systems run DataLoader everywhere and hand-optimise the two or three endpoints that carry 80% of traffic.

### 3.11 Errors inside resolvers

Throw, don't return. Returning `null` to signal failure loses the reason; the exception path already carries `path` and `locations` for free. Use `GraphQLError` with a stable `extensions.code`.

```ts
import { GraphQLError } from 'graphql';

throw new GraphQLError('Order not found', {
  extensions: { code: 'NOT_FOUND', http: { status: 404 }, orderId: id },
});
```

📐 The options-bag constructor arrived in `graphql-js` **16.0**; the positional form (`new GraphQLError(msg, nodes, source, positions, path, originalError, extensions)`) is deprecated in 16 and **removed in 17**. Apollo Server 4 **deleted** `ApolloError`, `UserInputError`, `ForbiddenError` and friends from Apollo Server 3 — you now throw `GraphQLError` and read codes from `ApolloServerErrorCode` (`BAD_USER_INPUT`, `GRAPHQL_VALIDATION_FAILED`, `PERSISTED_QUERY_NOT_FOUND`, `INTERNAL_SERVER_ERROR`, …). The `extensions.http` bag is how a resolver influences the HTTP status in AS4.

🎯 `extensions.code` is your **stable client contract**; `message` is for humans and may change. Clients that branch on `message` will break, so give them codes and enforce them with a test that snapshots the code set.

Mapping domain exceptions in one place beats try/catch in every resolver:

```ts
// Apollo Server 4
new ApolloServer({
  schema,
  includeStacktraceInErrorResponses: process.env.NODE_ENV !== 'production',
  formatError(formatted, error) {                       // AS4 passes (formatted, original)
    const original = unwrapResolverError(error);        // from '@apollo/server/errors'
    if (original instanceof InsufficientStockError) {
      return { ...formatted, message: 'Insufficient stock',
               extensions: { code: 'INSUFFICIENT_STOCK', sku: original.sku } };
    }
    if (formatted.extensions?.code === 'INTERNAL_SERVER_ERROR') {
      logger.error({ err: original, path: formatted.path });   // full detail to logs
      return { message: 'Internal server error', extensions: { code: 'INTERNAL_SERVER_ERROR' } };
    }
    return formatted;
  },
});
```

⚠️ `includeStacktraceInErrorResponses` defaults to **on** unless `NODE_ENV` is `production` or `test`. Deploying with an unset `NODE_ENV` ships stack traces — and therefore file paths, dependency versions and sometimes SQL — to every client. GraphQL Yoga takes the safer default: `maskedErrors` is **on** by default and replaces anything that isn't an intentional `GraphQLError` with `"Unexpected error."`; you opt in to detail with `createGraphQLError`. 🎯 A raw driver error reaching the client is a security finding: `pg` errors carry `error.detail` with column values, and `error.query` in some wrappers carries the full statement.

### 3.12 Authorization at the resolver layer

Four approaches, and they are not equivalent:

| Approach | Where the check lives | Coverage guarantee | Cost | Verdict |
|---|---|---|---|---|
| Inline checks in resolvers | Each `resolve` body | None — you must remember | zero overhead | Fine for a handful of fields; unauditable at scale |
| Wrapper / middleware (`graphql-middleware`, `graphql-shield`, Envelop plugins) | Composed around resolvers | Good, if you default-deny | one extra closure + promise per wrapped field 🔴 | Good, but wrapping *every* field is measurable in hot paths |
| Schema directives (`@auth(requires: ADMIN)`, applied via `mapSchema` from `@graphql-tools/utils`) | SDL, enforced by rewriting `field.resolve` | Good; visible in the schema | same as middleware | Readable and greppable; directive logic is hard to unit-test |
| Auth in the data layer (policy objects, an authorised repository, Postgres RLS) | Below every resolver | **Total** — unreachable data is unreachable by construction | usually free (a `WHERE` clause) | 🎯 The defensible architecture |

📐 Note that `SchemaDirectiveVisitor` was removed in `graphql-tools` v7; directive implementations are written with `mapSchema` + `getDirective` today. Pothos users get `@pothos/plugin-scope-auth`, which is type-safe and evaluates scopes once per request; `graphql-ruby`'s `authorized?`/`visible?` hooks and spring-graphql's `@PreAuthorize` are the equivalents elsewhere.

The vulnerability everyone ships at least once:

```graphql
query { order(id: "ord_123") { customer { email phoneNumber paymentMethods { last4 } } } }
```

`Query.order` correctly checks "can the viewer see this order?" — and then `Order.customer` returns the full user row, whose fields have no resolvers at all (default property lookup) and therefore no checks. 🎯 **Authorising the root does not authorise the subtree**, because in a graph every object is reachable from many parents. The same bug appears through Relay's `node(id:)` field, through list fields (`Query.orders` filtered by tenant, but `Order.customer` unfiltered), and through any field that returns an interface.

⚠️ Related, subtler: a resolver that trusts `context.viewer` but obtains its data through a service-account client. The check says "viewer may read order 123"; the fetch says "fetch order 123 as root". Anyone who can influence the id — an IDOR through a global id, a mutation that returns a foreign object — gets full read. Pushing the principal *into* the query (`where tenant_id = $viewerTenant`, or Postgres RLS with `SET LOCAL app.user_id`) makes the whole class impossible, which is the entire argument for data-layer auth.

The practical compromise: enforce in the data layer, and *additionally* default-deny at the schema so that a newly added field is inaccessible until someone annotates it. Ship a test that enumerates every field in the schema and fails on any field with no policy attached — that test catches the next engineer, which is the point.

### 3.13 Performance mechanics: where the time actually goes

Per request, a GraphQL server does: HTTP + JSON body parse → `parse` (source → AST) → `validate` (AST × schema, ~20 rules via a `TypeInfo` visitor) → `execute` → serialise.

📐 Rules of thumb on modern Node for a ~3 KB operation: parse ≈ 0.2–0.6 ms, validate ≈ 1–3 ms (it is the expensive one, and it grows superlinearly with fragment nesting), per-field execution overhead ≈ 2–6 µs (arg coercion, `info` construction, try/catch, and a promise if the resolver is `async`).

Both parse and validate are **pure functions of (document string, schema)** and therefore trivially cacheable:

- Apollo Server 4 ships a `documentStore` — an `InMemoryLRUCache` of roughly 30 MiB by default, keyed by a hash of the document, holding the parsed+validated document. 📐 Cache-hit path skips parse *and* validation entirely. Give it a bounded, shared cache in multi-tenant deployments so one client's unique documents can't evict everyone else's.
- GraphQL Yoga enables `@envelop/parser-cache` and `@envelop/validation-cache` by default.
- Trusted documents / persisted queries make the hit rate ~100% and cap the document set (section 6).

🔴 Where the CPU actually goes at scale, in order: (1) JSON serialisation of the response, (2) validation on cache miss, (3) promise allocation. On #3: marking every resolver `async` when it returns a plain property allocates a promise and a microtask per field. For the 401-call dashboard query that's negligible; for a 50,000-field response it is tens of milliseconds of pure garbage. 🎯 Return values synchronously when you can — `graphql-js` has a fast path for non-promise results and `executeSync` for fully synchronous schemas.

A representative production breakdown for the dashboard query, 25 orders, DataLoader in place:

| Phase | Time | Note |
|---|---|---|
| HTTP + JSON body parse | 1.8 ms | |
| `parse` | 0.0 ms | documentStore hit |
| `validate` | 0.0 ms | documentStore hit |
| Execution overhead (401 fields) | 2.4 ms | ~6 µs/field |
| Resolver I/O (4 batched queries, 3 waves) | 41 ms | ⬅️ 84% |
| Response serialisation (JSON.stringify, 180 KB) | 3.1 ms | |
| gzip | 0.9 ms | |
| **Total** | **49.2 ms** | |

🎯 The spoiler: **GraphQL is not your bottleneck; downstream I/O is.** Every optimisation that matters is a reduction in the number, depth, or latency of downstream calls. Micro-optimising resolver code before you have counted your queries is wasted effort.

**How to debug this at 3am.** Count queries first, always. Set `log_min_duration_statement = 0` on a staging Postgres and count lines per request, or read `pg_stat_statements.calls` deltas around a single operation. Better: instrument permanently — put a counter on your DB wrapper, expose it as `ctx.stats.queries`, and add an Apollo Server plugin (`willSendResponse`) or Envelop plugin that logs `{ operationName, fieldCount, queries, ms }` and warns above a threshold. In CI, assert exact query counts for your top ten operations; that test catches the N+1 a colleague reintroduces by "just adding one field". For CPU, `node --cpu-prof` or `clinic flame` — if `validate`/`TypeInfo` shows up hot, your document cache is missing; if `completeValue` and `JSON.stringify` dominate, your responses are too big, not your resolvers too slow. For per-resolver timing use the OpenTelemetry GraphQL instrumentation, but ⚠️ a span per field means 401 spans for one dashboard request — sample aggressively or restrict spans to fields that do I/O.

### 3.14 Subscriptions: a different execution shape

A subscription root field has **two** functions. `subscribe(source, args, context, info)` must return an `AsyncIterable` (the event stream); `resolve(payload, args, context, info)` maps each emitted event into the field's value. In `graphql-js`, `subscribe()` calls `createSourceEventStream()` to build the iterator, then runs a full `execute()` per event with the payload as `rootValue`. 📐 A subscription operation may select **exactly one** root field — enforced by the `SingleFieldSubscriptions` validation rule.

```ts
import { PubSub, withFilter } from 'graphql-subscriptions';
const pubsub = new PubSub();

const resolvers = {
  Subscription: {
    orderStatusChanged: {
      subscribe: withFilter(
        () => pubsub.asyncIterableIterator(['ORDER_STATUS_CHANGED']),  // v3 name
        (payload, args, ctx) =>
          payload.order.id === args.orderId && ctx.viewer?.canSee(payload.order),
      ),
      resolve: (payload) => payload.order,   // payload -> Order; children resolve normally
    },
  },
  Mutation: {
    shipOrder: async (_r, { id }, { db }) => {
      const order = await db.shipOrder(id);
      await pubsub.publish('ORDER_STATUS_CHANGED', { order });
      return order;
    },
  },
};
```

📐 `graphql-subscriptions` v3 renamed `asyncIterator` to `asyncIterableIterator` (the old name still works but is deprecated). Transport-wise, `graphql-ws` (the `graphql-transport-ws` protocol) is the current standard; `subscriptions-transport-ws` is unmaintained and should not be used in new code. `graphql-sse` is the underrated option: Server-Sent Events survive corporate proxies, need no sticky sessions, and reconnect for free.

⚠️ **In-memory `PubSub` does not survive a second process.** It is an `EventEmitter`. Pod A handles the mutation and publishes; the subscriber is connected to pod B; the event is never delivered. This is not a scaling limit you hit at 10,000 connections — you hit it the moment you run two replicas, and it fails silently as "subscriptions work locally, are flaky in prod". Swap in `graphql-redis-subscriptions`, a Postgres `LISTEN/NOTIFY` backend (📐 `NOTIFY` payloads are capped at 8000 bytes — publish an id, not the object), or Kafka.

⚠️ Redis pub/sub is fire-and-forget: no replay, no acks. A client that reconnects has a gap. If gaps matter, publish only an *invalidation* (`{type: 'ORDER_CHANGED', id}`), have `resolve` re-read current state from the database, and give clients a `since:` argument to backfill on reconnect. And as noted in 3.6: build fresh loaders inside `resolve` (or a fresh child context per event), because the `graphql-ws` `context` is per-connection.

### 3.15 Testing resolvers

You can call a resolver as a function — `await resolvers.Order.customer(orderRow, {}, ctx, {} as any)` — and it is fast and precise. It also tests almost nothing that breaks in production.

Executing an operation against the real schema additionally exercises: argument coercion and defaults, variable validation, enum value mapping, custom scalar `parseValue`/`serialize`, nullability propagation (does a thrown error null the field or the whole list?), `resolveType` for interfaces and unions, fragment handling, directive behaviour, and the exact field names clients will send. 🎯 Nearly every production GraphQL incident lives in that list, not in the resolver body.

```ts
import assert from 'node:assert';
import { ApolloServer } from '@apollo/server';

const server = new ApolloServer({ schema });
const res = await server.executeOperation(
  { query: DASHBOARD, variables: { first: 25 } },
  { contextValue: { viewer, db: testDb, loaders: createLoaders(testDb), now: FIXED_DATE } },
);
assert(res.body.kind === 'single');                  // AS4 discriminated union
assert.equal(res.body.singleResult.errors, undefined);
assert.equal(testDb.queryCount, 4);                  // 🎯 lock the query count in
```

📐 `server.executeOperation` in Apollo Server 4 replaces AS3's `createTestClient` from `apollo-server-testing` (removed), does **not** go through HTTP, and returns a `single`/`incremental` union you must narrow. Yoga is a `fetch` handler, so its equivalent is just `await yoga.fetch('/graphql', { method: 'POST', ... })` — which *does* exercise the HTTP layer, including the GraphQL-over-HTTP content negotiation rules. Use `graphql-http`'s `serverAudit` once per service to prove spec compliance.

The tests worth writing, ranked: (1) query-count assertions on your top operations — the only reliable N+1 regression guard; (2) authorization tests that run the *same operation* as three different viewers and diff the results; (3) error-contract snapshots on `extensions.code` and `path`; (4) a schema-wide sweep that fails on any field lacking an auth policy. Unit tests of individual resolver bodies come last, and mostly for genuinely branchy business logic — which arguably should not have been in a resolver anyway.


---

## 4. Servers, Tooling & Advanced Schema Features

A GraphQL "server" is a much smaller thing than people expect. `graphql-js` — the reference implementation the spec is written against — does not know what HTTP is. It exposes `parse`, `validate`, `execute`, `subscribe` and a schema builder. Everything else you think of as "the GraphQL server" is a thin shell that reads a request body, decides on a context object, calls `execute`, and serializes the result. Internalize that and the entire server landscape stops looking like a religious war and starts looking like a choice of shell.

```ts
import { buildSchema, parse, validate, execute, specifiedRules } from 'graphql';

const schema = buildSchema(`
  type Order { id: ID!, total: Int!, status: OrderStatus! }
  enum OrderStatus { PENDING PAID SHIPPED }
  type Query { order(id: ID!): Order }
`);

const document = parse(`{ order(id: "o_42") { id total status } }`);
const errors = validate(schema, document, specifiedRules);   // static, schema-only
if (errors.length) throw errors[0];

const result = await execute({
  schema, document,
  contextValue: { userId: 'u_7' },
  rootValue: { order: ({ id }) => ({ id, total: 4200, status: 'PAID' }) },
});
```

🎯 That five-line pipeline — parse → validate → execute → serialize — is the whole product. Every server framework in this section is measured by what it lets you *hook* between those steps and what it does with the transport around them.

### 4.1 The server landscape and how to choose

**`graphql-http`** is the spec-conformant HTTP handler, maintained by the same author as `graphql-ws`, and it is the successor to the archived `express-graphql`. It implements the GraphQL-over-HTTP specification and — critically — ships an *audit suite* (`npx graphql-http audit http://localhost:4000/graphql`) that will tell you exactly which clauses of the spec your server violates. ⚠️ Run that audit against your production server once. Most hand-rolled handlers fail 10–20 assertions, usually around status codes, `application/graphql-response+json` negotiation, and GET-with-mutation rejection.

**Apollo Server 4** (`@apollo/server`, late 2022) was a deliberate de-batterying. Gone from the core: built-in file uploads, built-in subscriptions, the bundled `cors`/`body-parser`, `apollo-server-express` as a package. What you get instead is a small `ApolloServer` class plus explicit integrations.

```ts
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';
// or: import { expressMiddleware } from '@apollo/server/express4';

const server = new ApolloServer({
  schema,
  plugins: [costLimitPlugin({ maxCost: 1000 })],
  csrfPrevention: true,            // AS4 default: requires a preflight-forcing header
  allowBatchedHttpRequests: false, // AS4 default: array bodies rejected unless opted in
  introspection: process.env.NODE_ENV !== 'production',
});
const { url } = await startStandaloneServer(server, {
  context: async ({ req }) => ({ user: await authenticate(req.headers.authorization) }),
  listen: { port: 4000 },
});
```

📐 Apollo Server 3 reached end of life in October 2024; if you are still on it you are running unpatched code. The v3→v4 migration is mostly mechanical (`apollo-server-express` → `expressMiddleware`, `context` moves from constructor to the integration, `ApolloError` → `GraphQLError` with `extensions.code`), and Apollo shipped a codemod-ish migration guide. The one genuinely painful part is plugins that reached into `requestContext.context` versus `requestContext.contextValue` and error-formatting code, because `formatError` in v4 receives `(formattedError, originalError)` rather than a mutable `GraphQLError`. Apollo Server 5 (2025) is a maintenance-boundary release — Node 20+, Express 5 support — not a new programming model.

The AS4 plugin model is lifecycle-callback-shaped and returns nested objects:

```ts
const costLimitPlugin = ({ maxCost }: { maxCost: number }) => ({
  async requestDidStart() {
    return {
      async didResolveOperation({ document, request, contextValue }) {
        const cost = (contextValue.cost = estimateCost(document, request.variables));
        if (cost > maxCost) throw new GraphQLError(`Query cost ${cost} exceeds ${maxCost}`, {
          extensions: { code: 'QUERY_TOO_EXPENSIVE', cost, maxCost, http: { status: 400 } },
        });
      },
      async willSendResponse({ response, contextValue }) {
        response.http.headers.set('x-query-cost', String(contextValue.cost));
      },
    };
  },
});
```

**GraphQL Yoga v5** (The Guild) is built on Envelop and the WHATWG Fetch API, which means the same server object runs on Node, Bun, Deno, Cloudflare Workers and AWS Lambda without an adapter zoo. Envelop is the piece worth understanding even if you never ship Yoga: it wraps *the graphql-js functions themselves* rather than the HTTP request, so a plugin can swap the parser, the validator, the schema, the context builder, or `execute` itself.

```ts
import { createYoga } from 'graphql-yoga';
import { useResponseCache } from '@envelop/response-cache';

const useTiming = () => ({
  onExecute({ args }) {
    const start = performance.now();
    return {
      onExecuteDone({ result }) {
        args.contextValue.log.info({
          ms: performance.now() - start, op: args.operationName, errors: result.errors?.length ?? 0,
        });
      },
    };
  },
});

const yoga = createYoga({
  schema, graphqlEndpoint: '/graphql',
  plugins: [useTiming(), useResponseCache({ session: (ctx) => ctx.userId, ttl: 5_000 })],
});
```

🎯 The envelop hook set — `onPluginInit`, `onEnveloped`, `onParse`, `onValidate`, `onContextBuilding`, `onExecute`, `onSubscribe` — is the cleanest published model of the GraphQL request lifecycle. Each hook gets a *before* phase that can short-circuit and an *after* phase that can rewrite the result. Response caching, persisted documents, depth limiting, tracing, and JIT compilation are all implementable as ~40-line plugins against it. Apollo's plugin API cannot swap `execute`; envelop can, which is why `@envelop/response-cache` can return a cached result without ever touching resolvers.

**Mercurius** is the Fastify-native server, and its differentiator is real: it integrates `graphql-jit`, which compiles a query document into a specialized JavaScript function instead of walking the AST per field. 🔴 On field-heavy documents JIT can cut execution CPU by 2–5×, but it costs a compile (single-digit ms for a large document) on first execution — `jit: 1` means "compile after one execution of this document". This is only a win when the same documents repeat, i.e. when you also run persisted operations. Under a long tail of unique ad-hoc queries JIT is a pure loss.

| Server | Runtime story | Plugin model | Subscriptions | Federation | Good at | Watch out |
|---|---|---|---|---|---|---|
| `graphql-http` | Node / Fetch adapters | none (bring your own) | no (pair with `graphql-ws`/`graphql-sse`) | manual | Spec conformance, tiny surface, audit suite | You build caching, tracing, batching yourself |
| Apollo Server 4/5 | Node + framework middleware | lifecycle callbacks | not built in (wire `graphql-ws`) | subgraph via `@apollo/subgraph` | Ecosystem, GraphOS/Studio, mature plugins | Opinionated; plugins can't replace `execute`; v3 muscle memory misleads |
| GraphQL Yoga 5 | Node, Bun, Deno, Workers, Lambda | envelop hooks (wraps graphql-js) | built in (`graphql-ws` + SSE) | subgraph + Hive | Portability, deepest hook model, `@defer`/`@stream` | Smaller enterprise-support story; plugin power invites cleverness |
| Mercurius | Fastify only | Fastify hooks + `graphql-jit` | built in (WS) | its own federation impl | Raw throughput on repeated documents | Fastify lock-in; JIT hurts on unique queries |
| Grafserv (PostGraphile v5) | Node | Grafast plans | yes | supported | Planner-based execution over Postgres | Different mental model (plans, not resolvers) |
| Apollo Router / Cosmo Router | Rust / Go binary | config + coprocessors/WASM | yes | it *is* the gateway | Federation gateway throughput | Not a place to put business logic (see section 5) |

**Serverless** deserves its own warnings. Building a large schema is not free: 🔴 a 2,000-type SDL can cost 200–600 ms to parse and build, so `makeExecutableSchema` must run at module scope, not inside the handler, or you pay it on every cold start. ⚠️ WebSocket subscriptions are structurally incompatible with plain Lambda — you need API Gateway WebSocket APIs with a connection table, or AppSync, or a separate always-on process. 📐 API Gateway's integration timeout is 29 s and Lambda's synchronous response payload cap is 6 MB; a GraphQL aggregation endpoint fanning out to slow services will hit both. And database connections: every warm Lambda holds a pool, so 200 concurrent executions × 5 connections exhausts a 100-connection Postgres instantly — put RDS Proxy or PgBouncer in front, or use HTTP-based data access.

### 4.2 Schema-first versus code-first

Schema-first means the SDL is the source of truth and resolvers are a plain object keyed by type and field:

```ts
import { makeExecutableSchema } from '@graphql-tools/schema';

const typeDefs = /* GraphQL */ `
  type Order { id: ID!, total: Money!, customer: User! }
  type Query { order(id: ID!): Order }`;
const resolvers = {
  Query: { order: (_, { id }, ctx) => ctx.orders.byId(id) },
  Order: { customer: (order, _a, ctx) => ctx.loaders.user.load(order.customerId) },
};
export const schema = makeExecutableSchema({ typeDefs, resolvers });
```

Code-first means you build the schema with a typed API and *emit* SDL as an artifact:

```ts
import SchemaBuilder from '@pothos/core';

const builder = new SchemaBuilder<{ Context: Ctx; Objects: { Order: OrderRow; User: UserRow } }>({});

builder.objectType('Order', {
  fields: (t) => ({
    id: t.exposeID('id'),
    total: t.int({ resolve: (order) => order.total_cents }),   // typed against OrderRow
    customer: t.field({ type: 'User', resolve: (o, _a, ctx) => ctx.loaders.user.load(o.customer_id) }),
  }),
});
```

🎯 The real distinction is not "types" — both can be type-safe — it is **where drift can occur**. Schema-first drifts between SDL and resolver map (a typo in a field name is a runtime `undefined`, not a compile error) unless you generate resolver types. Code-first drifts between the committed SDL artifact and the code (someone renames a field and the API breaks silently for consumers) unless you regenerate and diff SDL in CI.

| Dimension | Schema-first (SDL + resolvers) | Code-first (Pothos/Nexus/TypeGraphQL) |
|---|---|---|
| Type safety without codegen | none — resolver map is `any`-shaped | strong; Pothos infers arg and return types natively |
| With codegen | excellent (`typescript-resolvers` + mappers) | codegen only needed for client operations |
| Schema diff review | trivial — the diff *is* the SDL | requires generated SDL artifact in the repo |
| Refactoring (rename a field) | two places, no compiler help | one place, compiler follows |
| Onboarding / non-TS readers | best — designers, mobile, backend all read SDL | worst — must read TypeScript builders |
| Abstraction over many types (e.g. Relay connections, auth on 200 fields) | copy-paste or SDL templating | a function; this is where code-first wins outright |
| Polyglot / contract-first orgs | natural | awkward |
| Risk | resolver map rot | generated-schema drift |

Other ecosystems land in different places: **gqlgen** (Go) is schema-first *with* codegen and model binding, which is arguably the best of both — you write SDL, it generates interfaces you must implement, and the Go compiler enforces completeness. **Strawberry** (Python) is code-first over dataclasses and type hints; **Ariadne** is schema-first. **HotChocolate** (.NET) supports annotation-, code-, and schema-first in one runtime. **async-graphql** (Rust) is code-first with derive macros and gets a lot of safety from the type system for free. **graphql-ruby** is class-DSL code-first. **Netflix DGS / spring-graphql** (Java) are schema-first with `@SchemaMapping`/`@DgsData` annotations — deliberately, because the schema is a cross-team contract.

**My position:** use code-first (Pothos in TypeScript) when one team owns the schema and you have heavy structural repetition — Relay connections, per-field auth, Prisma-backed CRUD. Use schema-first when the schema is a negotiated contract across teams, languages, or an external audience. In *both* cases, commit the SDL to the repository and fail CI when the generated schema differs from the committed one, and run `graphql-inspector diff` against the deployed schema on every PR. 🎯 The SDL artifact is not an implementation detail; it is your API's public record, and it belongs in code review whether or not a human wrote it.

Nexus is effectively in maintenance; TypeGraphQL's decorator approach requires `reflect-metadata` and is awkward with `isolatedModules`/SWC-style builds. Pothos is the one I would start a new TypeScript graph on today.

### 4.3 End-to-end type safety

Types are worthless if the compiler cannot catch a wrong resolver. Concretely: given `type Order { total: Int! }`, a resolver returning `{ total: "42" }` or forgetting `Order.customer` should be a build failure. Here is how you get there schema-first, with GraphQL Code Generator.

```ts
// codegen.ts
import type { CodegenConfig } from '@graphql-codegen/cli';

const config: CodegenConfig = {
  schema: './schema.graphql',
  generates: {
    './src/generated/resolvers.ts': {
      plugins: ['typescript', 'typescript-resolvers'],
      config: {
        contextType: '../context#Ctx',
        // THE critical option: resolvers return DB rows, not GraphQL types
        mappers: { Order: '../db#OrderRow', User: '../db#UserRow' },
        defaultMapper: 'Partial<{T}>',
        useIndexSignature: true,
        enumsAsTypes: true,
      },
    },
    // TypedDocumentNode-based client types; replaces the old typescript-operations wiring
    './src/generated/': { documents: ['src/**/*.tsx'], preset: 'client' },
  },
};
export default config;
```

The generated resolver types look like this (abridged), and you consume them with `satisfies` so mistakes are fatal:

```ts
// generated/resolvers.ts
export type OrderResolvers<ContextType = Ctx, ParentType = OrderRow> = {
  id?: Resolver<ResolversTypes['ID'], ParentType, ContextType>;
  total?: Resolver<ResolversTypes['Int'], ParentType, ContextType>;
  customer?: Resolver<ResolversTypes['User'], ParentType, ContextType>;
  __isTypeOf?: IsTypeOfResolverFn<ParentType, ContextType>;
};
export type Resolvers<ContextType = Ctx> = { Query?: QueryResolvers<ContextType>; Order?: OrderResolvers<ContextType> };

// resolvers.ts — ctx and args are typed; returning the wrong shape is a compile error
export const resolvers = {
  Query: { order: (_p, { id }, ctx) => ctx.orders.byId(id) },  // Promise<OrderRow | null>
  Order: {
    total: (order) => order.total_cents,               // OrderRow -> Int!, string would fail
    customer: (order, _a, ctx) => ctx.loaders.user.load(order.customer_id),
  },
} satisfies Resolvers;
```

🎯 `mappers` is the setting that separates people who "use codegen" from people who get value from it. Without it, codegen types your resolver's parent as the *GraphQL* `Order` type, which claims `customer: User` is already present on the parent — so every field resolver looks unnecessary and every real DB row looks wrong. With mappers, the parent is `OrderRow` and the compiler correctly demands a resolver for every field the row doesn't literally contain. ⚠️ `defaultMapper: 'Partial<{T}>'` is a common escape hatch that silently disables that enforcement; use explicit mappers for your important types.

On the client side, `TypedDocumentNode` is the trick that makes everything work with zero runtime cost: `codegen` emits a document whose *type parameters* carry the result and variable shapes, and every client (Apollo, urql, `@urql/*`, `graphql-request`, TanStack Query wrappers) reads them.

```ts
import { graphql } from './generated/gql';
const OrderQuery = graphql(`query Order($id: ID!) { order(id: $id) { id total status } }`);
const { data } = useQuery(OrderQuery, { variables: { id } });
// data?.order?.total is number | undefined — inferred, not asserted
```

📐 The alternative worth knowing in 2026 is **gql.tada**, which does the same job with pure TypeScript type-level parsing of the query string — no codegen step, no generated files, at the price of heavier tsserver CPU on large schemas (introspection is cached to a `.d.ts`). On a 1,500-type schema I would still run codegen; on a small one gql.tada's ergonomics win.

Outside TypeScript, **gqlgen** is the gold standard: `gqlgen.yml` binds SDL types to Go structs, and any field the struct doesn't satisfy becomes a method on a generated `Resolver` interface that your code *must* implement or the package won't compile.

```yaml
models:
  Order:
    model: github.com/acme/orders.Order   # struct fields auto-bound by name
    fields:
      customer: { resolver: true }        # force a resolver even if the field exists
```

### 4.4 Directives in depth

There are two entirely different things called "directive" and conflating them causes most directive bugs.

**Executable (query) directives** appear in the operation document and are evaluated *per request* during execution. The spec defines exactly two — `@skip(if:)` and `@include(if:)` — valid on `FIELD`, `FRAGMENT_SPREAD`, and `INLINE_FRAGMENT`. `@defer`/`@stream` are proposed additions. Client libraries add their own that never reach the server: Apollo's `@client` and `@connection`, Relay's `@arguments`, `@refetchable`, `@connection`.

**Type-system (schema) directives** appear in the SDL and annotate schema elements. The spec defines `@deprecated` (on `FIELD_DEFINITION`, `ENUM_VALUE`, and since the October 2021 spec also `ARGUMENT_DEFINITION` and `INPUT_FIELD_DEFINITION`) and `@specifiedBy` (on `SCALAR`, pointing at a URL that defines the scalar's format). `@oneOf` for exactly-one-of input objects has landed in the draft spec and ships in `graphql-js` 17 alphas — check your server before relying on it.

⚠️ **A schema directive does nothing.** It is metadata in the schema AST. `@auth(requires: ADMIN)` in your SDL has zero runtime effect until some code reads the directive and *rewrites the schema*. This surprises people who expect middleware semantics, and it is why the old `SchemaDirectiveVisitor` class (removed in graphql-tools v6 / Apollo Server 3) was replaced by an explicit schema transform:

```ts
import { mapSchema, getDirective, MapperKind } from '@graphql-tools/utils';
import { defaultFieldResolver, GraphQLSchema, GraphQLError } from 'graphql';

export const authDirectiveTypeDefs = /* GraphQL */ `
  enum Role { USER STAFF ADMIN }
  directive @auth(requires: Role! = USER) on OBJECT | FIELD_DEFINITION`;

export function authDirectiveTransformer(schema: GraphQLSchema): GraphQLSchema {
  // Pass 1: collect OBJECT-level requirements up front (see the ordering trap below).
  const onType = new Map<string, string>();
  for (const t of Object.values(schema.getTypeMap())) {
    const d = getDirective(schema, t, 'auth')?.[0];
    if (d) onType.set(t.name, d.requires);
  }
  // Pass 2: wrap the resolver of every field that inherits or declares a requirement.
  return mapSchema(schema, {
    [MapperKind.OBJECT_FIELD]: (fieldConfig, _fieldName, typeName) => {
      const requires = getDirective(schema, fieldConfig, 'auth')?.[0]?.requires ?? onType.get(typeName);
      if (!requires) return fieldConfig;
      const { resolve = defaultFieldResolver } = fieldConfig;
      fieldConfig.resolve = (source, args, ctx, info) => {
        if (!hasRole(ctx.user, requires)) throw new GraphQLError('Forbidden', {
          extensions: { code: 'FORBIDDEN', requires, field: `${typeName}.${info.fieldName}` },
        });
        return resolve(source, args, ctx, info);
      };
      return fieldConfig;
    },
  });
}

export const schema = authDirectiveTransformer(
  makeExecutableSchema({ typeDefs: [authDirectiveTypeDefs, typeDefs], resolvers }),
);
```

🎯 The two-pass structure is not stylistic. `mapSchema` visits fields in schema order, so if you collect object-level `@auth` inside the same `mapSchema` call, types declared *after* the field being visited have not been recorded yet and their fields go unprotected — silently, with no error. This is the single most common way homegrown `@auth` directives fail.

The same transform shape gives you `@upper` (wrap the resolver, uppercase the result), `@rateLimit(limit: 60, duration: 60)` (wrap with a token bucket keyed by `ctx.userId + info.parentType.name + info.fieldName`; `graphql-rate-limit-directive` implements this on top of `rate-limiter-flexible`), `@cost(complexity:)`, and `@length(max:)` on input fields.

🔴 The cost model matters: a directive transform wraps `fieldConfig.resolve`, adding one closure per annotated field per *schema build*, not per request — free at runtime. But an `@auth` that hits Redis is now on the hot path of every one of the 4,000 field resolutions in a large query. Cache authorization decisions in the context object, per request.

**Where directives are the wrong tool.** (1) Authorization policy that needs to be *audited* — 300 `@auth` annotations scattered through SDL cannot be read as a policy; a central policy module keyed by type/field can, and tools like Pothos's `authScopes` plugin or `graphql-shield`'s rule tree make it testable. (2) Anything requiring configuration at runtime — directive arguments are baked into the schema at build time; a `@rateLimit(limit: 60)` cannot be tuned without a deploy. (3) Anything requiring the *result* of another field. (4) Anything where the directive's behaviour must differ between subgraphs — federation composition will fight you (see section 5). Directives are excellent for *declarative, static, per-field metadata* — deprecation, cost hints, federation keys, cache TTLs — and mediocre for logic.

### 4.5 Custom scalars, done properly

A scalar is three functions, and getting any of them wrong produces a class of bug that only shows up with a specific client.

```ts
import { GraphQLScalarType, GraphQLError, Kind } from 'graphql';

export const DateTime = new GraphQLScalarType<Date, string>({
  name: 'DateTime',
  description: 'RFC 3339 date-time string, always UTC.',
  specifiedByURL: 'https://datatracker.ietf.org/doc/html/rfc3339#section-5.6',
  // internal value -> response JSON. Must be total: your DB will hand you garbage one day.
  serialize(value) {
    const d = value instanceof Date ? value : new Date(String(value));
    if (Number.isNaN(d.getTime())) throw new GraphQLError(`DateTime cannot serialize ${value}`);
    return d.toISOString();
  },
  // variable value (already JSON-parsed) -> internal value
  parseValue(value) {
    if (typeof value !== 'string') throw new GraphQLError('DateTime must be a string');
    const d = new Date(value);
    if (Number.isNaN(d.getTime())) throw new GraphQLError(`Invalid DateTime: ${value}`);
    return d;
  },
  // inline literal AST -> internal value. Forgetting this breaks hardcoded literals only.
  parseLiteral(ast) {
    if (ast.kind !== Kind.STRING) throw new GraphQLError('DateTime must be a string literal');
    return this.parseValue!(ast.value);
  },
});
```

⚠️ The classic failure: implementing `parseValue` but not `parseLiteral`. Every test passes because your test client sends variables; then someone writes `orders(since: "2026-01-01T00:00:00Z")` inline in a dashboard and gets a raw string where the resolver expected a `Date`. 📐 In `graphql-js` 17, `parseLiteral` is superseded by `parseConstLiteral`/`coerceInputLiteral`; write both if you intend to straddle versions.

Do not hand-roll the common ones. `graphql-scalars` ships tested implementations of `DateTimeResolver`, `EmailAddressResolver`, `URLResolver`, `UUIDResolver`, `JSONResolver`, `NonEmptyStringResolver`, `PositiveIntResolver`, `BigIntResolver`, `CountryCodeResolver` and dozens more, plus the SDL to go with them — `const resolvers = { DateTime: DateTimeResolver, EmailAddress: EmailAddressResolver }` and you are done.

🎯 Scalars are your cheapest validation layer, and they run *before execution*. Variable coercion happens during the pre-execution phase, so a bad `EmailAddress` variable fails the whole request with no resolver ever running and no partial data — which is what you want for input validation, and importantly is *not* how a `throw` inside a resolver behaves. Push format validation (email, URL, positive integer, currency code) into scalars; keep business validation (this email is already taken) in resolvers where it can return a typed error payload (see section 2's error-modelling discussion).

🔴 The `JSON` scalar is the schema-design equivalent of `any`. It defeats codegen, defeats field-level authorization, defeats cost analysis (an unbounded blob has no complexity), defeats federation composition reasoning, and makes every breaking change invisible to schema diffing. Use it only for genuinely opaque pass-through payloads (webhook bodies, third-party metadata you never read) and never for something you could model.

### 4.6 Subscriptions: transports, auth and scale

📐 There are two WebSocket protocols and their names are cruelly reversed. The legacy library `subscriptions-transport-ws` (unmaintained since ~2020, known unfixed issues) negotiates the WebSocket **subprotocol string `graphql-ws`**. The modern library **`graphql-ws`** negotiates the subprotocol string **`graphql-transport-ws`**. 🎯 If your client connects and hangs with no error, this mismatch is the first thing to check — the socket opens, the subprotocol doesn't match, and nobody speaks. `graphql-ws` supports serving both for migration; do that, then remove the legacy one.

```ts
import { WebSocketServer } from 'ws';
import { useServer } from 'graphql-ws/use/ws';   // v6 path; v5 was 'graphql-ws/lib/use/ws'

const wsServer = new WebSocketServer({ server: httpServer, path: '/graphql' });
useServer({
  schema,
  connectionInitWaitTimeout: 5_000,
  onConnect: async (ctx) => {
    const user = await verify((ctx.connectionParams as any)?.authToken);
    if (!user) return false;                 // -> close 4403 Forbidden
    (ctx.extra as any).user = user;
    return true;
  },
  context: (ctx) => ({ user: (ctx.extra as any).user, loaders: makeLoaders() }),
  onSubscribe: (ctx) => { if (countSubs(ctx) > 50) throw new GraphQLError('Too many subscriptions'); },
}, wsServer, 12_000 /* keepAlive ping interval, ms */);
```

⚠️ **You cannot set headers on a browser `WebSocket`.** The constructor takes a URL and a subprotocol list, nothing else — no `Authorization`. That is why the protocol has a `ConnectionInit` message with a free-form `payload`, and why every client exposes `connectionParams`:

```ts
import { createClient } from 'graphql-ws';
const client = createClient({
  url: 'wss://api.acme.com/graphql',
  connectionParams: async () => ({ authToken: await auth.getFreshAccessToken() }),
  retryAttempts: 10, shouldRetry: () => true,
});
```

Do **not** put the token in the query string as a fallback — it lands in access logs, proxy logs, and browser history. 📐 Protocol close codes to memorize: `4400` bad request, `4401` unauthorized, `4403` forbidden, `4408` connection-init timeout, `4409` subscriber already exists, `4429` too many init requests. ⚠️ A long-lived socket outlives its access token. Either capture the token's `exp` in `onConnect` and close with `4403` when it passes (the client reconnects and re-authenticates via `connectionParams`), or re-verify on each `onSubscribe`. Sockets that authenticate once and live for 12 hours are a real vulnerability, and it is the single most common subscription security bug I see.

📐 **Keepalive versus idle timeouts.** AWS ALB's default idle timeout is 60 s, nginx `proxy_read_timeout` defaults to 60 s, many corporate proxies are 30 s. Your ping interval must be comfortably below the tightest one — 10–15 s is the safe default. Without it, sockets die silently and clients see "connection closed" storms every minute.

**Backpressure** is the failure nobody plans for. `subscribe()` returns an `AsyncIterable`, which is a *pull* interface, but your event source (Redis, Kafka, an EventEmitter) is *push*. If the client is slow — a phone on a train — the naive bridge buffers unboundedly and the process OOMs. 🔴 A single ticker subscription pushing 100 events/s to 5,000 slow clients with a 1 KB payload accumulates 500 MB/s of buffered data. Fix it by bounding: drop-oldest with a "you missed N updates, refetch" signal, coalesce to latest-value-per-key, or sample on an interval. `@repeaterjs/repeater` (which `graphql-yoga` uses internally) gives you explicit buffer strategies; a raw `EventEmitter` bridge gives you none.

**Scaling across processes:** an in-memory `PubSub` works only single-process. `graphql-redis-subscriptions` is the usual next step, but understand what it does — every node receives every message on subscribed channels and filters locally. 🔴 With `withFilter` doing the filtering in Node, 10 nodes × 50,000 events/s means 500,000 deserializations per second across the fleet even if each event matters to one user. Fix it by making the *channel* granular (`order:{id}:status`, not `orders`), so Redis does the routing. For durability and replay (a client reconnects and needs missed events), Redis pub/sub is the wrong substrate — use Redis Streams, Kafka, or NATS JetStream with per-connection cursors.

**When not to use subscriptions at all.** If updates arrive less than once a minute per user and 5–10 s of staleness is acceptable, polling is cheaper on every axis: no connection state, no sticky routing, no reconnect logic, works through every proxy, and the responses are HTTP-cacheable. 🎯 The honest heuristic: subscriptions are worth their operational cost for collaborative editing, live trading/bidding, chat, and long-running job progress. They are not worth it for "the dashboard should feel fresh". Consider also `graphql-sse` (Server-Sent Events over the same GraphQL protocol) — unidirectional, plain HTTP, survives every proxy, auto-reconnects natively. ⚠️ The browser's native `EventSource` also cannot set headers, and HTTP/1.1 caps you at ~6 connections per origin; use a fetch-based SSE client and HTTP/2 and both problems disappear. "Live queries" (Hasura's model, or `@graphql-tools/live-query`) invert the interface — you write a normal query and the server re-pushes when underlying data changes — which is lovely for the client and expensive for the server, since something must map data mutations to affected queries.

### 4.7 Incremental delivery: `@defer` and `@stream`

The idea: return the fast part of a response immediately and stream the slow parts as they resolve.

```graphql
query OrderPage($id: ID!) {
  order(id: $id) {
    id  total  status
    ... on Order @defer(label: "recs") { recommendations { id name } }
    lineItems @stream(initialCount: 10, label: "items") { id sku quantity }
  }
}
```

The wire format is `multipart/mixed; boundary="-"`, each part a JSON chunk. The current (post-2023 revision) shape uses `pending`/`incremental`/`completed` arrays:

```http
Content-Type: multipart/mixed; boundary="-"
---
Content-Type: application/json; charset=utf-8

{"pending":[{"id":"0","path":["order"],"label":"recs"}],
 "data":{"order":{"id":"o_42","total":4200,"status":"PAID","lineItems":[...]}},"hasNext":true}
---
Content-Type: application/json; charset=utf-8

{"incremental":[{"id":"0","data":{"recommendations":[{"id":"p_9","name":"Cable"}]}}],
 "completed":[{"id":"0"}],"hasNext":false}
-----
```

⚠️ That format is *not* what the earliest implementations emitted (the original design sent `{"data":..., "path":[...]}` patches). The payload shape changed between `graphql-js` 17 alphas, so server and client versions are effectively coupled — pin both. **Status as of 2026:** `@defer`/`@stream` are still a spec *proposal*, not part of a ratified spec edition. `graphql-js` 17 (long-running alpha) implements it via `experimentalExecuteIncrementally`; GraphQL Yoga supports `@defer` and `@stream`; Apollo Server and Apollo Router support `@defer` (not `@stream`); Apollo Client supports `@defer` from 3.7/3.8 onward; Relay has supported both for years with its own runtime. Most other server ecosystems have partial or no support.

**When it actually helps.** Only when three things are true: the deferred field is genuinely slow (say 400 ms versus 60 ms for the rest), it is below the fold or non-blocking in the UI, and *nothing in your network path buffers the response*. 🔴 That last condition kills more `@defer` rollouts than anything else — API Gateway REST APIs buffer, many CDN configurations buffer, `compression()` middleware without explicit flushing buffers, and some corporate proxies buffer. If anything buffers, you have paid all the complexity and shipped zero latency improvement; the user sees the same total time. Verify with `curl -N` and watch the chunks arrive with timestamps, not with a browser network tab.

**Verdict:** worth adopting on a *single* well-chosen slow field, behind a feature flag, with a non-deferred fallback query, in a stack where server and client both support the same format revision (realistically Yoga + Apollo Client, or Relay). Not worth a broad rollout in 2026. 🎯 In most codebases, the honest alternative — split the page into two queries, one fast and one slow, and render them independently — gets 90 % of the benefit with none of the protocol risk and works with every cache, CDN and proxy you own.

### 4.8 File uploads

The `graphql-multipart-request-spec` (jaydenseric) encodes a `multipart/form-data` body with three parts: `operations` (the JSON request with `null` placeholders), `map` (which file part goes to which variable path), and the files themselves. Server support comes from `graphql-upload`; Apollo Server 4 removed built-in support and requires wiring `graphqlUploadExpress` yourself. ⚠️ There is a security dimension: `multipart/form-data` is a CORS "simple" content type, so a cross-origin `<form>` POST reaches your endpoint without a preflight. This is exactly why Apollo Server 4 enables `csrfPrevention: true` by default and requires a preflight-forcing header (`Apollo-Require-Preflight` or `X-Apollo-Operation-Name`) on such requests. If you enable uploads, do not disable CSRF prevention to "make it work".

🎯 **Recommendation: don't upload through your GraphQL server.** Use pre-signed URLs to object storage.

```ts
// mutation createUploadUrl(input: { filename: String!, contentType: String!, bytes: Int! }): UploadTicket!
async createUploadUrl(_p, { input }, ctx) {
  assertAllowedType(input.contentType);
  if (input.bytes > 25 * 1024 * 1024) throw new GraphQLError('File too large');
  const key = `uploads/${ctx.user.id}/${crypto.randomUUID()}/${sanitize(input.filename)}`;
  const url = await getSignedUrl(s3, new PutObjectCommand({
    Bucket: 'acme-uploads', Key: key, ContentType: input.contentType,
  }), { expiresIn: 900 });
  return { url, key, expiresAt: new Date(Date.now() + 900_000) };
}
// client PUTs the bytes directly to S3, then: mutation attachInvoice(orderId: ID!, key: String!): Order!
```

The bytes never touch your Node process, so no memory pressure, no request timeouts, no 6 MB Lambda cap; you get resumable/multipart uploads, CDN-adjacent storage, virus scanning as an async S3 event, and your GraphQL layer stays a control plane. 📐 The only case where multipart-through-GraphQL wins is a small internal tool where a 15-minute integration matters more than everything above.

### 4.9 Monolith, stitching, or federation

| Approach | Runtime cost | Team model | Cross-service joins | Best when |
|---|---|---|---|---|
| Monolith graph | none — one process, in-process resolvers | one team, or trunk-based with codeowners | trivial (same process) | < ~8 engineers on the API, or an early product. **Start here.** |
| Schema stitching (`@graphql-tools/stitch`) | gateway parses/plans, delegates via `delegateToSchema`/`batchDelegateToSchema` | gateway team owns the merge config | type merging with explicit `selectionSet`/`key` config in the *gateway* | You do not control the upstream schemas — wrapping third-party or legacy GraphQL APIs, or non-federation servers |
| Federation v2 | gateway/router plans a query plan across subgraphs | each team owns a subgraph and its directives | declarative via `@key`/`@requires`/`@shareable` in the *subgraphs* | Many teams, one product graph, subgraphs you control |

🎯 The structural difference: stitching puts the composition knowledge in the gateway, federation pushes it into the subgraphs. That makes stitching the right answer when you cannot change the upstream (a vendor's GraphQL API, a legacy service in a language with no federation library) and the wrong answer at organizational scale, because the gateway config becomes a bottleneck every team must edit. ⚠️ Do not adopt federation to solve a problem you do not have — a router, schema registry, composition checks and per-subgraph deploy pipelines are a real ongoing cost. Section 5 covers federation properly.

### 4.10 Transport: batching, persisted queries, GET, compression

**Request batching** sends an array of operations in one HTTP body. Apollo Server 4 disables it by default (`allowBatchedHttpRequests: false`) and that default is correct. 🔴 A batch of 50 operations, each individually under your 1,000-point complexity budget, is a single request that does 50,000 points of work — every per-request limit you built is now per-batch and useless. If you enable batching, cap the array length (10 is generous) and apply cost limits to the *sum*. With HTTP/2 multiplexing the original motivation (browser connection limits) is largely gone.

**Automatic Persisted Queries (APQ)** replace the query string with its SHA-256 hash. First time: client sends the hash, server replies `PersistedQueryNotFound`, client resends hash + full query, server caches it. 📐 That is 2 round trips once per document per cache-node, then 1 forever, and it shrinks a 4 KB document to a 64-character hash — which matters enormously if you also want GET. ⚠️ APQ is **not** a security control. The server still accepts and registers arbitrary documents; anyone can push a new query and then use its hash. The security control is **trusted documents** (persisted operations): a build-time manifest of allowed operation hashes, with the server rejecting anything not in the manifest and never accepting a raw query string. That kills introspection abuse, arbitrary-query DoS and most query-shape attacks in one move. Covered in section 6.

**GET for queries** is what makes GraphQL CDN-cacheable at all, because CDNs and browser caches key on URL + `Vary`, and POST is uncacheable by default. The APQ+GET combination looks like `GET /graphql?extensions={"persistedQuery":{"version":1,"sha256Hash":"a3f…c1"}}&variables={"id":"o_42"}` answered with `Cache-Control: public, max-age=60, stale-while-revalidate=300`. 📐 Practical URL length limits: ~2,000 characters is the safe browser/proxy floor, nginx defaults `large_client_header_buffers` to 8 KB total headers, and many CDNs cap at 8 KB. A raw query in a GET will blow past that; hash + variables will not. ⚠️ The GraphQL-over-HTTP spec requires servers to reject mutations sent over GET — if yours doesn't, a `<img src="/graphql?query=mutation...">` is a CSRF vector.

**Content negotiation** is the subtlest part of the GraphQL-over-HTTP spec. The new media type is `application/graphql-response+json`, and with it the server may use HTTP status codes meaningfully: `400` for a document that fails parse/validation, `200` for a successfully-executed operation even if `errors` is non-empty. With legacy `application/json`, everything is `200`. 🎯 The interview-grade point: *field errors never change the status code* — a resolver throwing on `order.customer` still returns `200` with `data.order.customer = null` and an entry in `errors`, because the operation executed. Anything else breaks partial-result semantics. ⚠️ Middleware and API gateways that alert on "5xx rate" will therefore report your GraphQL API as 100 % healthy while every request fails; alert on `errors[].extensions.code` instead (see section 7).

**Compression:** GraphQL responses are repetitive JSON and compress 8–20×. Enable gzip at minimum, brotli if your edge supports it; a 400 KB product-list response becomes ~25 KB. 🔴 But compression middleware buffers by default, which silently breaks `@defer` and SSE — configure explicit flushing or exclude those routes.

### 4.11 Developer tooling

**IDEs.** GraphiQL 2/3 is the reference in-browser IDE and now has a plugin API (the doc explorer and history are themselves plugins); it ships with Yoga and `graphql-http` and can be embedded. Apollo Sandbox/Explorer adds operation collections, variables/headers management, and schema-diff awareness against a registered graph. Altair is the best standalone desktop client (subscriptions, file uploads, pre-request scripts). Insomnia and Postman both do GraphQL competently; Postman's schema awareness lags. HotChocolate ships Banana Cake Pop. ⚠️ Disable GraphiQL and introspection in production, or gate them behind auth — a public introspection endpoint hands an attacker your entire attack surface, and tools like `clairvoyance` reconstruct schemas even when introspection is off, so this is defence in depth, not a fix.

**Editor.** The `GraphQL: Language Feature Support` VS Code extension (and the underlying `graphql-language-service`) gives autocomplete, go-to-definition and validation inside template literals — but only if you have a `graphql.config.ts`/`.graphqlrc` pointing at your schema. That config file is also read by codegen, `@graphql-eslint`, and most CLIs; set it up first, on day one.

**Linting and evolution.** `@graphql-eslint/eslint-plugin` (the successor to the deprecated `eslint-plugin-graphql`) lints both SDL and operations with real schema knowledge — naming conventions, required deprecation reasons, unused fragments, missing `id` selections, alphabetical field ordering. `graphql-schema-linter` is the standalone alternative. **GraphQL Inspector** and `rover graph check` (Apollo) do the thing that matters most: detect breaking changes by diffing the PR's schema against the deployed one, and, when wired to real traffic, tell you *whether any client actually uses the field you're removing*. 🎯 Schema-diff-in-CI plus field-usage data is the single highest-leverage piece of GraphQL tooling you can install. It converts "we can never remove anything" into "we removed 40 fields last quarter with confidence".

**Mocking and schema-driven frontend work.**

```ts
import { addMocksToSchema } from '@graphql-tools/mock';
import { faker } from '@faker-js/faker';

const mocked = addMocksToSchema({
  schema, preserveResolvers: false,
  mocks: {
    Money: () => faker.number.int({ min: 100, max: 500_00 }),
    User: () => ({ email: faker.internet.email(), name: faker.person.fullName() }),
  },
});
```

This is how a frontend team ships against a schema the backend hasn't implemented: agree the SDL, mock it, build both sides in parallel, swap the endpoint. `addMocksToSchema` with a `MockStore` gives consistent identities across queries and mutations that actually mutate the store. On the client side, MSW intercepts at the network layer and is the better choice for component tests.

### 4.12 GraphQL over an existing backend

The dominant real-world deployment is not "GraphQL over a database" — it is GraphQL as an aggregation layer over REST/gRPC services you already have. That works, and it has a specific set of failure modes you must design against.

```ts
import { RESTDataSource } from '@apollo/datasource-rest';

class OrdersAPI extends RESTDataSource {
  override baseURL = 'https://orders.internal/v2/';
  constructor(private token: string, opts) { super(opts); }
  override willSendRequest(_path, req) { req.headers['authorization'] = this.token; }

  // per-request memoized + HTTP-cache aware
  getOrder(id: string) { return this.get<OrderDTO>(`orders/${encodeURIComponent(id)}`); }
  // Always prefer a bulk endpoint if one exists — this is the N+1 fix (section 3)
  getOrdersByIds(ids: readonly string[]) {
    return this.get<OrderDTO[]>('orders', { params: { ids: ids.join(',') } });
  }
}
```

🔴 **Fan-out amplification** is the headline failure. A single innocuous query — 50 orders, each with a customer and 5 line items each with a product — against services with no bulk endpoints is 1 + 50 + 250 + 250 = 551 HTTP calls. At 20 ms each with concurrency 50, that is ~220 ms of pure network and 551× the load your REST tier used to see from that page. Worked the other way: a page that previously made 4 REST calls from the browser now makes 551 internally. DataLoader (section 3) collapses the duplicate-key portion; only bulk endpoints collapse the rest.

⚠️ **Tail latency composes badly.** If each downstream has p99 = 200 ms and your query touches 8 of them serially-ish, your p99 is not 200 ms — it approaches the max of 8 independent draws, so p99 of the aggregate lands near the downstream p99.9. Budget per-downstream timeouts (200–500 ms), return partial data with an error entry rather than failing the whole query, and never let a GraphQL request's timeout exceed the sum of what you'd accept — 🔴 an untimed-out downstream holds a Node request context, its DataLoaders, and everything it references, so slow dependencies turn into memory growth, not just latency. ⚠️ **Retry storms:** If your resolver retries 3× and each downstream also retries, a partial outage becomes a 9× amplified load on a service that is already failing. Use a circuit breaker (`opossum`) per downstream, retry only idempotent GETs, and cap total retries per request.

Other integration paths: **GraphQL Mesh** (now converging with Hive Gateway) generates a graph from OpenAPI/gRPC/SOAP/Postgres sources with declarative transforms — genuinely fast for wrapping legacy, but 🎯 the generated schema mirrors the source's shape, which means you have published your REST API's ergonomics as a GraphQL API and gained nothing but a new failure mode. Always put a hand-written façade schema in front, or use Mesh's `transforms` aggressively. `sofa` runs the other direction, generating REST endpoints from a GraphQL schema — useful when a partner cannot consume GraphQL. And the **BFF** question: one graph shared by web + mobile + partners forces a lowest-common-denominator schema; one BFF per client keeps each schema sharp but duplicates auth, caching and observability. My default is one graph with client-specific *operations* (persisted per client) rather than client-specific *schemas*, and a separate BFF only when a client's needs genuinely diverge (a partner API with different auth and rate limits).

### 4.13 Managed and generated platforms, honestly

**Hasura** (v2, and v3/DDN) and **PostGraphile** (v4; v5 rebuilt on the Grafast planner and Grafserv) generate a GraphQL API from your Postgres schema, including filtering, pagination, aggregation, and — importantly — they compile a GraphQL query into *one SQL query*, which structurally cannot N+1. **Supabase** ships `pg_graphql` in the database itself. **AWS AppSync** is a managed GraphQL endpoint with resolvers written in VTL or (preferably) APPSYNC_JS, managed WebSocket subscriptions, and Merged APIs for composition.

The power is real: time-to-first-working-API is measured in minutes, and the SQL compilation beats hand-written resolvers on any complex nested read. 🔴 The trap is equally real and always the same: **your storage schema becomes your API contract.** Every column name, every join table, every nullable-for-legacy-reasons field is now public and versionless; renaming a column is a breaking API change; adding a computed field means a view or a custom action; and your authorization policy now lives in a second engine (Hasura permissions / RLS) that your application's policy code cannot see or test alongside its own. 🎯 The failure mode is not day one, it is month eighteen, when the API cannot evolve because it is welded to a table layout you also cannot change.

📐 The rule I use: generated-from-database GraphQL is excellent for internal tools, admin panels, prototypes, and read-heavy analytics surfaces where the consumer is you. For a product API with external or long-lived clients, either (a) put a curated, hand-designed schema in front of it (Hasura Remote Schemas / a federation subgraph that owns the public naming), or (b) don't. AppSync's tradeoff is different — the schema is yours, but VTL/JS resolvers are a constrained runtime with poor local testing and debugging, so factor the developer-experience tax in before choosing it for a large graph.

### How to debug this layer at 3am

Work down the pipeline, because each stage has a distinct signature. **Syntax/validation**: response has `errors` with `GRAPHQL_PARSE_FAILED` or `GRAPHQL_VALIDATION_FAILED` and `data` is *absent* — no resolver ran; the client sent a document that doesn't match the deployed schema, so check for a schema/client version skew. **`data` present with nulls**: a resolver threw; find `errors[].path`, then look at whether nullability propagated the null upward (section 1). **Silent wrong values**: suspect a scalar's `parseLiteral`, or a codegen `mappers` config that let a wrong parent shape through. **Directive not firing**: confirm the schema transform is applied to the *final* schema — `printSchema(schema)` shows the SDL, but the wrapped resolver only exists if your transform ran after `makeExecutableSchema` and before the server was constructed; log `schema.getType('Order').getFields().customer.resolve.name`. **Subscription connects then nothing arrives**: check the negotiated subprotocol (`graphql-ws` vs `graphql-transport-ws`) in the browser's network panel WS frames, then check `connectionParams` reached `onConnect`, then check the pub/sub channel name. **`@defer` shows no improvement**: `curl -N -H 'accept: multipart/mixed' ...` and timestamp the chunks; if they all arrive together, something in the path buffers. **Everything is slow and nothing is obviously broken**: turn on `@apollo/server`'s trace plugin or an envelop tracing plugin and look at per-field durations — the answer is almost always fan-out to one downstream (section 3 and section 7 cover the tooling).


---

## 5. Federation & Schema Composition at Scale

### 5.1 The organizational problem, stated honestly

Federation is not a performance technology. It is a **deploy-coupling** technology. Everything it costs you — an extra network hop, a query planner you now have to reason about, a composition step that can fail in CI, a new tier to run on-call — is paid to buy one property: *team A can ship a schema change without team B reviewing, rebuilding, or redeploying anything*.

The monolithic graph breaks down along three axes, in this order. **Deploy coupling** first: one repo, one `schema.graphql`, one deploy — payments needs a hotfix and it ships alongside a half-finished search refactor, so you gate deploys, then batch them weekly, then you have a release train and a change-advisory board. Then the **schema review bottleneck**: the three people who understand the whole graph become mandatory approvers on every PR. 📐 The empirical tipping point is around **8–12 engineers touching the schema, or ~2 schema PRs/day**; past that, review latency dominates feature latency. Finally **ownership ambiguity**: who owns `Order.recommendedUpsells`? The orders team wrote it, the growth team's model powers it, and when it 500s at 3am the pager fires at whoever committed last.

🎯 **The interview-grade framing:** federation converts a *code-level* modularity problem into a *network-level* one. That trade is only worth making when your organizational boundaries are already real. If two "teams" share a repo, a standup, and a deploy pipeline, federating them adds a network hop between people who sit next to each other.

#### Readiness criteria — be strict

Do not federate unless you can say yes to most of these:

- **≥3 teams** with genuinely separate on-call rotations and deploy pipelines. Two teams is a BFF or a modular monolith, not a graph.
- Your monolith graph is **>300 types / >1,500 fields**, or its resolver layer already calls **≥4 backend services** over the network — you already pay hop costs, just inside one process.
- **Distributed tracing works end-to-end** (OTel with propagated `traceparent`). Without it, debugging a query plan is archaeology.
- A **schema registry + CI checks** already run on the monolith. Federating without one moves composition failures from PR time to deploy time.
- Someone will **own the router** as a product — capacity, config, rollout, error budgets. If the router is nobody's job it becomes everybody's outage.
- Your schema is **already well-modelled** (see section 2). Federation distributes a bad domain model across repos where nobody can fix it atomically.

⚠️ The single most common failure mode I see: a 12-person startup adopts federation because a conference talk said so, ends up with 5 subgraphs each owned by the same 3 people, and now every feature requires 3 coordinated PRs plus a supergraph recomposition. They shipped the *cost* of federation and none of the *benefit*. **The correct first step for 90% of teams is a modular monolith with strict module boundaries** — `graphql-modules`, or Pothos with one builder file per domain and a lint rule forbidding cross-domain imports. When a module's boundary is clean enough that you *could* extract it in a week, you've earned the option to federate; take it only when deploy coupling actually hurts.

### 5.2 The composition option space

| Option | How composition happens | Runtime hop cost | Ops cost | Team fit | Kill criterion |
|---|---|---|---|---|---|
| **Modular monolith** (`graphql-modules`, Pothos/Nexus per-domain builders) | Build-time, in-process | 0 extra hops | Lowest — one service | 1–3 teams, <25 eng | Deploy coupling causes >1 incident/quarter |
| **BFF calls 2+ APIs directly** | None — you hand-write the join in a resolver | 1 hop per backend, but you control it | Low, but N BFFs × M backends grows quadratically | Client teams owning their own graph | You're rewriting the same join in 3 BFFs |
| **Schema stitching** (`@graphql-tools/stitch`) | Runtime or build-time, in the *gateway's* code | 1 gateway hop + per-type-merge fetches | Medium-high: join logic lives in gateway, gateway team owns everyone's integration | Wrapping APIs you don't control | Gateway team becomes the bottleneck you federated to escape |
| **Apollo Federation v1** | `composeAndValidate` in the gateway, JS | 1 hop + entity fetches | Medium — Node gateway, slow planner | Legacy only | You're on it; plan the v2 upgrade |
| **Federation v2 + Apollo Router** | `rover supergraph compose` / GraphOS, Rust router | 1 hop + entity fetches | Medium — but router is Elastic License 2.0, registry is paid past free tier | 3+ teams, 5–50 subgraphs | Vendor terms change; you need an escape hatch |
| **Federation v2 + WunderGraph Cosmo Router** | Cosmo composition (Go router, Apache-2.0) | Same shape as Apollo | Medium; self-hostable control plane | Teams wanting OSS licensing + self-host | You need Apollo-only features (Connectors, entity cache parity) |
| **Federation v2 + GraphQL Hive Gateway** | Hive registry (MIT) + Node/Bun gateway | Same shape, Node runtime → higher CPU per RPS | Medium; fully OSS, self-hostable | OSS-first shops, existing Yoga stack | Router CPU cost at very high RPS |
| **GraphQL Mesh** (The Guild) | Build-time: generates a subgraph from OpenAPI/gRPC/SOAP/SQL | 1 hop + upstream calls | Medium; config-heavy, generated schemas need curation | Legacy/3rd-party wrapping | Generated schema leaks upstream shape into your API |
| **Grafbase Gateway** | Rust gateway, federation-compatible, edge-oriented | 1 hop, low overhead | Low if hosted, vendor coupling if so | Edge-latency-sensitive | Same lock-in question as Apollo |

🎯 Rows 5–8 all speak the **same subgraph protocol** (`_service`, `_entities`, the `@link`-based Federation v2 spec). That is the single most important portability fact in this section: **your subgraphs are the asset; the router is a commodity you can swap in an afternoon.** Design accordingly (see §5.9).

### 5.3 Federation v2 mechanics, end to end

#### The three artifacts

- **Subgraph schema** — what a service authors. Ordinary SDL plus federation directives, opted in with `@link`.
- **Supergraph SDL** — the composition output. It is a *valid GraphQL schema plus a machine-readable routing table* encoded in `@join__*` directives (`@join__graph`, `@join__type`, `@join__field`, `@join__implements`, `@join__unionMember`). Humans don't read it; the router does. It also embeds the client-facing **API schema**, which is the supergraph with all `join`/`inaccessible` machinery stripped.
- **Query plan** — produced at runtime by the router from (operation, supergraph). Cached.

A minimal Federation 2 subgraph:

```graphql
# subgraph: products
extend schema
  @link(url: "https://specs.apollo.dev/federation/v2.9",
        import: ["@key", "@shareable", "@tag", "@external", "@requires", "@provides", "@override"])

type Product @key(fields: "id") @key(fields: "sku merchant { id }") {
  id: ID!  sku: String!  merchant: Merchant!  name: String!  price: Money!
}
type Money @shareable { amount: Int!  currencyCode: CurrencyCode! }  # value type: no owner
type Query { topProducts(first: Int = 5): [Product!]! }
```

📐 The `@link` `url` pins the **federation spec version**, not the router version. Bump it to use newer directives (`@interfaceObject` needs ≥ v2.3, `@composeDirective` ≥ v2.1, progressive `@override` labels ≥ v2.7, `@context`/`@fromContext` ≥ v2.8, `@cost`/`@listSize` ≥ v2.9). Composition uses the *highest* version any subgraph links.

Every subgraph must expose the federation additions — `buildSubgraphSchema` from `@apollo/subgraph` adds them for you:

```graphql
scalar _Any    scalar _FieldSet    type _Service { sdl: String }
union _Entity = Product | Merchant          # only exists if the subgraph has entities
extend type Query {
  _entities(representations: [_Any!]!): [_Entity]!
  _service: _Service!
}
```

```typescript
// products subgraph — Apollo Server 4 + @apollo/subgraph
import { ApolloServer } from '@apollo/server';
import { buildSubgraphSchema } from '@apollo/subgraph';

type ProductRef = { id?: string; sku?: string; merchant?: { id: string } };
const resolvers = {
  Product: {
    // Called ONCE PER REPRESENTATION the router sends in _entities.
    // ⚠️ You get whichever @key the planner chose — handle every key you declared.
    __resolveReference: (ref: ProductRef, ctx) => ref.id
      ? ctx.loaders.productById.load(ref.id)
      : ctx.loaders.productBySkuMerchant.load(`${ref.sku}:${ref.merchant!.id}`),
  },
  Query: { topProducts: (_p, { first }, ctx) => ctx.products.top(first) },
};
const server = new ApolloServer({ schema: buildSubgraphSchema({ typeDefs, resolvers }) });
```

🎯 `__resolveReference` is *not* magic: `_entities` is a normal root field whose resolver dispatches on `representation.__typename` and calls your `__resolveReference`. It is called **once per representation**, in a loop. **That is exactly where federated N+1 lives** — the router batches, your subgraph doesn't, unless you put a DataLoader behind it (see section 3). Every ecosystem has the same hook under a different name: Pothos `builder.asEntity(Product, { key, resolveReference })` via `@pothos/plugin-federation`; Strawberry `@strawberry.federation.type(keys=["id"])` + `resolve_reference`; gqlgen's generated `FindProductByID` in `entity.resolvers.go`; `federation-jvm`'s `fetchEntities` callback wired into `SchemaTransformer`; async-graphql's `#[graphql(entity)]`; graphql-ruby's `def self.resolve_reference(ref, ctx)`; HotChocolate's `[ReferenceResolver]`. In *all* of them the loop is per-representation — batching is your job.

#### Composition

```yaml
# supergraph.yaml → rover supergraph compose --config ./supergraph.yaml > supergraph.graphql
#                 → rover dev --supergraph-config ./supergraph.yaml  (local router, hot reload, no cloud)
federation_version: =2.9.3
subgraphs:
  products: { routing_url: http://products:4001/graphql, schema: { subgraph_url: http://products:4001/graphql } }
  reviews:  { routing_url: http://reviews:4002/graphql,  schema: { file: ./reviews.graphql } }
  accounts: { routing_url: http://accounts:4003/graphql, schema: { file: ./accounts.graphql } }
```

#### Walking a real cross-subgraph query

`products` owns `Product`, `inventory` contributes `Product.inStock`, `reviews` owns `Review` and contributes `Product.reviews`, `accounts` owns `User`.

```graphql
query TopWithReviews {
  topProducts(first: 5) {
    name  price { amount currencyCode }
    inStock                                    # inventory subgraph
    reviews { body author { displayName } }    # reviews → accounts
  }
}
```

The router: **(1) parses and validates** against the API schema; **(2) hashes the operation + variables shape** and looks up the query plan cache; on miss, **(3) plans**; **(4) executes the plan tree**; **(5) formats the response** against the original selection set (this is what enforces nullability and field order — the subgraph responses are raw material, not the answer).

The plan, in Apollo's textual form (Studio Explorer shows it; the Router will return it in `extensions` if you enable `plugins.experimental.expose_query_plan: true` and send `Apollo-Expose-Query-Plan: true`):

```
QueryPlan {
  Sequence {
    Fetch(service: "products") {
      { topProducts(first: 5) { __typename id name price { amount currencyCode } } }
    },
    Parallel {
      Flatten(path: "topProducts.@") {
        Fetch(service: "inventory") {
          { ... on Product { __typename id } } =>
          { ... on Product { inStock } }
        },
      },
      Sequence {
        Flatten(path: "topProducts.@") {
          Fetch(service: "reviews") {
            { ... on Product { __typename id } } =>
            { ... on Product { reviews { body author { __typename id } } } }
          },
        },
        Flatten(path: "topProducts.@.reviews.@.author") {
          Fetch(service: "accounts") {
            { ... on User { __typename id } } =>
            { ... on User { displayName } }
          },
        },
      },
    },
  },
}
```

Read it like this:

- **`Fetch`** — one HTTP request to one subgraph. The first one is a plain query; every subsequent one is an `_entities` call.
- **`{ ... on Product { __typename id } } =>`** — the **requires** clause: the shape the router must already have in hand to build representations. `__typename` is mandatory; it's the discriminator `_entities` dispatches on.
- **`Flatten(path: "topProducts.@")`** — walk the partial result at that path (`@` = "each element of the list"), collect the required fields into a `representations` array, fire **one** request, then splice the results back at the same path. 🎯 This is why federation's cross-service join is **1 request per subgraph per plan node, not 1 per entity** — flatten is the batching primitive.
- **`Parallel` / `Sequence`** — the planner parallelises independent branches. `accounts` is sequenced after `reviews` because you can't know the author IDs until reviews come back. That dependency chain is your latency floor.

The actual wire request for the inventory node:

```json
POST /graphql → inventory
{ "query": "query($representations:[_Any!]!){_entities(representations:$representations){...on Product{inStock}}}",
  "variables": { "representations": [ {"__typename":"Product","id":"p1"}, {"__typename":"Product","id":"p2"},
      {"__typename":"Product","id":"p3"}, {"__typename":"Product","id":"p4"}, {"__typename":"Product","id":"p5"} ] } }
```

⚠️ **`_entities` MUST return an array positionally aligned with `representations`, same length, `null` for not-found.** Apollo Server's `buildSubgraphSchema` handles ordering for you. Hand-rolled implementations (gqlgen's generated `entity.resolvers.go`, `federation-jvm`, older Go/Java stacks) frequently return a compacted array when a lookup misses — and you get *silently transposed data*: product 3's stock level attached to product 4. This is the single nastiest federation bug because nothing errors. Test it explicitly with a representation set containing a known-missing ID.

### 5.4 The directives, and the failure each one causes

#### `@key` — "this type is an entity, and here's how to look one up"

```graphql
type Order @key(fields: "id")                       # repeatable → multiple lookup paths
           @key(fields: "merchantId externalRef")   # compound key
           @key(fields: "customer { id } placedAt") # nested key
{ ... }
type Merchant @key(fields: "id", resolvable: false) { id: ID! }  # reference it, can't fetch it
```

An entity is any type with a `@key`. `resolvable: false` (Fed 2.0+) declares a *stub*: this subgraph can return a `Merchant` reference so the router can route onward, but has no `__resolveReference`. 📐 Key fields must be non-list scalars/enums or nested selections into other objects — not lists, not interfaces-without-keys, not unions.

⚠️ **Failure mode:** declaring a second `@key` that your `__resolveReference` doesn't handle. Composition passes (it only checks the fields exist), and the planner will happily pick the compound key when it's cheaper, at which point production returns `null` for every entity. Cover every declared key in the reference resolver, and assert it in a unit test.

🔴 **Cost mode:** a `@key` whose lookup is an uncached DB round-trip means every cross-subgraph traversal is a fan-in of up to N primary-key reads. Always DataLoader the reference resolver.

#### `@external`, `@requires`, `@provides`

`@external` says "this field is declared here only so I can reference it; another subgraph owns it."

```graphql
# shipping subgraph
type Product @key(fields: "id") {
  id: ID!  weightKg: Float @external  dimensions: Dimensions @external
  shippingEstimate(to: PostalCode!): Money @requires(fields: "weightKg dimensions { l w h }")
}
```

`@requires` forces a **two-phase plan**: the router first fetches `weightKg`/`dimensions` from the owning subgraph, then sends them *inside the representation objects* to `shipping`. 🔴 This is the biggest hidden cost in federation. A `@requires` over a 500-item list means 500 fat representation objects in the POST body. I have seen a `@requires(fields: "lineItems { sku quantity price { amount } }")` produce a **4.2 MB** `_entities` request for a 200-order page — 90ms of pure serialization + transfer before the subgraph did any work. ⚠️ Chained `@requires` (A requires from B, B requires from C) serialise into a 3-hop critical path that the planner *cannot* parallelise. Audit for these; they are the #1 cause of "federation made us slower."

For the specific case of "I need a field from an ancestor in the query path", Federation **2.8** added `@context`/`@fromContext`, which is strictly better than a `@requires` chain because it reuses data already fetched rather than forcing a new dependency edge:

```graphql
type Customer @key(fields: "id") @context(name: "customer") { id: ID!  preferredCurrency: CurrencyCode!  orders: [Order!]! }
type Order @key(fields: "id") { total(currency: CurrencyCode @fromContext(field: "$customer { preferredCurrency }")): Money! }
```

`@provides` is the inverse optimisation: "when you traverse *through this field*, I already have these fields for you, skip the hop."

```graphql
# reviews subgraph
type Review @key(fields: "id") { id: ID!  body: String!  author: User @provides(fields: "displayName") }
type User @key(fields: "id") { id: ID! @external  displayName: String! @external }
```

🎯 `@provides` is a **promise the planner trusts absolutely**. It will not fetch `displayName` from `accounts` on that path. ⚠️ If your denormalised copy is stale or ever null, you serve wrong data with no error and no trace — and only on the paths that went through `Review.author`, so the same field is correct elsewhere in the same response. Only use `@provides` when the value is genuinely immutable-at-write (a snapshotted display name at review time), and name the field to reflect that (`authorDisplayNameAtReview`) rather than pretending it's live.

#### `@shareable`, value types, and who owns what

Federation v2's headline change. In v1, a field could be resolved by exactly one subgraph and value types had to be byte-identical everywhere. In v2:

```graphql
type Money @shareable { amount: Int! currencyCode: CurrencyCode! }    # whole type
type Product @key(fields: "id") { id: ID!  name: String! @shareable } # one field
```

📐 Composition rules worth memorising:
- **Object output types:** composition takes the **union** of fields across subgraphs. Any field defined in >1 subgraph must be `@shareable` in **all** of them, else `INVALID_FIELD_SHARING`.
- **Input types and field arguments:** composition takes the **intersection**. A required argument missing in one subgraph fails composition.
- **Enums:** used only in output position → union of values; only in input position → intersection; **used in both → must match exactly**. This asymmetry surprises everyone. `ORDER_STATUS` used as both a filter arg and a return value is the classic trip-wire.
- **Shareable fields returning abstract types** must have the same runtime type set, else `SHAREABLE_HAS_MISMATCHED_RUNTIME_TYPES`.

**Value type vs entity:** a value type has no `@key` and no identity — `Money`, `Address`, `PageInfo`, `GeoPoint`. It is never fetched independently; it's always embedded in whatever fetched it. **An entity has a key and can be joined across subgraphs.** The modelling rule: if you find yourself wanting to `@key` a type by every one of its fields, it's a value type. If two subgraphs need to *contribute different fields* to it, it must become an entity, because value types can't be split — every subgraph must supply the whole (shareable) shape. For a type **no single subgraph owns** — `Customer` where identity comes from auth, profile from `profiles`, billing from `payments` — pick the subgraph closest to the *identity source of truth* as the canonical resolver, give it the minimal `@key` and nothing else, and let the others contribute fields as entity extensions. Never let two subgraphs both claim to resolve the same non-shareable field; that's `INVALID_FIELD_SHARING` if you're lucky and a nondeterministic data source if you `@shareable` it carelessly.

#### `@override` — the migration primitive

```graphql
# payments subgraph takes Order.paymentStatus away from the monolith
type Order @key(fields: "id") { id: ID!  paymentStatus: PaymentStatus! @override(from: "monolith") }
# Federation ≥ 2.7 — progressive override, live traffic split:
type Order @key(fields: "id") { id: ID!  paymentStatus: PaymentStatus! @override(from: "monolith", label: "percent(5)") }
```

Composition moves the routing for that **single field**. The monolith keeps its definition and its code; it is simply no longer routed to. 🎯 Rollback is *deleting one line and recomposing* — no code deploy in either subgraph. That property is why `@override` is the correct strangler tool.

With a `percent(n)` label the router splits traffic 5/95 between new and old subgraph *per request*, letting you compare error rates and latency on live traffic. Arbitrary labels (`label: "flag:new-payments"`) can be resolved by a router coprocessor/Rhai script against your feature-flag system. ⚠️ Progressive override is per-request nondeterministic: a field read twice in one operation still resolves once, but two consecutive client requests can hit different implementations. Don't use it for fields with read-your-writes semantics unless both implementations share a store.

#### `@inaccessible`, `@tag`, and contracts

`@inaccessible` keeps a field in the supergraph (so subgraphs may reference it) but removes it from the **client-facing API schema**. Its canonical use: adding a field to subgraph A now and subgraph B next week — mark it `@inaccessible` so composition succeeds during the gap, then remove the directive. `@tag(name: "...")` is pure metadata that survives into the supergraph and drives **contract variants**: GraphOS builds a filtered API schema by include/exclude tag lists, so `@tag(name: "public")` gives you a partner-facing graph that is a strict subset of the internal one, served by a separate router deployment. ⚠️ Contracts filter the *schema*, not the *data*. A contract does not authorize anything; if a partner router can reach a subgraph, it can be made to fetch anything that subgraph resolves. Authorization still belongs in the subgraph (see §5.7).

#### `@interfaceObject` (Federation ≥ 2.3)

Subgraph `products` defines `interface Media` with implementations `Movie` and `Podcast`; subgraph `reviews` wants to add `reviewCount` to **all** implementations without knowing them.

```graphql
# products
interface Media @key(fields: "id") { id: ID! title: String! }
type Movie   implements Media @key(fields: "id") { id: ID! title: String! runtimeMin: Int! }
type Podcast implements Media @key(fields: "id") { id: ID! title: String! episodes: Int! }
# reviews — no knowledge of Movie/Podcast
type Media @key(fields: "id") @interfaceObject { id: ID! reviewCount: Int! }
```

The reviews subgraph treats `Media` as a plain object type. The router does the work: it fetches concrete `__typename` from `products`, then entity-fetches `Media` from `reviews`, then reassembles. 🎯 The payoff is that adding `Audiobook` to `products` grants it `reviewCount` for free, with **no change in reviews**. ⚠️ Failure modes: the interface must be an **entity in the owning subgraph** (`interface Media @key`), and the `@interfaceObject` subgraph must never try to return or discriminate concrete types — it has no `__typename` for them. Requests that select `... on Movie { reviewCount }` force the router through the products subgraph first even if it needs nothing else from it, which people find surprising in the query plan.

#### `@link` and `@composeDirective`

`@link` is the general spec-import mechanism (from the `@link` core spec), with `as:` for namespacing and `import:` for selective aliasing:

```graphql
extend schema
  @link(url: "https://specs.apollo.dev/federation/v2.9", import: ["@key", { name: "@override", as: "@moveTo" }])
  @link(url: "https://myco.dev/auth/v1.0", import: ["@requiresRole"])
  @composeDirective(name: "@requiresRole")
```

🎯 **Custom directives are stripped from the supergraph by default.** If your router (or a router plugin/coprocessor) needs to see `@requiresRole` at runtime, you must `@link` its spec and `@composeDirective(name:)` it (Fed ≥ 2.1). Forgetting this produces the most confusing bug class in federation: the directive works in the subgraph, composition succeeds, and the router behaves as if it doesn't exist. Note that Apollo's own auth directives — `@authenticated`, `@requiresScopes`, `@policy` (Fed 2.5/2.6) — are enforced *by the router* and don't need this.

| Directive | One-line purpose | Misuse → failure |
|---|---|---|
| `@key` | Declare entity + lookup path | Unhandled key → nulls in prod; unindexed key → per-entity DB storm |
| `@external` | Field owned elsewhere, referenced here | Unused → `EXTERNAL_UNUSED`; missing → planner can't build `@requires` |
| `@requires` | Need owner's fields to compute mine | Fat/chained representations → serialised critical path, MB-sized POSTs |
| `@provides` | I already have these on this path | Stale copy → silently wrong data on *some* paths only |
| `@shareable` | Field resolvable by >1 subgraph | Missing → `INVALID_FIELD_SHARING`; over-applied → nondeterministic source |
| `@override` | Move field ownership | Two subgraphs overriding same field → `OVERRIDE_SOURCE_HAS_OVERRIDE` |
| `@inaccessible` | Hide from public API schema | Hiding a field another subgraph `@requires` → satisfiability error |
| `@tag` | Metadata for contracts/ownership | Mistaken as authorization |
| `@interfaceObject` | Add fields to all impls of an entity interface | Interface not an entity, or returning concrete types |
| `@composeDirective` | Preserve a custom directive into supergraph | Omitted → directive invisible at runtime |
| `@link` | Import a spec version | Version too low → "unknown directive" at composition |
| `@context`/`@fromContext` | Pull ancestor data into an argument | Context name not in scope on some path → satisfiability error |

### 5.5 Composition, validation and the checks workflow

Composition is not a merge; it is a **proof**. Fed 2's composition performs *satisfiability checking*: for every type reachable in the API schema, it verifies there exists at least one query plan that can reach every field from every entry point. When it can't, you get `SATISFIABILITY_ERROR` with a trace of the path it tried.

The error taxonomy you'll actually hit, in descending frequency:

- `SATISFIABILITY_ERROR` — "cannot move to subgraph X, which has field Y, because type Z has no `@key` there." **Fix: add a `@key` (often `resolvable: false`) or a `@shareable`.** Read these bottom-up; the last line names the field you can't reach and the hop that failed.
- `INVALID_FIELD_SHARING` — two subgraphs resolve the same field, neither says `@shareable`.
- `FIELD_TYPE_MISMATCH` / `TYPE_KIND_MISMATCH` — `String!` vs `String`, or `type` vs `interface`, for the same name. This is the shared-vocabulary tax (see §5.10).
- `ENUM_VALUE_MISMATCH` — enum used in both input and output position with differing members.
- `REQUIRES_INVALID_FIELDS` / `KEY_FIELDS_SELECT_INVALID_TYPE` — a field set selecting something that isn't selectable.
- `EXTERNAL_UNUSED` — you marked a field `@external` and never `@requires`/`@provides`/`@key`'d it.
- `INTERFACE_FIELD_NO_IMPLEM` — an interface field no implementation can resolve.

The workflow that makes this survivable:

```bash
rover subgraph check my-graph@prod --name reviews --schema ./reviews.graphql   # in CI, every PR
rover subgraph publish my-graph@prod --name reviews --schema ./reviews.graphql \
  --routing-url https://reviews.internal/graphql                              # on merge, after deploy
```

`rover subgraph check` runs, in order: **composition check** (does the whole supergraph still compose with my proposed subgraph?), **operation check** (do any of the operations observed in real traffic over the last N days break?), and **lint check** (naming conventions). 📐 GraphOS operation checks default to a **7-day** traffic window with a **0%** breaking-operation threshold; you can set a threshold like "ignore operations with <0.01% of traffic" to stop a single scraper's malformed query blocking every deploy. 🎯 The operation check is the load-bearing piece and it's what a registry buys you that a file in git does not: it answers "is this breaking *for anyone who actually uses it*", which is the only definition of breaking that matters. If you use Cosmo or Hive instead, the equivalents are `wgc subgraph check` and `hive schema:check` — same three phases, same semantics. Do not federate without one of these wired into CI as a required status check.

### 5.6 Performance: where the time actually goes

A worked latency budget for the `TopWithReviews` query above — 5 products × 4 reviews = 20 review authors, all subgraphs in one region/VPC, router co-located:

| Step | Work | p50 | p99 |
|---|---|---|---|
| Client → router | TLS-warm internet hop | 12 ms | 45 ms |
| Router parse + validate | 3 KB operation | 0.15 ms | 0.4 ms |
| Query plan | **cache hit** | 0.02 ms | 0.05 ms |
| Query plan | **cache miss**, 1,200-type supergraph | 35 ms | 220 ms |
| Fetch 1: `products` | root query, 5 rows | 28 ms | 140 ms |
| Fetch 2a/2b: `inventory` ∥ `reviews` | `_entities` × 5 | max(18, 46) = 46 ms | max(90, 260) = 260 ms |
| Fetch 3: `accounts` | `_entities` × 20 (dedup'd from 20 refs) | 22 ms | 110 ms |
| Router merge + response formatting | 180 KB JSON | 1.8 ms | 6 ms |
| **Total server time** | | **~98 ms** | **~600 ms** |

The equivalent monolith, doing the same joins in-process with DataLoader against the same databases: **~62 ms p50**. 🔴 Federation cost you ~36 ms p50 — three extra HTTP round trips (~8–12 ms each including serialization) plus the merge. That is the honest number, and it's *fine*. The number that isn't fine is what happens when someone adds a `@requires` chain: each additional sequential plan node adds a full subgraph p50, and p99 degrades superlinearly because you're taking the **max of N tails**. With 3 parallel fetches each at p99=250 ms, the probability that *at least one* is in its tail is ~1−0.99³ ≈ **3%**, so your p97 looks like your subgraphs' p99. 📐 Rules of thumb worth memorising: **one plan node ≈ one subgraph p50**; **sequential depth is your latency floor**; **a federated graph whose plan has >4 sequential fetch nodes for a common query is mis-modelled**, not "just distributed".

#### When federation is slower than the monolith it replaced

1. **Chatty `@requires` chains** creating a 5-deep sequence where the monolith did one join.
2. **Entity granularity too fine.** Splitting `Order` and `OrderLine` across subgraphs means every order page does `_entities` per line item.
3. **No DataLoader in `__resolveReference`.** The router sends one request with 200 representations; your subgraph makes 200 DB calls. From the router's traces this looks like "the subgraph is slow", ⚠️ which sends people down the wrong debugging path for days.
4. **Query plan cache misses.** Cold router + huge supergraph + high operation diversity = 35–220 ms of planning on the critical path. 📐 Apollo Router's in-memory plan cache defaults to **512 plans**; if your `apollo_router.query_planning.plan.duration` histogram is non-trivial in steady state, raise `supergraph.query_planning.cache.in_memory.limit`, enable the distributed (Redis) plan cache, and configure `warmed_up_queries` so a schema reload doesn't dump the cache into a latency spike. 🎯 **Trusted documents / persisted queries (see section 6) collapse plan-cache diversity to your app's actual operation set** — that's an underrated federation-specific reason to adopt them.
5. **Response formatting on huge payloads.** The router re-walks and re-serialises the merged tree. 180 KB is ~2 ms; 8 MB is ~90 ms and a GC spike.

#### What the router does help with

The `Flatten` node is a genuine batching primitive: 20 review authors become **one** `_entities` call, with duplicate representations deduplicated by the planner. Apollo Router also offers a **subgraph entity cache** (Redis-backed, shipped as `preview_entity_cache` in Router 1.4x and stabilised in 2.x; a GraphOS plan feature) that caches individual *entities* keyed by representation + subgraph, honouring the subgraph's `Cache-Control`. That's more powerful than whole-response caching because a 5-product page where 4 products are cached still saves 80% of the backend work. Per-subgraph TTLs let you cache `accounts` for 5 minutes and `inventory` for 2 seconds — impossible with a monolithic response cache.

**How to debug latency at 3am:** open the trace, look at the **router span tree**. Router emits `router` → `supergraph` → `query_planning` → `execution` → `subgraph` spans with `subgraph.name` and `graphql.operation.name` attributes. Three questions, in order: (a) is `query_planning` non-zero? → cache problem; (b) how many `subgraph` spans, and how many are *sequential* rather than overlapping? → plan-shape problem, dump the plan via `expose_query_plan` or Studio Explorer; (c) is one `subgraph` span fat? → go into that subgraph's own tracing and check whether it's one slow query or 200 fast ones (federated N+1). 📐 Set `telemetry.apollo.field_level_instrumentation_sampler` deliberately — the default **0.01** (1%) is right for prod; turning it to `always_on` to chase a bug is fine for minutes, not hours.

### 5.7 Operating a federated graph

#### Deploy ordering — the one rule

📐 **Additive change: deploy code first, publish schema second. Removal: publish schema first, deploy code second.** In both directions the invariant is "the router never routes to a field the subgraph can't serve." Violate it and you get `Cannot return null for non-nullable field` storms during the deploy window. Because the router polls Apollo Uplink (📐 default **10 s**) or watches a file, "publish" is not instantaneous — assume a 10–30 s window where old and new supergraphs are both live across your router fleet, and make every change safe in both. ⚠️ Blue/green of a subgraph and its schema *cannot* be atomic — during rollout both old and new pods serve the same routing URL, so **every subgraph change must be backward-compatible with the currently-published schema for the duration of the rollout**. It is expand/contract, exactly as with SQL migrations.

#### When a subgraph is down

Federation degrades to **partial data plus errors**, and the shape follows normal GraphQL nullability (section 1): a failed `_entities` fetch nulls the fields that node was going to fill; if any of those is non-null, the null propagates up to the nearest nullable ancestor. 🎯 This is the strongest practical argument for **nullable fields on cross-subgraph edges**: `Product.reviews: [Review!]` (nullable list) degrades to `null` when reviews is down; `[Review!]!` takes the whole `Product` with it, and if `topProducts: [Product!]!` you just nulled the entire query for one dead subgraph.

⚠️ **Apollo Router redacts subgraph errors by default.** You will see `"Subgraph errors redacted"` and nothing else. This is a sensible security default and a terrible 3am default. Configure it explicitly:

```yaml
include_subgraph_errors:
  all: false
  subgraphs:
    products: true        # or gate on an env var / trusted internal header
```

#### Timeouts, retries, and traffic shaping

```yaml
traffic_shaping:
  router: { timeout: 10s }        # total client-facing budget
  all:
    timeout: 4s                   # per-subgraph default (router's own default is 30s — far too high)
    compression: gzip
  subgraphs:
    recommendations: { timeout: 800ms }   # non-critical: fail fast, degrade to null
    payments:
      timeout: 6s
      experimental_retry: { min_per_sec: 10, ttl: 10s, retry_percent: 0.2 }
```

📐 The router's default subgraph timeout is **30 s**; leave it there and one wedged subgraph holds every router connection until your load balancer gives up. Set per-subgraph budgets that **sum to less than the router timeout along the deepest sequential path**, not in aggregate. The retry mechanism is a Tower retry *budget* (retry at most `retry_percent` of successful traffic, floor `min_per_sec`) rather than fixed attempts — this is deliberately anti-retry-storm. ⚠️ Retries apply to subgraph requests generally; entity fetches are idempotent reads and safe, but a mutation routed to a subgraph is not. Keep mutation subgraphs off the retry config unless the operations are idempotent by design.

#### Authorization and context propagation

🎯 **The rule: subgraphs must never trust client-supplied identity headers.** The client talks only to the router; subgraphs must be network-unreachable from clients (mesh policy, private subnet, mTLS). The router validates the JWT once against JWKS, derives trusted claims, and forwards them as headers it *sets* — never propagates — and each subgraph authorizes on those plus its own domain rules.

```yaml
authentication:
  router: { jwt: { jwks: [ { url: https://auth.internal/.well-known/jwks.json, poll_interval: 60s } ] } }
headers:
  all:
    request:
      - remove: { named: "x-user-id" }          # FIRST: strip client spoofing attempts
      - propagate: { named: "traceparent" }
      - insert: { name: "x-internal-token", value: "${env.SUBGRAPH_SHARED_SECRET}" }
```

Extracting a specific claim into a header needs a Rhai script or coprocessor, because the claims land in the request context as a map:

```rust
// rhai/main.rhai — Router 2.x context key; Router 1.x used "apollo_authentication::JWT::claims"
fn supergraph_service(service) {
  service.map_request(|req| {
    let c = req.context["apollo::authentication::jwt_claims"];
    if c != () { req.context["user_id"] = c["sub"]; req.context["tenant"] = c["tenant_id"]; }
  });
}
fn subgraph_service(service, subgraph) {
  service.map_request(|req| { req.subgraph.headers["x-user-id"] = req.context["user_id"] ?? ""; });
}
```

⚠️ Every subgraph must still enforce authorization itself. The router is a routing tier, not a security boundary you can bet the company on — and `_entities` is a *bypass surface*: anyone who can reach a subgraph directly can fetch any entity by ID, skipping whatever field-level checks the router applied. Federation's `@authenticated`/`@requiresScopes`/`@policy` directives (Fed 2.5/2.6, enforced by Apollo Router) are excellent for coarse gating and terrible as your only defence.

#### Tracing

Configure OTLP on the router and every subgraph, and propagate `traceparent`. A federated trace should show one `router` span containing N `subgraph` spans, each of which is the *parent* of the subgraph's own resolver spans. 🎯 If subgraph traces show up as disconnected root spans, you forgot `telemetry.exporters.tracing.propagation.trace_context: true` on the router or the subgraph server isn't extracting the header — and you've just lost the only tool that makes a distributed graph debuggable. Fix that before you add the second subgraph, not after the fifth.

#### Subscriptions

Federated subscriptions have one hard constraint: the subscription root field lives in exactly **one** subgraph. The router opens the stream (WebSocket passthrough, or Apollo's HTTP callback mode where the subgraph POSTs events back to the router), then for **each event** runs the entity-fetch portion of the plan against other subgraphs. 🔴 A 100-events/sec subscription with a 2-subgraph enrichment plan is 200 extra subgraph requests/sec **per subscriber**. Budget for it, or return IDs and let the client refetch. Cosmo's event-driven federated subscriptions (Kafka/NATS-backed) are a genuinely different design worth evaluating if this is your core use case.

### 5.8 Migration: monolith → federation without a big bang

**Step 0 — router in front of the monolith, monolith as the only subgraph.** Add `@link` and `buildSubgraphSchema` to the existing server; no `@key` anywhere yet. The client-facing schema is byte-identical. You've now proven router capacity, tracing, header propagation, timeouts and CI checks *with zero schema risk*. Teams that skip this step spend their first federation outage debugging three new things at once. Budget 2–4 weeks here and do a full load test.

**Step 1 — the first *new* subgraph, not the first *extracted* one.** Pick a genuinely new domain (notifications, recommendations) that only *references* existing entities. Add `@key(fields: "id")` to `User` in the monolith and `@key(fields: "id", resolvable: false)`-style references in the new subgraph. You learn entity resolution with nothing to roll back.

**Step 2 — extract by field, using `@override`.** Not by type. Stand up the new subgraph with the same `@key`, `@override(from: "monolith")` on one field, publish, watch metrics, then the next field. Use progressive `@override` labels (Fed ≥2.7) for anything risky. Only when every field of a type has moved do you delete the type from the monolith.

**Step 3 — rollback strategy.** Two independent levers, and you need both: (a) **schema-level** — remove the `@override` line, recompose, publish; the router routes back to the monolith, which still has the code. (b) **router-level** — the supergraph must be a **pinnable immutable artifact**. Even if you use GraphOS Uplink in steady state, keep every composed `supergraph.graphql` in object storage tagged by launch ID, and keep a documented path to boot the router with `--supergraph ./known-good.graphql` and `APOLLO_UPLINK` disabled. ⚠️ A control plane you cannot bypass is a single point of failure with a vendor's SLA attached to it. **And what not to do:** never extract a subgraph while simultaneously rewriting its data model, changing its database, or "cleaning up" the schema. Extraction is a routing change; make it *only* a routing change so a regression has exactly one possible cause.

### 5.9 The alternatives, honestly

**Schema stitching** (`@graphql-tools/stitch`, maintained by The Guild) still has a real niche: composing APIs **you do not control and cannot modify**. Federation requires each subgraph to implement the spec; stitching requires nothing of the upstream. Type merging is declarative and lives in the gateway:

```typescript
import { stitchSchemas } from '@graphql-tools/stitch';
const gateway = stitchSchemas({ subschemas: [
  { schema: catalogSchema, merge: { Product: {
      selectionSet: '{ id }', fieldName: 'productsByIds', key: (p) => p.id, argsFromKeys: (ids) => ({ ids }) } } },
  { schema: legacyPricingSchema, merge: { Product: {
      selectionSet: '{ id }', fieldName: 'priceForProduct', args: (p) => ({ productId: p.id }) } } },
]});
```

⚠️ The reason stitching lost as a *first-party* architecture is exactly why it wins for third-party APIs: the join logic lives in the gateway, so the gateway team owns every team's integration. That's the review bottleneck you federated to escape.

**Router choice and lock-in.** The subgraph protocol is portable; the surrounding control plane is not. 🎯 Apollo Router is **Elastic License 2.0** — source-available, free to run, but you may not offer it as a managed service, and several operational features (entity caching, distributed query-plan cache, contracts, coprocessors at scale) are gated behind GraphOS paid plans. **WunderGraph Cosmo Router is Apache-2.0** with a self-hostable control plane; **GraphQL Hive** (registry + Gateway) is **MIT** and self-hostable. All three consume Federation v2 subgraphs. Concretely, to keep the exit door open: (1) keep subgraph SDL vendor-neutral — avoid vendor-specific directives you can't reimplement; (2) keep composition in *your* CI producing a `supergraph.graphql` artifact you own, rather than only in a hosted control plane; (3) treat the registry's operation-check data (your real traffic corpus) as an exportable asset. Do those three and switching routers is a week, not a quarter.

**"Just call two APIs from a BFF."** For two backends and one client team this is correct and you should not feel bad. It stops being correct when the third client team hand-writes the same `User`-joins-`Order` logic with subtly different null handling. 🎯 Federation's real product isn't the router — it's *a single place where a cross-domain relationship is defined once*. If your organisation has one client, you don't need it. If it has five and they're each inventing the join, you do.

And engage the honest counter-argument: teams **are** moving back to REST and tRPC, and the good version of that argument is not "GraphQL is slow" — it's "we bought a distributed query engine to solve a problem that was actually 4 people and 2 services." That critique is correct for those teams and it is exactly the readiness checklist in §5.1. It is not correct for an organisation with 40 backend services and 6 client surfaces, where the alternative to a federated graph isn't REST — it's 6 bespoke BFFs each reimplementing the same joins, which is federation with worse ergonomics and no composition checks.

### 5.10 Governance, or how to stop the graph becoming a swamp

A federated graph is a **shared vocabulary maintained by people who don't talk to each other.** Without governance it converges on `UserV2`, `CustomerRecord`, `AccountDTO` — three types for one concept, none joinable.

- **Shared scalars and enums ship as a package.** Publish `@myco/graphql-common` containing the SDL for `DateTime`, `Money`, `CurrencyCode`, `CountryCode`, `PageInfo`, plus their `@shareable` markers, and make it a dependency of every subgraph. Version it, and require a migration window before breaking changes. This is the cheapest possible fix for `FIELD_TYPE_MISMATCH` and `ENUM_VALUE_MISMATCH`, which will otherwise be your #1 composition failure.
- **Naming is a lint rule, not a convention.** `eslint-plugin-graphql`, GraphQL Hive's schema linter, or GraphOS lint checks, wired as a required CI status. Enforce: types `PascalCase`, fields `camelCase`, enums `SCREAMING_SNAKE`, mutations `verbNoun` (`archiveOrder`, not `orderArchive`), input types suffixed `Input`, no `get` prefixes on queries. Machine-enforced from day one costs nothing; retrofitted at 4,000 fields it never happens.
- **Ownership is metadata in the schema.** `@tag(name: "owner:payments-team")` / `@tag(name: "tier:critical")` on types and fields, exported into your service catalog. When a field 500s at 3am the router trace names the subgraph; the tag names the pager rotation.
- **Design review that scales.** Not "the graph council reviews every PR" — that's the bottleneck again. Instead: automated checks handle 90% (composition, operation, lint), and a lightweight **schema proposal** process (GraphOS Proposals, or an RFC template in a repo) handles the 10% that adds a *new entity*, a *new cross-subgraph relationship*, or a *breaking change*. 🎯 Review the graph's **edges**, not its fields. A new field on an existing type is a local decision; a new `@key` or a new cross-subgraph reference changes everyone's query plans and belongs in review.
- **Deprecate with data, not opinions.** `@deprecated(reason: "Use Order.totalMoney; removal after 2026-09-01")`, then use the registry's field-usage stats to confirm zero traffic for 30 days, then remove and let the operation check prove it's safe. 📐 A federated graph with no field-usage telemetry can never safely delete anything, and a graph that can't delete becomes a swamp on a fixed schedule.
- **One demand-control policy, at the router.** Complexity limits, depth limits and `@cost`/`@listSize` (Fed ≥2.9) belong at the router where the whole operation is visible; subgraphs see only fragments of it and cannot reason about total cost (see section 6 for the mechanics).


---

## 6. Security, Performance & Caching

### 6.1 The one sentence that generates every rule in this section

In REST, the server author decides what work each endpoint does. `GET /orders?limit=50` is a fixed amount of database, a fixed amount of JSON, a fixed amount of CPU. You can capacity-plan it. In GraphQL, **the client writes the query plan and the server executes it**. The shape, depth, breadth and fan-out of the work are chosen by whoever is holding the HTTP socket — which, on a public graph, is an attacker.

🎯 Every hardening technique in this section is a way of putting the server back in control of the work: either by *bounding* what an arbitrary query may cost (depth/breadth/complexity limits, timeouts, cost-based rate limits) or by *eliminating* arbitrary queries entirely (trusted documents). Those are the two strategies. Everything else is detail.

This also reframes the "GraphQL is insecure" argument you'll hear. GraphQL is not insecure; it is *unbounded by default*, and most teams ship it without reading this section. A REST API with an unvalidated `?depth=` parameter would be equally broken.

The attack surface, enumerated, so nothing is a surprise later:

| Surface | Mechanism | Primary mitigation |
|---|---|---|
| Unbounded depth | Cyclic types (`User.orders.customer.orders…`) | Depth limit; better, trusted documents |
| Unbounded breadth | Big `first:`, many sibling fields | Pagination caps, complexity limits |
| Alias amplification | `a1: user(id:1) a2: user(id:1) …` ×1000 | Alias limit, token limit, complexity |
| Batched requests | JSON array of N operations in one POST | Disable batching or cost the whole batch |
| Fragment abuse | Deeply nested / duplicated fragment spreads | Token limit at parse time |
| Introspection | `__schema` dump → full attack map | Disable on public graphs (obscurity only) |
| Field suggestions | "Did you mean `email`?" → schema recovery | Block suggestion text in production |
| Injection via arguments | Filter/sort strings reaching SQL/Mongo verbatim | Parameterize; never pass-through inputs |
| Nested-edge authz gaps | Guarded root field, unguarded traversal | Type-level/row-level authz, not per-entrypoint |
| Subscriptions | Cheap to open, expensive to keep, N per socket | Auth at `connection_init`, per-connection caps |
| File uploads | `multipart/form-data` bypasses JSON CSRF defence | Presigned URLs instead; require preflight header |
| CSRF | Simple content types and GET need no preflight | Require non-simple CT or a custom header |
| Error leakage | Stack traces, ORM errors, SQL in `errors[]` | Mask non-`GraphQLError` errors by default |

⚠️ Note the ordering property: parsing happens before validation, validation before execution. Any defence implemented as a validation rule (depth, complexity) runs *after* the document has been fully lexed and parsed into an AST. A 4 MB query of nothing but `{` characters dies in the parser, not in your complexity rule. That is why token limits exist as a separate, earlier defence.

### 6.2 Bounding arbitrary queries: depth, breadth, tokens, complexity

There are four distinct static defences, and teams routinely deploy one and believe they have all four.

**Depth limiting** counts nesting levels of selection sets and rejects above a threshold. The algorithm is a DFS over the AST with fragment inlining, tracking the maximum depth reached; `graphql-depth-limit` (the original, unmaintained since 2018) and the maintained `@escape.tech/graphql-armor-max-depth` both implement it as a validation rule. 📐 GraphQL Armor's default `maxDepth` is **6**; real first-party apps with Relay connections routinely need 10–12 because `query → node → connection → edges → node → field` burns four levels before you touch data. Measure your own p99 document depth from production traces and set the limit at p99 + 2.

**Breadth / alias limiting** counts sibling selections and aliased duplicates. 📐 Armor defaults: `maxAliases` **15**, `maxDirectives` **50**. Depth limits do nothing about breadth — a depth-3 query with 2,000 aliases is a perfectly legal depth-3 query.

**Token limiting** is the cheapest and most underrated. graphql-js exposes a `maxTokens` parse option (available from 16.9 onward and in 17), and Armor's `maxTokens` plugin defaults to **1000** 📐. It bounds parser and validator cost, which the other three cannot, because it runs *inside* the lexer.

**Complexity / cost analysis** is the only one of the four that models actual backend work. The canonical model: every field has a weight, and fields returning lists multiply the cost of their subtree by the requested page size.

```
cost(field) = weight(field) + multiplier(field) × Σ cost(child)
multiplier(field) = args.first ?? args.last ?? args.limit ?? assumedSize(field)
```

🎯 The multiplier is the whole game. Without it, cost analysis degenerates into a field count and misses the exponential blow-up that makes GraphQL dangerous. The rigorous version of this is Cha et al., *"A Principled Approach to GraphQL Query Cost Analysis"* (ESEC/FSE 2020, IBM Research): they showed that a static estimate derived from type-level pagination bounds tracks the *actual* response size of real GitHub and Yelp queries closely enough to use as an admission-control signal, and that naive field-count heuristics do not.

#### A worked complexity calculation

Weights: every object node returned = 1 point, scalars = 0, connections multiply by `first`. Budget: **1,000 points per operation**.

```graphql
query OpsDashboard {
  organization(id: "org_42") {          # 1 object
    name
    members(first: 50) {                # ×50
      nodes {
        id
        name
        orders(first: 20) {             # ×20
          nodes {
            id
            total
            lineItems(first: 10) {      # ×10
              nodes { id quantity product { id name } }
            }
          }
        }
      }
    }
  }
}
```

Bottom-up:

- `product { id name }` → **1**
- one `lineItems` node → 1 (itself) + 1 (product) = **2**; `lineItems(first:10)` → 10 × 2 = **20**
- one `orders` node → 1 + 20 = **21**; `orders(first:20)` → 20 × 21 = **420**
- one `members` node → 1 + 420 = **421**; `members(first:50)` → 50 × 421 = **21,050**
- `organization` → 1 + 21,050 = **21,051**

🔴 **21,051 points against a 1,000-point budget — a 21× overrun from a query that is 18 lines long, depth 8, with zero aliases and no repeated fields.** A depth limit of 10 passes it. An alias limit passes it. Count the real objects: 1 org + 50 members + 1,000 orders + 10,000 line items + 10,000 products = 21,051. The static estimate is *exact* here, which is the point of the multiplier model.

Now the instructive part: capping `first` at 20 everywhere gives 20 × (1 + 20 × (1 + 10×2)) + 1 = **8,421**. Still 8× over budget. 🎯 Page-size caps do not save you from three-deep connection nesting — the cost is a *product*, so you must attack the exponent (forbid the nesting, or make the operation a trusted document) not the base.

Implementation with `graphql-query-complexity` (slicknode), which is the de-facto Node library:

```ts
import { ApolloServer } from '@apollo/server';
import depthLimit from 'graphql-depth-limit';
import {
  createComplexityRule, simpleEstimator, fieldExtensionsEstimator,
} from 'graphql-query-complexity';

const MAX_COST = 1000;

const server = new ApolloServer({
  schema,
  validationRules: [
    depthLimit(12),
    createComplexityRule({
      maximumComplexity: MAX_COST,
      estimators: [
        fieldExtensionsEstimator(),               // reads extensions.complexity
        simpleEstimator({ defaultComplexity: 1 }), // fallback
      ],
      onComplete: (cost) => { metrics.histogram('gql.cost', cost); },
      createError: (max, actual) =>
        new GraphQLError(`Query cost ${actual} exceeds budget ${max}`, {
          extensions: { code: 'QUERY_TOO_COMPLEX', max, actual },
        }),
    }),
  ],
});
```

And declaring the multiplier on a connection field (Pothos, but the `extensions.complexity` shape is the same for graphql-js `GraphQLObjectType` configs):

```ts
builder.objectField(User, 'orders', (t) =>
  t.connection({
    type: Order,
    extensions: {
      complexity: ({ args, childComplexity }: any) =>
        (args.first ?? args.last ?? 20) * (childComplexity + 1),
    },
    resolve: (user, args, ctx) => ctx.loaders.ordersByUser.load({ id: user.id, ...args }),
  }),
);
```

📐 Recommended starting budgets, from graphs I have run in production: internal graph 5,000; first-party public app 1,000–2,000; fully public third-party API 500 with a refilling bucket. Ship the rule in **measure-only mode first** — log `cost` on every operation for two weeks, look at the p99.9, set the limit above it, then enforce. Enforcing a guessed number is how you take down your own mobile app on a Friday.

#### Ecosystem support

| Runtime | Depth | Aliases/tokens | Complexity | Notes |
|---|---|---|---|---|
| graphql-js + Armor / envelop | `maxDepth` | `maxAliases`, `maxTokens`, `maxDirectives` | `costLimit` (Armor), `graphql-query-complexity` | Armor `costLimit` defaults: maxCost 5000, objectCost 2, scalarCost 1, depthCostFactor 1.5 |
| Apollo Router (Federation) | via demand control | — | `@cost` / `@listSize` directives, Federation v2.9+ | `demand_control: { mode: measure \| enforce }` — measure mode is a first-class feature |
| graphql-java / Spring GraphQL / DGS | `MaxQueryDepthInstrumentation` | — | `MaxQueryComplexityInstrumentation` | Instrumentation API, applies to all graphql-java stacks |
| graphql-ruby | `max_depth` | — | `max_complexity`, `default_max_page_size` | Best batteries-included defaults of any implementation |
| gqlgen (Go) | — | — | `extension.FixedComplexityLimit(n)` + per-field `ComplexityRoot` | Complexity funcs are generated; you fill them in |
| Strawberry (Python) | `QueryDepthLimiter` | `MaxAliasesLimiter`, `MaxTokensLimiter` | via custom extension | Extensions are composable like envelop plugins |
| HotChocolate (.NET) | built-in | built-in | built-in cost analysis, `@cost`/`@listSize` | Tracks the draft GraphQL cost specification |

### 6.3 The three amplification attacks

**Alias amplification.** Aliases let one field be requested N times in one document. Cost limits catch it; depth limits do not.

```graphql
query Amplify {                      # depth 4 — passes maxDepth: 6
  a0: organization(id: "org_42") { members(first: 100) { nodes { id email } } }
  a1: organization(id: "org_42") { members(first: 100) { nodes { id email } } }
  # … a999
}
```

🔴 1,000 aliases × 100 members = 100,000 rows and 1,000 uncached backend calls from a single 60 KB HTTP request. A per-request DataLoader saves you *only* if the arguments are identical and the loader key is stable — change `id` per alias and the batching disappears. Mitigation: alias limit (≤15), cost limit, token limit.

The degenerate variant needs no data at all:

```graphql
query { a1: __typename a2: __typename a3: __typename }  # × 100,000
```

Response is tiny; parse + validate + execute is not. `__typename` has no resolver and no cost in most complexity estimators. ⚠️ This is the exact case that only `maxTokens` stops, because the damage is done before your validation rule runs.

**Batched-request amplification.** The legacy Apollo transport lets a client POST a JSON *array* of operations. If your limits are per-operation, a 100-element batch is a free 100× multiplier. 📐 Apollo Server 4 ships with `allowBatchedHttpRequests: false` by default — leave it off. If you must enable batching, cap array length and evaluate the cost budget across the **whole batch**, not per element. Yoga's `batching` option takes a `limit` for the same reason.

**Recursive / duplicated fragments.** graphql-js's `NoFragmentCyclesRule` rejects truly cyclic fragment spreads, so you cannot write an infinite fragment. What you *can* write is a fragment graph whose *inlined* size is exponential in its source size:

```graphql
fragment F0 on User { id }
fragment F1 on User { ...F0 a: friend { ...F0 } b: friend { ...F0 } }
fragment F2 on User { ...F1 a: friend { ...F1 } b: friend { ...F1 } }
# … F20 is ~1 MB of source that inlines to millions of nodes
query Boom { user(id: "1") { ...F20 } }
```

Some validation rules and older `OverlappingFieldsCanBeMergedRule` implementations are super-linear over this structure, so the server can burn CPU *in validation* and never reach a resolver. Mitigations, in order: `maxTokens` at parse, a document-size limit at the HTTP layer, and a validation cache so a repeated attack document is only validated once (`@envelop/validation-cache`, or Apollo Server's `documentStore`). 📐 Apollo Server 4's default `documentStore` is an in-memory LRU of approximately **30 MiB** keyed by document hash — it caches parse+validate results and is one of the highest-value defaults in the stack.

### 6.4 Trusted documents: the defence that makes the rest optional

For a first-party app, you do not need to allow arbitrary queries at all. You know every operation your clients ship, because you compiled them.

Two things are frequently confused:

| | Automatic Persisted Queries (APQ) | Trusted Documents / Persisted Operations |
|---|---|---|
| What it is | A **cache**: client sends `sha256Hash`; on `PersistedQueryNotFound` it re-sends the full document, server stores it | An **allowlist**: a manifest built at CI time; unknown hashes are rejected, full documents are never accepted |
| Registered by | Any client, at runtime | Your build pipeline only |
| Buys you | Smaller requests, GET-ability, CDN cacheability | All of the above **plus** a hard bound on executable operations |
| Security value | ~none (an attacker registers their own query) | The strongest control in this section |
| Failure mode | Cache miss → extra round trip | Deploy skew → new client, old manifest → all requests rejected |

🎯 If you take one thing from this section: **APQ is a performance feature and trusted documents are a security feature, and they use the same wire protocol, which is why people ship the first and think they got the second.**

The pipeline: at build time, extract every operation from your client source (`@graphql-codegen/client-preset` with `persistedDocuments: true`, or `@apollo/generate-persisted-query-manifest`), hash each printed document, emit a manifest, and publish it to the server/gateway. At runtime the client sends only the hash.

```ts
// server: GraphQL Yoga — reject anything not in the manifest
import { createYoga } from 'graphql-yoga';
import { usePersistedOperations } from '@graphql-yoga/plugin-persisted-operations';
import manifest from './persisted-documents.json'; // { "<sha256>": "query …" }

const yoga = createYoga({
  schema,
  plugins: [
    usePersistedOperations({
      getPersistedOperation: (hash) => manifest[hash] ?? null,
      allowArbitraryOperations: process.env.NODE_ENV !== 'production',
      skipDocumentValidation: true, // safe ONLY because the manifest was validated in CI
    }),
  ],
});
```

```ts
// client: Apollo Client — send the hash, never the document
import { createPersistedQueryLink } from '@apollo/client/link/persisted-queries';
import { generatePersistedQueryIdsFromManifest } from '@apollo/persisted-query-lists';

const link = createPersistedQueryLink(
  generatePersistedQueryIdsFromManifest({ loadManifest: () => import('./pq-manifest.json') }),
).concat(httpLink);
```

Apollo Router calls this a **persisted query list** and supports `safelist: { enabled: true, require_id: true }`, where `require_id` means "reject a request that carries a full document even if that document happens to be in the list". Use it; otherwise an attacker just sends the document body.

⚠️ The deploy-skew footgun is real and it is the reason teams abandon this. Manifests must be **additive and versioned**: publish the new manifest *before* the client that uses it ships, and never delete entries for client versions still in the wild. Mobile apps live for 18 months. Keep the union of the last N releases; garbage-collect using operation-ID usage telemetry, not by date.

`skipDocumentValidation: true` is the payoff: a trusted document was parsed and validated in CI, so at runtime you can skip validation entirely. 🎯 On a query with a 300-node AST that is typically 1–4 ms of CPU removed from every single request — a bigger win than most resolver optimizations, and it scales with your slowest clients' worst queries.

**Third-party and public APIs.** You cannot allowlist operations you have never seen. GitHub and Shopify are the reference designs: keep arbitrary queries, and bound them with a cost budget plus a refilling bucket. GitHub's GraphQL API charges points against 📐 **5,000 points/hour** and additionally caps a single query at 📐 **500,000 total nodes**. Shopify's Admin API uses a leaky bucket (📐 1,000-point capacity, 50 points/second restore on standard plans) where each object costs 1, each connection costs `first` × node cost, and every mutation costs a flat 10 — and returns the remaining budget in `extensions.cost` on every response so clients can self-throttle. Copy that: **return your cost accounting to the client**, or they will discover your limits by getting rate limited.

**Hybrid, which is what most companies actually run:** trusted documents on `/graphql` for first-party clients, and a separate `/graphql/public` endpoint with a smaller schema, arbitrary queries, aggressive cost limits, and its own rate-limit tier.

This is also the honest answer to "should we just use tRPC/REST instead?" Once you adopt trusted documents you have, functionally, built typed RPC with a schema-shaped query language on top. That is not a defeat — you keep field-level deprecation telemetry, multi-client evolution and one graph over many services (see section 5). But if you have exactly one TypeScript client and one server, tRPC gets you the same end-state with none of this section. Choose deliberately.

### 6.5 Introspection and field suggestions

Disabling introspection is the most-cited GraphQL security advice and the most oversold. It buys **obscurity, not security** — the schema is not a secret in any meaningful sense, since every field you expose is reachable whether or not it is documented. It raises the cost of automated discovery, which is worth something against opportunistic scanners, and nothing against a determined attacker.

The reason: **field suggestions**. graphql-js emits `Cannot query field "usr" on type "Query". Did you mean "user"?` on validation failure. That is an oracle. The tool `clairvoyance` (nikitastupin) walks the alphabet against it and reconstructs a usable schema with introspection fully disabled. ⚠️ Turning off introspection while leaving suggestions on is theatre. If you disable one, disable both: `@escape.tech/graphql-armor-block-field-suggestions` strips the "Did you mean" text.

Also know your fingerprinting exposure: `graphw00f` identifies the server implementation (Apollo, Yoga, graphql-ruby, HotChocolate…) from error-message shapes and quirks even with introspection off, and `graphql-cop` / `InQL` (Burp) automate the rest. 🎯 A good interview answer here is: "introspection off is a speed bump; the actual controls are trusted documents, authorization, and cost limits."

```ts
// graphql-js: block __schema/__type but keep __typename working
import { NoSchemaIntrospectionCustomRule } from 'graphql';
validationRules: [NoSchemaIntrospectionCustomRule]   // or @envelop/disable-introspection
```

Recommended posture: **internal graph** — introspection on, always; it powers every tool you own and the network is not the boundary. **First-party public app with trusted documents** — introspection off in production (nothing legitimate needs it), suggestions blocked, GraphiQL/Sandbox off. **Public third-party API** — introspection **on**, because your developers need it and hiding it while accepting arbitrary queries is pure cost with no benefit; spend the effort on cost limits instead. Set `introspection` explicitly in config rather than relying on a default — it has differed across Apollo Server majors and across implementations.

Also disable the interactive IDE separately from introspection: Yoga's `graphiql: false`, Apollo Server 4's landing-page plugin (`ApolloServerPluginLandingPageProductionDefault`, selected by `NODE_ENV` — verify it, don't assume), Router's `sandbox`/`homepage` config.

### 6.6 Authentication and authorization

**Authentication belongs at the transport layer, before GraphQL exists.** Verify the JWT / session cookie / mTLS identity in HTTP middleware, put the resulting principal in the GraphQL context, and let the context be *immutable* thereafter. A resolver should never parse an `Authorization` header.

**Authorization belongs in the domain layer, not in resolvers.** This is the single most consequential architectural decision in this section. Resolvers are an execution detail; the same `Order` object is reachable through `Query.order`, `User.orders`, `Organization.recentOrders`, `Payment.order`, and — in federation — the subgraph `_entities` field. Authorizing at each entry point means authorizing the same object 5 times, in 5 files, written by 5 people, of whom 4 will get it right.

#### The nested-edge failure (BOLA/IDOR through a relationship)

```graphql
type Query {
  order(id: ID!): Order      # ✅ resolver checks order.orgId === ctx.viewer.orgId
  user(id: ID!): User        # ❌ "it's just a public profile"
}
type User  { id: ID!, name: String!, orders: [Order!]! }  # ❌ no check: "you already have the User"
type Order { id: ID!, total: Money!, customer: User!, lineItems: [LineItem!]! }
```

The exploit:

```graphql
query Pivot { user(id: "usr_from_another_tenant") { orders { total lineItems { product { name } } } } }
```

The hardened entry point (`Query.order`) is never touched. 🎯 **Authorization holes in GraphQL are almost never at the root field; they are on the edges between types, and they appear the moment someone adds a new relationship to an existing type.** A REST API has this bug too, but adding a field to a REST response is a deliberate act; adding an edge to a GraphQL type silently creates a new path from *every* reachable node to the new data.

The fix is not "add a check to `User.orders`". It is to authorize the **object**, once, at the point of loading:

```ts
// One choke point: the loader itself is the security boundary.
export function makeOrderLoader(viewer: Viewer) {
  return new DataLoader<string, Order | null>(async (ids) => {
    const rows = await db.order.findMany({
      where: { id: { in: [...ids] }, orgId: viewer.orgId },   // tenant scope in the query
    });
    const byId = new Map(rows.map((r) => [r.id, r]));
    return ids.map((id) => byId.get(id) ?? null);             // invisible, not "forbidden"
  });
}
```

⚠️ Two footguns here. First, DataLoaders must be created **per request** with the viewer baked in; a module-level loader shared across requests is a cross-tenant data leak with a cache in front of it (see section 3). Second, decide deliberately between returning `null` (hides existence) and throwing `FORBIDDEN` (confirms existence — an enumeration oracle). For multi-tenant data, `null` is almost always correct.

The strongest version of this pushes the predicate into the database — Postgres row-level security:

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON orders USING (org_id = current_setting('app.org_id')::uuid);
-- per request, on the pooled connection, inside the transaction:
SET LOCAL app.org_id = '…';
```

🎯 RLS is the only mechanism that survives a resolver author forgetting. It costs you a `SET LOCAL` per request and rules out some connection-pooling modes (transaction pooling is fine; statement pooling is not).

#### The three granularities

**Operation-level** ("only admins may call `deleteOrganization`") — cheapest, do it with a validation-phase rule so unauthorized operations are rejected before any resolver runs; `@envelop/extended-validation`'s `useOperationFieldPermissions` does exactly this and is much better than failing halfway through execution with partial data already computed.

**Object-level** ("can this viewer see order X") — the loader/RLS pattern above.

**Field-level** ("everyone sees `User.name`, only the user and admins see `User.email`") — a directive or a wrapper is fine here, because the check depends only on `(viewer, parent, fieldName)`.

| Approach | Where the rule lives | Best for | Failure mode |
|---|---|---|---|
| Inline checks in resolvers | Everywhere | Nothing; it's the default and it's the bug | Forgotten on the new edge |
| Context + service layer | Domain services | Any nontrivial app | Requires discipline that resolvers stay thin |
| `@auth`-style directives | SDL | Field-level, uniform rules | Directives can't express row predicates |
| `graphql-shield` | A rule tree beside the schema | Mid-size apps, quick retrofit | Rule caching (`no_cache`/`contextual`/`strict`) is subtle; `strict` + per-object rules can be slow |
| Policy engine (OPA/Rego, Cedar, OpenFGA) | External service or WASM | Many services, shared policy, audit | Network hop per check unless you batch or embed |
| Database RLS | The database | Multi-tenant isolation | Hard to express "field-level" |
| Federation `@authenticated` / `@requiresScopes` / `@policy` | SDL, enforced at the Router | Federated graphs, Enterprise | Router-only; subgraphs still need their own defence |

⚠️ Federation-specific: subgraphs expose `_entities(representations: [_Any!]!)`, which will return any entity by key with **no root-field authorization at all**. If a subgraph is reachable from the internet, `_entities` is a full data-exfiltration endpoint. Subgraphs must be network-isolated *and* enforce their own authorization; the Router is not a security boundary you can rely on alone (see section 5).

### 6.7 Rate limiting, timeouts and load shedding

📐 "100 requests per minute" is meaningless for GraphQL: one request can be 1 database call or 20,000. Per-request limiting on a graph is security theatre.

**Cost-based rate limiting** is the correct primitive: compute the static cost (§6.2), debit it from a per-principal leaky bucket *before* execution, and optionally reconcile against measured cost afterwards. The two-phase version matters — a query whose static estimate is 200 but which actually returned 5,000 nodes should have the difference charged, or attackers will find the fields where your estimator under-predicts.

```ts
// envelop plugin: debit before execute, reconcile after
const useCostBudget = (): Plugin => ({
  onExecute({ args, setResultAndStopExecution }) {
    const estimate = estimateCost(args.schema, args.document, args.variableValues);
    const bucket = buckets.for(args.contextValue.viewer.id);   // capacity 2000, refill 100/s
    if (!bucket.tryConsume(estimate)) {
      return setResultAndStopExecution({
        errors: [new GraphQLError('Rate limited', {
          extensions: { code: 'RATE_LIMITED', cost: estimate, retryAfterMs: bucket.msUntil(estimate) },
        })],
      });
    }
    return {
      onExecuteDone({ result }) {
        const actual = measuredCost(result);
        if (actual > estimate) bucket.tryConsume(actual - estimate);  // reconcile
        (result as any).extensions = { ...(result as any).extensions,
          cost: { estimate, actual, remaining: bucket.remaining } };
      },
    };
  },
});
```

Layer three budgets: **per principal** (the bucket above), **per operation** (a named operation with a p99 of 30 ms gets a 200 ms timeout; a known-heavy report gets 10 s and a separate concurrency semaphore), and **per field** for the expensive ones (`@envelop/rate-limiter` supports a `@rateLimit(max:, window:)` directive for exactly this — e.g. `Mutation.sendPasswordReset` at 3/hour/account).

**Timeouts are the backstop, and you need them at four levels** — miss one and it's the one that pages you: HTTP server (📐 Node's `server.requestTimeout` defaults to **300 s** on Node 18+, which is far too long — set 15–30 s), per-operation (an `AbortSignal` in context, checked by resolvers and passed to `fetch`), per-resolver/downstream (HTTP client and DB driver timeouts), and per-query in the database (`statement_timeout` in Postgres). ⚠️ Cancelling the GraphQL operation does **not** cancel in-flight resolver work unless the signal is actually plumbed into every I/O call. Yoga gives you `request.signal`; use it or your "timeout" only stops you from *sending* the response while the database keeps grinding.

**Load shedding** is what you do when you are already over capacity: reject cheaply rather than degrade everything. Watch event-loop lag (`perf_hooks.monitorEventLoopDelay`) or in-flight count, and above a threshold return 503 to requests above a cost floor while still serving cheap ones. Apollo Router does this at the edge with `traffic_shaping` (`global_rate_limit`, per-subgraph `timeout`, `deduplicate_query`) — putting shedding in the Router is strictly better than in Node, because you never pay for parse.

### 6.8 Input validation and injection

🎯 **GraphQL's type system validates *shape*, not *semantics*, and offers zero protection against injection.** `ID!` means "a string or int was provided", not "a valid, authorized identifier". `String!` will happily carry `'; DROP TABLE orders; --`.

Validate semantics explicitly. Custom scalars are the right place for format rules (`EmailAddress`, `URL`, `PositiveInt` — `graphql-scalars` ships ~70 of them with real parsing in `parseValue`/`parseLiteral`, and they run during coercion, before any resolver). For cross-field rules ("`endDate` must follow `startDate`"), use a schema validator in the resolver boundary (Zod/Yup, or Pothos's `validationPlugin` with Zod) and return a typed error payload rather than throwing (see section 2 on error unions).

The real injection risk is **pass-through filter inputs** — the "flexible" API that ends up being a remote query engine:

```graphql
input OrderFilter { where: JSON }     # 🔴 you have shipped a database console
type Query { orders(filter: OrderFilter, orderBy: String): [Order!]! }
```

```ts
// Mongo: attacker sends { where: { "$where": "sleep(5000) || true" } }  → RCE-adjacent DoS
const rows = await coll.find(args.filter.where).toArray();
// SQL: attacker sends orderBy: "total; DROP TABLE orders--"
const rows = await db.$queryRawUnsafe(`SELECT * FROM orders ORDER BY ${args.orderBy}`);
```

Both are the same mistake: an argument value became query *structure*. Fixes: model filters as **enumerated input objects** (`input OrderFilter { status: [OrderStatus!], createdAfter: DateTime, totalGte: Money }`), model sorting as an **enum** (`enum OrderSortField { CREATED_AT TOTAL }` plus `SortDirection`) and map the enum to a column name through a hard-coded allowlist, and always parameterize (`db.$queryRaw` tagged template, not `$queryRawUnsafe`). ⚠️ A `JSON` scalar in an input position is a code smell 100% of the time; in an output position it is merely a schema-design smell.

### 6.9 Transport hardening: CSRF, CORS, uploads, errors, size

**CSRF is real for GraphQL and the mechanism surprises people.** A browser can issue a cross-origin `POST` with `Content-Type: text/plain` (or `application/x-www-form-urlencoded`, or `multipart/form-data`) **without a preflight**, and with cookies attached. If your server parses the body as JSON regardless of content type, evil.com can execute mutations as your logged-in user. Two defences, use both:

1. Require a content type that *forces* preflight (`application/json`) and reject the three "simple" ones outright.
2. Require a custom header whose presence also forces preflight. 📐 Apollo Server 4 enables `csrfPrevention: true` **by default**, requiring either a non-simple content type or one of `apollo-require-preflight` / `x-apollo-operation-name`. Yoga offers `@graphql-yoga/plugin-csrf-prevention` (`useCSRFPrevention`), which is *not* on by default — enable it.

Also: **never allow mutations over GET**. The GraphQL-over-HTTP spec restricts GET to queries; `graphql-http` and Yoga enforce it. A GET mutation is CSRF-able by an `<img>` tag.

**CORS** is a separate control and is not a substitute: it governs whether the *response* is readable, not whether the request is *sent*. A CSRF attack succeeds even when CORS blocks the attacker from reading the reply, because the mutation already ran. For cookie auth you need an exact-origin allowlist and `credentials: true`; for `Authorization`-header auth, a permissive origin is acceptable because the browser will not attach the header cross-origin without your code doing it.

**Error masking.** Yoga masks non-`GraphQLError` errors by default (`Unexpected error.`) — the correct default. Apollo Server 4 replaced AS3's `debug` flag with `includeStacktraceInErrorResponses` (defaults to `NODE_ENV !== 'production'`), and you should still add a `formatError` that whitelists your own error codes and replaces everything else with a generic message plus a correlation ID you log server-side. ⚠️ The subtle leaks: ORM errors containing SQL and column names, `ECONNREFUSED 10.0.3.14:5432` revealing internal topology, and validation errors quoting your schema. Log the truth, return the ID.

**Request size and uploads.** 📐 `express.json()` defaults to a **100 kb** body limit; that is a reasonable ceiling for GraphQL documents, and if you accept trusted documents only, 4 kb is plenty. For files: prefer **presigned S3/GCS upload URLs** returned by a mutation over the `graphql-upload` multipart spec. Multipart requests bypass the JSON-content-type CSRF defence, `graphql-upload` has a history of advisories, and you get streaming, resumability and no proxy memory pressure for free with presigned URLs. If you must use multipart, require the preflight header explicitly and cap file count and size.

**Subscriptions.** Use `graphql-ws`, not the abandoned `subscriptions-transport-ws`. Authenticate in `connection_init` (not in the URL query string — it lands in proxy logs), set `connectionInitWaitTimeout`, cap subscriptions per socket and sockets per user, and remember that an idle subscription still holds a socket, an event-bus subscription and a context object. 🔴 10,000 users × 5 subscriptions × a context holding a DB connection is how you exhaust a connection pool without a single query running.

### 6.10 Caching, in five layers

Caching is the hardest part of GraphQL and the honest reason is structural: **REST gets a free CDN because the URL is the cache key; GraphQL POSTs a body to one URL, so the default cache key is useless.** You recover caching by adding it back deliberately at five distinct layers, each with different correctness properties.

| Layer | Key | Invalidation | Use when | Do not use when |
|---|---|---|---|---|
| 1. HTTP/CDN | URL (hash + variables + scope) | TTL / surrogate purge | Public, identical-for-everyone data | Anything per-viewer without scope in the key |
| 2. Server full-response | Operation + variables + session | TTL, mutation-driven | Read-heavy, uniform, tolerant of staleness | Highly personalized responses |
| 3. Per-request memo (DataLoader) | Loader key, request-scoped | Discarded at request end | **Always** | Never — but must be per request |
| 4. Object cache (Redis) | `entity:id:version` | Explicit, on mutation | Hot entities shared across queries and users | Data that must be transactionally consistent |
| 5. Client normalized cache | `__typename:id` | Mutation results, refetch, TTL | Every real client app | Server-side |

**Layer 1 — HTTP/CDN.** Three obstacles: it's a POST (uncacheable by default), it's one URL, and the response depends on the body. GET + APQ fixes all three: `GET /graphql?extensions={"persistedQuery":{"version":1,"sha256Hash":"abc…"}}&variables={…}` is a plain, distinct, cacheable URL. Combined with trusted documents you also get *safety*, because only known operations can reach the edge. 📐 Keep the URL under ~2 kB (some proxies still cap at 4–8 kB); this is another reason to send the hash rather than the document. ⚠️ Two traps: (a) the cache key **must** include an auth-scope component (a hash of the session's tenant + roles, or `Vary: Authorization` — but varying on a raw JWT gives you a hit rate of approximately zero, so hash it down to a coarse scope token); (b) `Cache-Control: private` on anything viewer-specific, and never let a shared cache store a response containing `scope: PRIVATE` fields.

**Layer 2 — server-side full-response cache with cache hints.** Apollo's model: fields carry `@cacheControl(maxAge:, scope:)` hints, and `@apollo/server-plugin-response-cache` caches whole responses.

```graphql
directive @cacheControl(
  maxAge: Int, scope: CacheControlScope, inheritMaxAge: Boolean
) on FIELD_DEFINITION | OBJECT | INTERFACE | UNION
enum CacheControlScope { PUBLIC PRIVATE }

type Product @cacheControl(maxAge: 3600) {
  id: ID!
  name: String!
  inventoryCount: Int! @cacheControl(maxAge: 10)     # the floor for any response touching it
}
type Query {
  product(id: ID!): Product
  viewer: User @cacheControl(scope: PRIVATE, maxAge: 30)
}
```

🎯 **The min-of-children rule:** the response's `maxAge` is the **minimum** over all fields in the response, and its scope is PRIVATE if **any** field is PRIVATE. This is the correct conservative semantics and it is also why teams see 0% hit rates: 📐 Apollo's `defaultMaxAge` is **0**, and *any* unhinted field returning a composite type drops the whole response to `maxAge: 0`. Use `@cacheControl(inheritMaxAge: true)` on wrapper fields (a `node(id:)` field, a payload wrapper) so they don't poison their subtree. Dynamic hints from a resolver:

```ts
import type { GraphQLResolveInfo } from 'graphql';
import type { CacheHint } from '@apollo/cache-control-types';
// public catalog data is cacheable for an hour; the same field for a logged-in
// viewer with negotiated pricing is not cacheable at all
resolve(parent, args, ctx, info) {
  info.cacheControl.setCacheHint(
    ctx.viewer.hasCustomPricing ? { maxAge: 0, scope: 'PRIVATE' } : { maxAge: 3600, scope: 'PUBLIC' },
  );
  return loadProduct(args.id);
}
```

The Yoga/envelop equivalent is `@envelop/response-cache`, which is more powerful in one important way: it tracks entity IDs seen in each cached response and **auto-invalidates via mutations** (`invalidateViaMutation`), plus `ttlPerType` / `ttlPerSchemaCoordinate` and a `session(context)` function that must return a per-viewer key. ⚠️ If `session` returns `null` for authenticated users, you have just built a cross-user data-leak machine. Test that path explicitly.

**Layer 3 — per-request memoization.** DataLoader's cache is the layer nobody argues about: it deduplicates within one operation and is thrown away after. Section 3 covers the batching mechanics; the *security* rule is the one from §6.6 — per-request instantiation with the viewer baked in.

**Layer 4 — application object cache (Redis).** Cache *entities*, not responses. Entities are shared across every query shape and every user, so hit rates are far higher than response caching, and invalidation is tractable because you know which entity a mutation touched.

```ts
const key = (id: string) => `product:${id}:v3`;             // version suffix = instant mass invalidation

async function loadProducts(ids: readonly string[]): Promise<(Product | null)[]> {
  const cached = await redis.mget(ids.map(key));
  const misses = ids.filter((_, i) => cached[i] == null);
  const fresh = misses.length ? await db.product.findMany({ where: { id: { in: misses } } }) : [];
  if (fresh.length) {
    const p = redis.pipeline();
    for (const row of fresh) p.set(key(row.id), JSON.stringify(row), 'EX', 300);  // 5 min + jitter
    await p.exec();
  }
  // …merge cached + fresh, preserving input order (DataLoader contract)
}

// on mutation: delete, don't update — write-through races with concurrent readers
await db.product.update({ where: { id }, data });
await redis.del(key(id));
```

🔴 Two blow-ups to design for. **Stampede**: 10,000 concurrent requests miss the same hot key at the same second and all hit the database — fix with a single-flight lock (`SET key lock NX PX 3000`) or probabilistic early expiry, and always add ±10% jitter to TTLs so keys created together don't expire together. **Stale-after-write**: delete-on-write is not atomic with the DB commit; a reader between the commit and the delete repopulates the stale value. Delete *after* commit and, for critical paths, delete twice (immediately and after a short delay). Apollo Router's Enterprise **entity caching** implements exactly this pattern for federated subgraph responses in Redis, keyed by entity and honoring subgraph cache hints — worth knowing about before you build it yourself.

**Layer 5 — client normalized cache.** Apollo Client's `InMemoryCache`, Relay's store and urql's Graphcache flatten the response graph into a table keyed by `__typename:id`, so a `Product` fetched inside a search result and the same `Product` fetched on its detail page are one object, and a mutation returning the updated `Product` updates every view at once. 📐 This is why "always return the mutated entity, with its `id` and `__typename`, from your mutation payload" is non-negotiable schema design (section 2) — it is the difference between free cache updates and manual `refetchQueries`. Deep treatment in section 7.

### 6.11 CDN and edge strategy

The working configuration: trusted documents + GET + a hash-based URL + an explicit scope in the cache key + `stale-while-revalidate`.

```
Cache-Control: public, max-age=60, stale-while-revalidate=600, stale-if-error=86400
Surrogate-Key: product:sku_991 org:org_42          # Fastly; Cloudflare Enterprise: Cache-Tag
```

`stale-while-revalidate` (RFC 5861) is the highest-leverage header on this list: the edge serves the stale copy instantly and refreshes in the background, so p99 latency stops tracking origin latency. 📐 With `max-age=60, stale-while-revalidate=600`, an object requested continuously is served from cache ~99.9% of the time while never being more than ~60 s stale under normal traffic. Surrogate keys let a mutation purge precisely (`PURGE` by `product:sku_991`) instead of by URL, which you cannot enumerate.

⚠️ Correctness traps, in the order teams hit them: (1) caching a response that contains *any* viewer-specific field — one `viewer { unreadCount }` in a mostly-public query poisons the entry for everyone; split personalized fields into a separate uncached operation. (2) Forgetting `variables` in the cache key, so `first: 10` and `first: 100` collide. (3) Caching errors — a 200 response with an `errors[]` array looks cacheable to a CDN; set `no-store` whenever `errors` is present. (4) Purging on mutation but not on out-of-band writes (batch jobs, admin tools, replication lag), which is where hours-long stale windows come from.

### 6.12 Performance: measure, then bound

**Measure first.** The canonical mistake is optimizing resolvers when 70% of the latency is one N+1 you can't see from an aggregate metric. Get field-level traces: Apollo's `ftv1` traces into GraphOS, or OpenTelemetry via `@opentelemetry/instrumentation-graphql` / `@envelop/opentelemetry`, which give you a span per resolver. The single most useful derived metric is **resolver invocations per operation** — if a query returning 50 orders shows 51 spans on `Order.customer`, you have found your N+1 without reading any code (section 3; observability tooling in section 7).

A representative breakdown for a healthy 180 ms p50 operation, which tells you where to look:

| Phase | ms | Notes |
|---|---|---|
| TLS + edge + gateway | 8 | Router/gateway overhead is ~1–3 ms of CPU |
| Parse + validate | 2 | **0 ms** with trusted documents + document cache |
| Auth (JWT verify, session lookup) | 6 | Cache session lookups; JWT verify is ~0.1 ms |
| Resolver orchestration | 9 | Promise scheduling, DataLoader batching windows |
| Database (6 batched queries) | 120 | 🎯 Almost always the answer |
| Serialization | 12 | Grows superlinearly with response size |
| Network to client | 25 | Enable compression; 400 KB → 45 KB gzipped |

🔴 If parse+validate is 40 ms rather than 2 ms, you have a client sending an enormous document with no document cache — fix that before touching a single resolver.

**Response size and over-selection.** GraphQL's pitch is "fetch exactly what you need", and codegen-driven fragment colocation quietly reverses it: every component adds fields, nobody removes them, and the "efficient" query returns 380 KB of which the UI reads 40%. Use field-usage telemetry (GraphOS field usage, or a custom envelop plugin recording resolved schema coordinates) to find fields that are *requested but never rendered*, and set a per-operation **response-size budget** in CI — fail the build when a persisted operation's recorded response for fixture data exceeds, say, 150 KB.

**Chatty resolvers and database projection.** Two independent wins: batch (DataLoader, section 3) and *project*. If the query asked for `{ id, name }`, do not `SELECT *` on a table with a 40 KB JSONB column. Parse the selection set (`graphql-parse-resolve-info`, or your ORM's `select` built from `info`) and fetch only requested columns. ⚠️ Do this carefully — projection must always include the primary key and any column a computed field depends on, or you will ship a bug that only appears when a client happens to select a specific combination of fields. Projection is worth doing for wide tables and blob columns; for a 6-column table it's noise.

**Pagination.** 📐 Never allow unbounded `first`. Default 20, hard maximum 100, and reject rather than silently clamp (silent clamping produces "why is my list truncated" bugs that take a day to find). Enforce it in one place — a shared connection-args validator or a schema-level rule — not per resolver. graphql-ruby's `default_max_page_size` is the model here.

**Per-operation performance budgets.** With trusted documents you have a stable operation ID for every query your clients can send, which lets you attach an SLO to each one: `ProductDetailPage` p95 ≤ 250 ms, cost ≤ 400, response ≤ 120 KB. Enforce statically in CI (cost, and response size against fixtures) and dynamically in production (alert per operation ID, not on the endpoint aggregate). 🎯 Endpoint-level p95 on a graph is a meaningless number — it is a weighted average over dozens of unrelated workloads, and it will look fine while your most important screen is timing out.

### 6.13 Pre-launch security checklist

Run this before a graph is reachable from the internet. Anything unchecked is a decision you are making, not an oversight you can claim later.

- [ ] **Trusted documents** enforced for first-party clients (`require_id`/`allowArbitraryOperations: false`), manifest published ahead of client rollout, old versions retained.
- [ ] **Cost limit** enforced with a measured budget; **depth**, **alias**, **directive** and **token** limits set; batching disabled or cost-limited as a batch.
- [ ] **Cost-based rate limiting** per principal, with remaining budget returned in `extensions`.
- [ ] **Timeouts** at HTTP server, operation (`AbortSignal` actually plumbed), HTTP/DB client, and `statement_timeout`.
- [ ] **Authorization at the object layer** (loader or RLS), not per root field; every *edge* added in the last quarter re-reviewed for traversal exposure.
- [ ] **`_entities` unreachable** from the internet; every subgraph enforces its own authz.
- [ ] **Introspection, GraphiQL/Sandbox, and field suggestions** set explicitly for the environment (all off for a first-party public app).
- [ ] **Errors masked**: no stack traces, SQL, hostnames or internal IPs in `errors[]`; correlation IDs logged.
- [ ] **CSRF prevention on** (non-simple content type required and/or preflight header); **mutations rejected over GET**; CORS origin allowlist for cookie auth.
- [ ] **Body size limit** set (≤100 kb); uploads via presigned URLs, not multipart, where possible.
- [ ] **No `JSON` scalars in input position**; filters and sort fields are enums/structured inputs mapped through an allowlist; every raw query parameterized.
- [ ] **Pagination caps** enforced globally; no field can return an unbounded list.
- [ ] **Subscriptions**: authenticated at `connection_init`, per-user and per-connection caps, init timeout set.
- [ ] **Cache scope audited**: every `PRIVATE` field actually marked, CDN cache key includes an auth-scope component, error responses are `no-store`, `session()` verified non-null for authenticated users.
- [ ] **Field-level traces** flowing to somewhere you can query at 3am, with per-operation-ID alerting.


---

## 7. Clients, Testing, Observability & Production Practice

A GraphQL server is the easy half. The hard half is everything downstream of it: a browser cache that lies to you, a mobile binary from eleven months ago still asking for a field you deleted, a p99 that doubled after a frontend release nobody told you about, and a schema that four teams edit and nobody owns. This section is about that half.

### 7.1 The client landscape, honestly

There are five real choices, and they differ along one axis that matters far more than bundle size: **does the client maintain a normalized entity cache, and is that cache's correctness your problem or the framework's?**

| Client | Bundle (min+gzip, approx) | Cache model | Learning curve | Framework support | Suits |
|---|---|---|---|---|---|
| Apollo Client 3/4 | 🔺 ~35–45 kB (core + React) | Normalized (`InMemoryCache`), configurable, mutable at runtime | Medium — easy to start, the cache is where you drown | React first-class; Vue/Svelte/Angular via community or `@apollo/client/core` | Medium-to-large SPAs with heavy read/write overlap |
| urql | ~8 kB core, +~15 kB Graphcache | Document cache by default; opt into normalized via `@urql/exchange-graphcache` | Low core, medium for Graphcache | React, Vue, Svelte, Preact, vanilla | Apps that want a cache they can reason about, and an escape hatch |
| Relay | ~30–35 kB runtime + build-time compiler | Normalized, mandatory, plus mandatory data masking | 🔺 High — weeks, not days | React only | Large, long-lived, multi-team React apps with hundreds of screens |
| TanStack Query + `graphql-request`/Graffle | ~13 kB + ~2 kB | Key-based document cache, no normalization | Low | React/Vue/Svelte/Solid | Read-mostly apps, dashboards, apps already using TanStack for REST |
| gql.tada + plain `fetch` | ~0 runtime (types only) | None (or whatever you build) | Low | Any | BFF-style apps, RSC/server-rendered, scripts, tests |

🎯 The interview-grade framing: a **document cache** keys on `hash(query + variables)` and stores the whole response blob. A **normalized cache** shreds the response into entity records (`Order:ord_9f2`) and stores each query result as a tree of *references* into that record table. Document caches are trivially correct and trivially stale — writing `Order.status` in one place cannot update another query. Normalized caches give you "mutate once, every screen updates" and in exchange hand you an entire class of bugs that do not exist in REST.

**When Relay pays for itself.** Relay's rigor is not about performance; it is about *scale of authorship*. Its compiler enforces that every component declares its own data via a fragment, and its data masking means a component literally cannot read a field it did not ask for — so deleting a field from a fragment is provably safe, and dead-field removal becomes mechanical rather than archaeological. That is worth a lot at 300+ screens and 40+ engineers (this is why Meta, and why Relay's connection/`Node`/global-ID requirements exist — see section 2). It is a bad trade at 15 screens: you pay the compiler, the schema requirements, the `@refetchable`/`@argumentDefinitions` vocabulary, and React-only lock-in, to solve a coordination problem you do not have.

**When Apollo Client is overkill.** If your app is read-mostly — dashboards, admin panels, content sites — you are paying 40 kB and a normalization model to solve a cache-coherence problem you never hit. ⚠️ The classic failure mode is a team that adopts Apollo Client for the cache, then sets `fetchPolicy: 'network-only'` everywhere because the cache kept showing stale data, and now ships a 40 kB library that does exactly what `fetch` does. If you find yourself doing that, delete it and use TanStack Query — you will get better loading/error semantics for a third of the bytes. **gql.tada** deserves a note in the same breath: it infers result and variable types from inline `graphql()` documents using TypeScript template-literal types with *no codegen step*, backed by `@0no-co/graphqlsp` for editor diagnostics. Excellent for small-to-medium codebases; on very large document sets the type-level work shows up as slow `tsc`, at which point GraphQL Code Generator's ahead-of-time output wins.

### 7.2 Normalized caching from the inside

```json
{ "data": { "order": { "__typename": "Order", "id": "ord_9f2", "status": "SHIPPED",
  "customer": { "__typename": "User", "id": "usr_31", "email": "ana@example.com" } } } }
```

Given that response, Apollo's `InMemoryCache` does three things. First it **derives a cache ID** for every object that has a `__typename` and a key: by default `` `${__typename}:${id ?? _id}` ``, giving `Order:ord_9f2` and `User:usr_31`. Second it **flattens** the tree into a record table, replacing nested objects with references:

```
ROOT_QUERY          { 'order({"id":"ord_9f2"})': { __ref: 'Order:ord_9f2' } }
Order:ord_9f2       { __typename, id, status: 'SHIPPED', customer: { __ref: 'User:usr_31' } }
User:usr_31         { __typename, id, email: 'ana@example.com' }
```

Third, every active query holds a **watcher**; on any write, the cache diffs affected records and re-broadcasts to watchers whose result actually changed. 🎯 This is the whole magic trick: two components on opposite sides of the app that both selected `Order.status` are both reading the *same field of the same record*, so one write updates both. There is no event bus, no invalidation graph — just shared mutable storage with change notification.

🔺 The client injects `__typename` into every selection set automatically (Apollo via `addTypename`, on by default; urql Graphcache and Relay do equivalent work). If you strip it — some teams do, to shrink payloads — normalization silently degrades to a document cache. That is the single most common "why doesn't my cache work" cause. Types without `id` need explicit configuration:

```ts
new InMemoryCache({
  typePolicies: {
    // Composite key: a line item is identified by its order + SKU.
    OrderLineItem: { keyFields: ['orderId', 'sku'] },
    Cart: { keyFields: [] },                       // singleton → cache ID "Cart:{}"
    Address: { keyFields: ['postalCode', ['country', 'isoCode']] },  // nested key path
    Money: { keyFields: false },                   // value object: stored inline, never normalized
    PageInfo: { keyFields: false },
  },
});
```

⚠️ `keyFields: false` is not a cop-out — it is the correct answer for value objects (`Money`, `GeoPoint`, `PageInfo`). Normalizing a `Money { amount, currency }` produces cache IDs like `Money:{"amount":499}` that collide across unrelated entities and cause genuinely spooky cross-contamination. 🔴 The reverse mistake is worse: a type with a *non-unique* `id` (per-parent sequence numbers, `"1"`, `"2"`, `"3"`) will merge unrelated entities into one record. Symptom: user A's data appearing under user B. Fix: globally unique IDs (see section 2) or a composite `keyFields`.

#### Fetch policies: a decision table

| Policy | Reads cache | Hits network | Writes cache | Correct when |
|---|---|---|---|---|
| `cache-first` (default) | yes | only on miss | yes | Stable reference data, entity detail pages already warmed by a list |
| `cache-and-network` | yes (renders immediately) | always | yes | Dashboards and lists where instant paint matters and staleness is visible-but-tolerable |
| `network-only` | no | always | yes | Post-mutation confirmation screens, checkout totals, anything where stale = wrong money |
| `no-cache` | no | always | **no** | One-shot sensitive reads (a decrypted secret, a signed URL) you must not leave in memory |
| `cache-only` | yes | never | n/a | Offline mode, and reading data another query already fetched without triggering a request |
| `standby` (Apollo) | yes | never, and does not update on broadcast | n/a | Temporarily parking a query without unmounting it |

🎯 The default answer for a list screen in 2026 is `cache-and-network`, not `cache-first`. `cache-first` on a list is how you ship an app where pulling to refresh does nothing. urql exposes the same four (`cache-first`, `cache-and-network`, `network-only`, `cache-only`); Relay names them `store-or-network`, `store-and-network`, `network-only`, `store-only`.

#### Why the mutation updated every view — and why sometimes it didn't

A mutation result is written into the cache exactly like a query result. If `updateOrderStatus` returns `Order { id status }`, the write lands on record `Order:ord_9f2`, watchers fire, done. Four reasons it fails, and the fix for each:

1. **The mutation didn't return the field the other view reads.** You returned `{ id, status }` but the sidebar reads `Order.updatedAt`. Nothing updates it; the record keeps the old value. 🎯 Fix: return the *full mutated entity* — a fragment shared between the query and the mutation is the clean version. This is why "return the entity, not a boolean" is the number-one mutation design rule (section 2).
2. **The type isn't normalized.** No `id`, no `keyFields` → the object is stored inline under `ROOT_MUTATION`, sharing nothing with the query result. Symptom: the mutation "works" but nothing re-renders anywhere.
3. **List membership changed.** Creating or deleting an entity does not change any *existing* record's fields — the list lives as an array of refs under a field like `ROOT_QUERY.orders({"status":"OPEN"})`, and the server never told the client that array changed. You must edit the list yourself.
4. **The field is stored under different arguments.** `orders(status: "OPEN")` and `orders(status: "ALL")` are different field entries. Writing one does not touch the other.

```ts
useMutation(CREATE_ORDER, {
  update(cache, { data }) {
    const newOrder = data?.createOrder?.order;
    if (!newOrder) return;
    cache.modify({
      fields: {                 // fieldName matching hits every argument variant of `orders`
        orders(existing = { edges: [] }, { toReference, storeFieldName }) {
          if (!storeFieldName.includes('"OPEN"')) return existing;
          const node = toReference(newOrder);          // resolves/creates Order:<id>
          return { ...existing, edges: [{ __typename: 'OrderEdge', node }, ...existing.edges] };
        },
      },
    });
  },
});

cache.evict({ id: cache.identify({ __typename: 'Order', id }) });   // deletion
cache.gc();
```

⚠️ `cache.evict` leaves **dangling references** in every list that pointed at the record. Apollo filters dangling refs out of *array* fields automatically on read, which is why eviction usually "just works" for lists; a dangling ref in a *scalar-position* field (`Order.customer`) makes the field unreadable and the whole query falls back to the network. Always follow eviction with `cache.gc()` in long-lived sessions or the record table grows monotonically. **The escape hatch hierarchy**, in order of preference: (1) return the full entity from the mutation; (2) `cache.modify` for list membership; (3) `cache.updateQuery` when you need the whole shape; (4) `refetchQueries: ['OrdersPage']` when correctness matters more than the extra round trip; (5) `client.resetStore()` when you have lost the plot (logout, tenant switch). 🔴 Teams that default to `refetchQueries` on every mutation turn a 1-request interaction into 4 and wonder why their mutation p95 is 900 ms. Measure before you reach for it; `awaitRefetchQueries: true` compounds it by serializing the refetch into the mutation's own latency.

### 7.3 Pagination in the cache

The classic bug: you call `fetchMore` for page 2 and page 1 vanishes — or worse, `orders(first: 20, after: "cur_40")` overwrites `orders(first: 20)` and your list flickers between windows. Cause: by default every distinct argument set is a distinct field entry, and Apollo's default merge for a field with the *same* arguments is "replace". You need a field policy that says which arguments identify the *list* versus which merely identify the *window*:

```ts
import { relayStylePagination } from '@apollo/client/utilities';

new InMemoryCache({
  typePolicies: {
    Query: {
      fields: {
        // keyArgs: which args make this a DIFFERENT list. 'first'/'after' are NOT.
        orders: relayStylePagination(['status', 'sortBy']),

        // Hand-rolled offset pagination, for when you don't have connections.
        products: {
          keyArgs: ['categoryId'],
          merge(existing: any[] = [], incoming: any[], { args }) {
            const merged = existing.slice(), offset = args?.offset ?? 0;
            for (let i = 0; i < incoming.length; i++) merged[offset + i] = incoming[i];
            return merged;   // sparse-safe: re-fetching page 2 overwrites page 2 in place
          },
        },
      },
    },
  },
});
```

🎯 `keyArgs` is the whole concept: **keyArgs are the identity of the collection; everything else is the cursor into it.** Get this wrong in the obvious direction (`keyArgs: false`, meaning "one list regardless of args") and filtered views bleed into each other — searching for "shoes" appends shoes to your unfiltered catalogue. Get it wrong the other way (default: all args) and every page is its own list. 📐 `relayStylePagination` handles `edges`, `pageInfo`, `startCursor`/`endCursor`, and both `after` and `before` directions, and it *deduplicates by cursor*. It does **not** handle sorting changes mid-stream, and it does not handle items being inserted server-side between page fetches — that is the well-known cursor-pagination duplicate/skip problem and no client cache can fix it (stable cursors on an immutable sort key are the fix; see section 2).

```tsx
const { data, fetchMore } = useQuery(ORDERS_PAGE, { variables: { status: 'OPEN', first: 20 } });
const onLoadMore = () => fetchMore({ variables: { after: data.orders.pageInfo.endCursor } });
```

⚠️ `fetchMore` supplies only the new variables — the field policy's `merge` does the appending. `fetchMore` with an `updateQuery` callback (the Apollo 2 style) still works but is deprecated in spirit — it runs *outside* the normalized field policy, so a second component reading the same list sees a different length. Put the merge in the field policy, always.

### 7.4 Optimism, errors, dedup, polling, offline

**Optimistic updates.** Apollo writes your `optimisticResponse` into a temporary cache layer, broadcasts, then *discards that layer entirely* when the real response arrives and replays the real write. Rollback is therefore free and automatic on error — you do not write undo logic.

```tsx
addToCart({
  variables: { productId, qty },
  optimisticResponse: {
    addToCart: { __typename: 'AddToCartPayload',
      cart: { __typename: 'Cart', id: cartId, itemCount: currentCount + qty,
              subtotal: { __typename: 'Money', amount: optimisticSubtotal, currency: 'USD' } } },
  },
});
```

⚠️ The optimistic response must be **shape-complete** for every field any active query reads, including `__typename` on every object. A missing field does not throw; it makes the optimistic layer produce a partial read, and the UI flashes a hole. 🎯 And never optimistically render anything the user will treat as a receipt — money moved, message delivered, order placed. Optimistic UI is for latency hiding on reversible actions (likes, reorder, toggles), not for lying about durable state.

**Error and loading modelling.** Two independent failure axes: transport (network down, 500, parse error) and GraphQL (`errors[]` alongside possibly-partial `data`). Apollo Client 3 wrapped both in a single `ApolloError` with `.networkError` and `.graphQLErrors`; **Apollo Client 4 (2025) split these into distinct error classes** — `CombinedGraphQLErrors`, `ServerError`, `ServerParseError` — so `if (error.graphQLErrors)` code must be rewritten to `if (error instanceof CombinedGraphQLErrors)`. AC4 also moved the React bindings to the `@apollo/client/react` entry point and dropped `onCompleted`/`onError` from `useQuery`. Plan a day for the codemod, not an hour.

📐 Set `errorPolicy: 'all'` on queries that select nullable federated/aggregated fields, otherwise a single nulled field discards the entire `data` object in your component and you render an error page for a working screen; `errorPolicy: 'none'` (the default) is right for mutations. Model errors that the *user* can act on as schema types (union payloads, section 2) and let `errors[]` carry only the ones that mean "an engineer must look at this". Your client code should then have exactly one generic error boundary and many specific, typed, in-form error branches.

**Deduplication.** Apollo dedupes identical in-flight `(query, variables)` pairs (`queryDeduplication: true` by default). urql v4 folded the old `dedupExchange` into `@urql/core` — it is always on now. This matters more than it sounds: a list page where 12 rows each render an avatar component running the same `UserAvatar` query fires 1 request, not 12. It is *not* batching — for batching multiple *different* operations into one HTTP request see section 6, and be aware that request batching couples unrelated queries' latency to the slowest member.

**Polling vs subscriptions.** 🎯 The rule: poll until you can prove you need push. A `pollInterval: 15000` on one query is ~4 requests/min/client, fully cacheable, stateless, survives deploys, and costs your ops team nothing. A subscription is a long-lived connection that pins server memory, breaks on every rolling restart, needs its own auth refresh story, and cannot be CDN-cached. 📐 Rough crossover: if the update needs to land in under ~5 seconds *and* the data changes for reasons the user did not cause (live chat, auction bids, collaborative cursors, delivery tracking), subscribe. Otherwise poll — and use `pollInterval` with `skip` when the tab is hidden (`document.visibilityState`), because otherwise 40k background tabs will happily DDoS you.

**Offline.** `apollo3-cache-persist` (AsyncStorage/localStorage) gives you a warm cache on boot; urql's `offlineExchange` in Graphcache additionally queues mutations and replays them on reconnect. Neither solves conflict resolution. ⚠️ Persisting a normalized cache across app versions is a live hazard: the persisted records were written against the *old* schema. Always store a schema/app version alongside the cache and hard-purge on mismatch — silent shape drift in a persisted cache produces bugs that only reproduce on devices that upgraded, which is to say, only in production.

### 7.5 Fragment colocation and the component-data model

The single most important frontend idea in GraphQL: **a component declares its own data requirements as a fragment, and its parent composes them.** The route does one round trip; every component still owns its fields.

```tsx
// components/OrderRow.tsx
import { graphql, type FragmentType, getFragmentData } from '@/gql';

export const OrderRowFragment = graphql(`
  fragment OrderRow_order on Order {
    id  status  placedAt
    total { amount currency }
    customer { id displayName }
  }
`);

export function OrderRow(props: { order: FragmentType<typeof OrderRowFragment> }) {
  const order = getFragmentData(OrderRowFragment, props.order);   // unmask
  return (
    <tr><td>{order.id}</td><td>{order.status}</td>
        <td>{formatMoney(order.total)}</td><td>{order.customer.displayName}</td></tr>
  );
}
```

```tsx
// routes/OrdersPage.tsx
const OrdersPageQuery = graphql(`
  query OrdersPage($status: OrderStatus!, $first: Int!, $after: String) {
    orders(status: $status, first: $first, after: $after) {
      edges { node { id ...OrderRow_order } }
      pageInfo { endCursor hasNextPage }
    }
  }`);

const { data } = useQuery(OrdersPageQuery, { variables: { status: 'OPEN', first: 20 } });
return <tbody>{data?.orders.edges.map(e => <OrderRow key={e.node.id} order={e.node} />)}</tbody>;
```

🎯 **Fragment masking** is what makes this scale. `FragmentType<typeof OrderRowFragment>` is an opaque branded type: `OrderRow` *cannot* read `order.internalNotes` even if the parent query happened to fetch it, because TypeScript does not expose it until `getFragmentData` unmasks. Relay has enforced this since forever; GraphQL Code Generator's `client-preset` brought it to everyone else (the unmask function is `useFragment` by default, commonly aliased to `getFragmentData` so it isn't mistaken for a React hook and doesn't trip `react-hooks/rules-of-hooks`). Why it matters at scale: without masking, a component reads whatever its parent fetched, so **no field is ever provably unused** and no field is ever safely deletable. With masking, "is this field used?" is answerable by grepping fragments, and moving a component to a new screen carries its data requirements with it automatically. That is the difference between a schema you can garbage-collect and one that only grows.

📐 Worked example from a real migration: an orders console rendered 7 sibling components, each with its own `useQuery`. Route load: 7 HTTP requests, 310 kB total, heavy field overlap (customer records fetched 4×), p95 time-to-interactive 840 ms. Collapsed into one query with 7 fragments: 1 request, 96 kB (normalization dedupes the overlap at the wire level too, because you selected each entity once), p95 210 ms. ⚠️ The counter-pressure: one giant route query means one slow field blocks everything. That is exactly what `@defer` is for — put the slow, below-the-fold fragment behind `@defer` (status and client support caveats in section 4) or split it into a second query with `cache-and-network`.

### 7.6 Codegen, TypedDocumentNode and CI wiring

```ts
// codegen.ts
import type { CodegenConfig } from '@graphql-codegen/cli';

const config: CodegenConfig = {
  schema: process.env.SCHEMA_URL ?? './schema.graphql',
  documents: ['src/**/*.{ts,tsx}', '!src/gql/**'],
  ignoreNoDocuments: true,
  generates: {
    './src/gql/': {
      preset: 'client',
      presetConfig: {
        fragmentMasking: { unmaskFunctionName: 'getFragmentData' },
        persistedDocuments: true,          // emits persisted-documents.json: hash -> document
      },
    },
  },
};
export default config;
```

```jsonc
// .eslintrc — @graphql-eslint/eslint-plugin, applied to the GraphQL documents
{ "rules": {
    "@graphql-eslint/no-anonymous-operations": "error",   // non-negotiable, see 7.9
    "@graphql-eslint/no-deprecated": "error",             // using a @deprecated field fails CI
    "@graphql-eslint/require-selections": "error",        // was require-id-when-available pre-v4
    "@graphql-eslint/unique-operation-name": "error",
    "@graphql-eslint/no-unused-fragments": "error"
} }
```

The `client-preset` generates a single `graphql()` function with overloads for every document string in your codebase, returning a `TypedDocumentNode<TResult, TVariables>`. Every client that understands `TypedDocumentNode` — Apollo Client, urql, `graphql-request`/Graffle, TanStack wrappers — then infers `data` and `variables` with zero per-hook generics. 🎯 The old `@graphql-codegen/typescript-react-apollo` preset (one generated hook per operation) is legacy; it doubled bundle size and made fragment masking impossible. If you are on it, migrating is a weekend and worth it. `persistedDocuments: true` writes a manifest mapping SHA-256 hash → document text. Ship the manifest to the server (Apollo's persisted-query list, Yoga's `usePersistedOperations`, Hive's app deployments) and the client sends only the hash. This is *trusted documents*, and it is both a payload win and the strongest security control in the whole stack — arbitrary-query attacks stop existing (see section 6 for enforcement details).

**Wire it into CI so schema drift breaks the build, not production:**

```yaml
- run: npm run codegen                                  # against the schema the server will actually run
- run: git diff --exit-code src/gql || (echo "codegen drift: run npm run codegen" && exit 1)
- run: npx tsc --noEmit                                 # a removed field is now a type error
- run: npx eslint --ext .ts,.tsx src                    # the @graphql-eslint rules above
```

🔴 The one-line `git diff --exit-code` check is the highest-value CI step in this entire section. Without it, codegen output drifts from the schema, someone regenerates six weeks later, 400 type errors appear at once, and the team disables strict mode.

### 7.7 Testing strategy across the stack

An opinionated allocation, because "test everything at every layer" is how you get a 40-minute CI:

| Layer | What it catches | Cost | Verdict |
|---|---|---|---|
| Resolver unit tests | Pure business logic branches | Cheap | Only for resolvers with real logic; skip trivial field resolvers |
| **Operation integration tests** (real schema + real DB) | Wiring, auth, N+1, nullability, serialization | Medium | 🎯 **Where 70% of your budget goes** |
| SDL snapshot | Accidental breaking changes in a PR | Trivial | Always |
| Registry checks vs live traffic | Breaking changes that *matter* | Low | Always (7.8) |
| Mocked-schema tests (`@graphql-tools/mock`) | Frontend before backend exists | Cheap | Useful, expires fast |
| MSW client tests | Component states: loading/error/empty/paginated | Medium | Yes, for stateful components |
| E2E (Playwright) | Real network, real auth, real cache | Expensive | A handful of critical journeys only |

**Integration test — the workhorse.** Execute real operations against the real schema with a real (ephemeral, per-worker) database:

```ts
import { ApolloServer } from '@apollo/server';
import assert from 'node:assert';

const server = new ApolloServer({ schema });   // no listen() needed

it('returns only the caller’s orders, newest first', async () => {
  const { customer, orders } = await seedOrders(db, { count: 3 });
  const res = await server.executeOperation(
    { query: ORDERS_PAGE, variables: { status: 'OPEN', first: 20 } },
    { contextValue: { userId: customer.id, loaders: makeLoaders(db) } },   // fresh loaders per request
  );
  assert(res.body.kind === 'single');                       // AS4: discriminated union
  expect(res.body.singleResult.errors).toBeUndefined();
  expect(res.body.singleResult.data?.orders.edges).toHaveLength(3);
});
```

⚠️ Two Apollo Server 4 gotchas. First, `executeOperation` **does not run the HTTP layer** — no headers, no CSRF prevention, no `context` function; if your auth lives in the `context` function, call it explicitly in the test or you will ship an endpoint that authorizes nothing while every test passes. Second, `res.body.kind` is `'single'` or `'incremental'`; forgetting the assert leaves `singleResult` untyped and your expectations vacuous. 🎯 And the highest-value assertion in the whole file is not on data — it is on **query count**: wrap the DB in a counting proxy and assert `expect(db.queryCount).toBeLessThan(5)` for a 20-row list. That test fails the day someone removes a DataLoader (section 3), which is the single most common production performance regression in GraphQL.

**SDL snapshot** — 4 lines, catches an entire class of accidents. The `lexicographicSortSchema` wrapper is load-bearing: without it, reordering resolvers churns the snapshot and people start updating it reflexively, which defeats the point.

```ts
import { printSchema, lexicographicSortSchema } from 'graphql';
it('schema has not changed unintentionally', () => {
  expect(printSchema(lexicographicSortSchema(schema))).toMatchSnapshot();
});
```

**Mocking a schema for frontend work.** `createMockStore` gives *stable* mocks — the same `Order:ord_1` across queries — which is what makes mock-driven frontend work survive contact with a normalized cache.

```ts
import { addMocksToSchema, createMockStore } from '@graphql-tools/mock';
const store = createMockStore({ schema, mocks: { Money: () => ({ amount: 4999, currency: 'USD' }) } });
const mocked = addMocksToSchema({ schema, store, resolvers: (s) => ({ Query: { order: () => s.get('Order', 'ord_1') } }) });
```

**MSW for component tests** (v2 API):

```ts
import { graphql, HttpResponse } from 'msw';
export const handlers = [
  graphql.query('OrdersPage', ({ variables }) => HttpResponse.json({
    data: { orders: { edges: [], pageInfo: { endCursor: null, hasNextPage: false } } } })),
  graphql.mutation('CreateOrder', () => HttpResponse.json({
    data: null, errors: [{ message: 'Insufficient inventory', extensions: { code: 'OUT_OF_STOCK' } }] })),
];
```

⚠️ MSW matches on **operation name**. Anonymous operations are unmockable by name — another reason for the lint rule. And if you enable persisted documents in dev, MSW sees a hash and no document; keep persisted operations off in the test environment or match on the hash.

**Testing subscriptions** — skip the WebSocket entirely for logic tests:

```ts
import { subscribe, parse } from 'graphql';
const iter = await subscribe({ schema, document: parse(ORDER_STATUS_SUB), contextValue: ctx, variableValues: { id } });
assert(Symbol.asyncIterator in iter);
await advanceOrderTo(db, id, 'SHIPPED');
const { value } = await iter.next();
expect(value.data.orderStatusChanged.status).toBe('SHIPPED');
await iter.return?.();                  // 🔺 always close, or the test worker hangs
```

Then have exactly *one* E2E test that proves the real `graphql-ws` transport, auth handshake and reconnect work. Transport bugs and resolver bugs are different bugs; test them at different layers.

### 7.8 Schema governance in CI

A registry is not optional past two teams. The three real choices: **Apollo Studio/GraphOS** (`rover graph check` / `rover subgraph check`), **GraphQL Hive** (open-source, self-hostable, `hive schema:check` / `hive schema:publish`), or **self-hosted** (`graphql-inspector diff` + your own storage — fine for breaking-change detection, but you will not get usage-based checks without building traffic collection yourself). The mechanism that matters: 🎯 **breaking-change detection against real operation traffic.** Deleting `User.fullName` is a *categorical* breaking change but a *practical* non-event if no operation in the last 30 days selected it. Both Studio and Hive collect executed operations from your server, so the check answers "will this break anyone?" rather than "is this theoretically breaking?" — Hive calls this conditional breaking changes, with a configurable usage percentage and time window; Studio checks against operations in a window (📐 default 7 days, configurable to 90) and reports affected clients by name.

```yaml
# .github/workflows/schema.yml
- run: npx graphql-inspector diff git:origin/main:schema.graphql schema.graphql   # fast, no network
- run: rover subgraph check my-graph@prod --name orders --schema ./schema.graphql # composition + traffic
# on merge to main, after deploy:
- run: rover subgraph publish my-graph@prod --name orders --schema ./schema.graphql --routing-url https://orders.internal/graphql
```

**The PR workflow that actually works:**

1. Author changes SDL → CI runs composition check (does the supergraph still build? see section 5) and a traffic-aware breaking check.
2. A *breaking* result requires an explicit label plus a named approver from the graph-owning group — CODEOWNERS on `**/schema.graphql` is the enforcement point.
3. Adding a field: auto-approve. Deprecating: auto-approve. **Removing**: blocked unless 30-day usage is zero *and* the field has carried `@deprecated` for the agreed window.
4. Publish to the registry happens **after** the service deploys, never before — publish-then-deploy means the router routes to a field that does not exist yet.
5. A weekly deprecation dashboard (both Studio and Hive render one) lists deprecated fields with usage counts by client name and version. That report is the input to your removal queue; without it, `@deprecated` is a comment.

⚠️ The failure mode is CI theatre: checks that always pass because the traffic window is empty (nobody wired up usage reporting) or because everyone force-merges. Audit the last 20 breaking-change overrides quarterly; if the number is high, your schema has no owner (see 7.13).

### 7.9 Observability

**What to instrument, in priority order.** Everything below should be dimensioned by `operation_name` and `client_name`/`client_version`:

| Signal | Why | Cardinality risk |
|---|---|---|
| Operation latency p50/p95/p99 | The only number users feel | Low (bounded by operation count) |
| Error rate by `extensions.code` | Distinguishes `UNAUTHENTICATED` (client bug) from `INTERNAL_SERVER_ERROR` (yours) | Low |
| Error rate by **field path** | GraphQL returns HTTP 200 with errors — your load balancer's 5xx graph is blind | 🔴 Medium-high; cap the path set |
| Resolver duration by `Type.field` | Finds the one slow field inside a fast-looking operation | High — sample it |
| Complexity/depth score per operation | Leading indicator of abuse and of a client that added a nested loop | Low |
| Request document size + response size | Payload regressions are invisible until mobile complains | Low |
| DataLoader batch size & hit rate | N+1 regressions, cross-request cache leaks | Low |
| Active subscription count / connection age | Memory leaks and deploy-time reconnect storms | Low |

🎯 **HTTP 200 is the defining operational hazard of GraphQL.** Every existing dashboard, alert and SLO your company owns is keyed on status codes, and GraphQL returns 200 for a request where all five fields errored. Day one of running a graph in production: emit a `graphql.errors` counter and alert on *that*, not on 5xx. (The GraphQL-over-HTTP spec's `application/graphql-response+json` media type does allow non-200 for request errors — but *field* errors are still 200 by design.)

**OpenTelemetry:**

```ts
import { NodeSDK } from '@opentelemetry/sdk-node';
import { GraphQLInstrumentation } from '@opentelemetry/instrumentation-graphql';
new NodeSDK({ instrumentations: [
  new GraphQLInstrumentation({
    mergeItems: true,                 // one span for 200 list items, not 200 spans
    ignoreTrivialResolveSpans: true,  // skip default property-getter resolvers
    depth: 2,                         // 🔺 only span resolvers within 2 levels of the root
    allowValues: false,               // ⚠️ default false — do NOT flip it on, variables leak PII
  }),
]}).start();
```

📐 `depth: 2` and `ignoreTrivialResolveSpans` are not tuning niceties. A 300-item list with 8 fields each is 2,400 resolver spans in one trace; unbounded, GraphQL auto-instrumentation is the most reliable way to melt a tracing bill in a single afternoon. 🔴 One team I know went from 4 GB/day to 190 GB/day of span data on a single deploy that enabled default resolver spans. On Yoga/envelop use `@graphql-yoga/plugin-opentelemetry` or `@envelop/opentelemetry`; on Apollo Server use `ApolloServerPluginUsageReporting` for Studio, and `ApolloServerPluginInlineTrace` on federated subgraphs so the router can stitch per-subgraph field timings into one federated trace.

**Operation names are load-bearing.** Aggregation is by operation name; anonymous operations collapse into one bucket labelled `-` that is simultaneously your busiest and least useful metric. Forbid them at the server, not just the linter:

```ts
const requireOperationName: ApolloServerPlugin = {
  async requestDidStart() {
    return {
      async didResolveOperation({ request, operation }) {
        if (!request.operationName && operation.name == null)
          throw new GraphQLError('Anonymous operations are not permitted',
            { extensions: { code: 'BAD_USER_INPUT', http: { status: 400 } } });
      },
    };
  },
};
```

📐 Enforce a naming convention too: `<Screen><Purpose>` (`OrdersPageQuery`, `CheckoutSubmitMutation`). At 2.1M ops/day across 340 distinct names, the top 5 names were 71% of traffic — that concentration is what makes per-operation SLOs tractable, and it only exists if names are stable. **Sampling:** Head-based 1–5% for baseline latency distribution, plus tail-based sampling that keeps 100% of traces containing an error or exceeding a per-operation latency threshold, plus a **per-operation-name floor** (at least N traces/hour per name) so your rare-but-critical `RefundOrderMutation` is not statistically invisible. Metrics stay unsampled — they are cheap; traces are what you sample.

**A useful trace, and what it tells you:**

```
POST /graphql  OrdersPageQuery                                     742 ms
├─ graphql.parse                                                     1 ms
├─ graphql.validate                                                  3 ms
├─ graphql.execute                                                 736 ms
│  ├─ Query.orders                                                  38 ms
│  │  └─ db.query  SELECT * FROM orders WHERE ... LIMIT 20          36 ms
│  ├─ Order.customer  (batched, 20 items)                           12 ms
│  │  └─ db.query  SELECT * FROM users WHERE id = ANY($1)           10 ms
│  └─ Order.recommendedProducts  (batched, 20 items)               681 ms  ← the answer
│     ├─ http.client  POST recs-svc/v2/recommend                   214 ms
│     ├─ http.client  POST recs-svc/v2/recommend                   231 ms   ⚠️ not batched
│     └─ http.client  POST recs-svc/v2/recommend                   236 ms
```

🎯 Three properties make this trace useful and most traces useless: (1) the root span is named by **operation**, not by route (`POST /graphql` alone tells you nothing — every request has that route); (2) resolver spans carry batch sizes so you can see a DataLoader working or not working; (3) downstream HTTP/DB spans are children, so "which call caused the slowness" is a visual answer rather than an investigation. Propagate W3C `traceparent` on every outbound call, and stamp the operation name into your downstream services' logs — then a slow `recs-svc` alert can be attributed to the *GraphQL operation* that generated the load, which is the question your platform team will actually ask.

### 7.10 The 3am runbook

**"One field got slow."** Pull the field's resolver latency percentiles from tracing, split by operation name — a field is often only slow in one operation because that operation requests 200 of them. Check DataLoader batch size for that field: if `batch_size == 1`, someone created the loader per-resolver instead of per-request, or is calling `.load()` inside an `await` in a loop (section 3). Then check whether an *input distribution* changed — a customer with 40,000 orders will make a `first: 100` query behave nothing like the median. Complexity score p99 for that operation is the fastest proxy.

**"Error rate spiked after a client release."** Group errors by `extensions.code` × `client_version`. If it is one version and code `GRAPHQL_VALIDATION_FAILED`, a client shipped a query against a schema that has not deployed yet — check whether the registry publish raced the service deploy. If it is `BAD_USER_INPUT`, a variable type changed. If it is `INTERNAL_SERVER_ERROR` confined to one version, the new client is requesting a field/arg combination nothing exercised before (nulls in a list, a huge `first:`). Roll back the *client* if you can; clients are usually easier to revert than schemas.

**"The graph is timing out."** Distinguish *all operations slow* (shared dependency: DB pool exhausted, a downstream service, GC pressure) from *one operation slow* (see above). Check in-flight request count and event-loop lag first — Node graphs die of event-loop starvation from JSON serialization of huge responses far more often than from CPU. Then check response sizes: a single client that started requesting a 12 MB response will take the whole process down, and complexity limits (section 6) are the permanent fix.

**"A deploy broke a field for one client version."** Diff the schema against the registry for the deploy window. Query usage-by-client for the affected field. If an old client selects a field you removed, roll forward with the field restored and `@deprecated`, not backward — half-deployed schema rollbacks in a federated graph create composition errors that are worse than the original bug. Then find out why the registry check passed: usually the traffic window was too short to see a monthly-active mobile cohort.

### 7.11 Deployment, versioning and client skew

GraphQL has no `/v2`. Its versioning story is **continuous evolution**: add fields freely, deprecate slowly, remove only with evidence. Three rules make that safe. **Deploy order.** Adding a field: deploy the server → publish the schema → then ship clients that use it. Removing a field: ship clients that stop using it → wait out the client tail → remove from the server → publish. 🎯 Inverting either order is the mechanism behind almost every "field doesn't exist" incident.

**Client version skew is the real constraint, and mobile is where it bites.** 📐 Typical numbers: a web SPA's old-version tail is gone in 24 hours (or 2 weeks for a pinned corporate browser). An iOS/Android app's tail is 🔺 **6–18 months**, and even with forced upgrades you will have users on a build from last year. Concretely: after 90 days a healthy app has ~95% of users on one of the last 3 versions; the last 5% takes another 9 months. Your removal window is therefore governed by the slowest client you refuse to break, and that decision (do we force-upgrade? do we support 12 months?) is a product decision that must be made explicitly, once, and written down. Send identity on every request so this is measurable — Apollo Client accepts `new ApolloClient({ name: 'ios-consumer', version: '7.14.2' })`, which sets the `apollographql-client-name` and `apollographql-client-version` headers that Studio and Hive aggregate on. Without those headers, "who still uses this field" is unanswerable and you will never delete anything.

**The deprecation-to-removal lifecycle.**

```graphql
type User {
  fullName: String! @deprecated(reason: "Ambiguous for non-Western names. Use givenName/familyName. Removal: 2026-11-01.")
  givenName: String!  familyName: String!
}
```

📐 A workable timeline: deprecate with a **date in the reason string** → announce in the schema changelog → `@graphql-eslint/no-deprecated` fails new client usage immediately → chase remaining consumers by client name from the usage dashboard → remove when 30-day usage is 0. Minimum 90 days for web-only fields, 12 months for anything a mobile build touches. ⚠️ A `@deprecated` with no date and no owner is never removed; every schema over three years old is 30–50% dead fields, and every one of those fields is still executing resolvers.

**Feature flags in the schema.** Do *not* create `orderV2` or a `experimentalCheckout: Boolean` argument that changes return shapes. Add the new field alongside the old one, gate it in the resolver (return `null` or throw `FORBIDDEN` for users outside the flag), and let the client select it based on its own flag state. The schema stays stable; the flag lives in the resolver and in the client's `@include(if: $flagEnabled)`. Deleting the loser is then a normal deprecation.

### 7.12 Migrating a REST API to GraphQL incrementally

The strangler pattern, concretely: stand up a GraphQL service *in front of* your existing REST APIs. Its resolvers are HTTP clients. Nothing about the backend changes on day one.

1. **Pick one screen, not one domain.** A screen has a bounded field list, a real latency budget, and a stakeholder. "Migrate the user service" has none of those and will run for a year.
2. **Put the seam at aggregation.** Resolvers call REST; a per-request DataLoader batches `GET /users/:id` into `GET /users?ids=` where the REST API supports it and simply caches within the request where it does not. 🔴 This is where the honest cost shows: GraphQL adds a network hop, so a screen that made 1 REST call now makes 1 GraphQL call that makes 1 REST call and is *slower*. The win only materialises when the screen replaces 5–9 REST calls with one, or when it stops over-fetching 300 kB to render 12 kB. If neither is true for your screen, do not migrate that screen.
3. **Run both indefinitely.** REST keeps serving webhooks, file uploads, binary responses, server-to-server integrations and third-party partners. 🎯 The correct end state for most companies is *not* "all GraphQL" — it is GraphQL for first-party clients and REST for everything with a contract you do not control.
4. **Know when to stop.** Stop when the remaining REST endpoints are ones no first-party client calls, or ones where GraphQL adds nothing (single-resource CRUD, file transfer, public partner APIs where every consumer wants a stable versioned contract).

Honest failure modes, all of which I have watched happen: (a) **the 1:1 REST mirror** — a schema of `getUser`, `getUserOrders`, `getOrderById` that is REST with extra steps and none of the graph traversal that justifies it; (b) **latency multiplication** — a nested resolver chain that turns one screen into 40 sequential internal HTTP calls, because nobody added DataLoader batching at the REST boundary; (c) **caching regression** — the REST endpoints were CDN-cached at 92% hit rate and the GraphQL POST endpoint is cached at 0%, so origin load quadruples (persisted queries over GET plus CDN support is the fix; section 6); (d) **auth drift** — authorization was in the REST layer and the GraphQL layer re-implements 80% of it, subtly differently; (e) **no owner**, so the schema becomes a union of whatever each team needed that quarter. And the counter-argument deserves its due: teams moving to **tRPC** or back to REST are usually optimising for a case where GraphQL's core trade is bad — a single first-party TypeScript client, one backend, no third-party consumers. There, tRPC gives end-to-end types with no schema language, no resolver layer, no N+1 class of bug, no query-cost problem, and a 3 kB client. GraphQL earns its complexity when you have **many heterogeneous clients** (web + iOS + Android + partners) with **divergent field needs** and **multiple backing services**. If you have one client and one service, GraphQL is a tax you are paying for optionality you may never exercise. Say that out loud in the design review rather than discovering it in year two.

### 7.13 Anti-patterns, and what they cost

- **GraphQL as a database proxy.** Generating a schema from your tables (or exposing the ORM directly) makes your public API your storage schema: every column rename is a breaking change, every join is an unbounded query, and there is no place to put business logic. It demos beautifully and calcifies within a quarter. The schema is a product surface; design it (section 2).
- **No complexity limits on a public graph.** A single query with 6 nested connections at `first: 100` is 10¹² potential nodes. 🔴 You do not need an attacker for this — one enthusiastic frontend engineer and one afternoon will do it. Depth + complexity limits + persisted operations, on day one, not after the incident (section 6).
- **One giant `resolvers.ts`.** Past ~2,000 lines nobody can find anything, merge conflicts are constant, and ownership is impossible to express in CODEOWNERS. Split by type, colocated with the domain module — and stop calling the schema "internal": "it's just our frontend, we can change it whenever" is true right up until the second consumer.
- **Subscriptions for everything.** Each subscription is a stateful connection with its own auth lifetime, its own backpressure story, and its own behaviour during a rolling deploy (all of them reconnect at once — 🔴 thundering herd on every release unless you stagger reconnects with jitter). Poll unless you can defend the alternative.
- **Ignoring mobile clients.** The team that ships schema changes weekly against a web client will eventually delete a field a 9-month-old iOS build still requests. Mobile is a *permanent* constraint on your removal velocity; discover it in a planning meeting, not from App Store reviews.
- **No owner for the graph.** The most expensive one here. Without a named group reviewing schema PRs, a federated graph becomes N disconnected subgraphs sharing a URL: three `User` types, five naming conventions, no shared `Node` interface, no pagination consistency. Governance is a person, not a linter.
- **Premature federation.** Federation solves an *organisational* problem — multiple teams shipping independently into one graph. With one team it buys you a router hop, a composition build step, `@key`/entity-resolver ceremony and a distributed-tracing requirement, in exchange for nothing. 🎯 The trigger is the second team blocked on the first team's deploy, not the second service.
- **Optimising the wrong layer.** The most common GraphQL performance postmortem is a team that spent three weeks on response caching, CDN configuration and query cost analysis when the actual problem was one missing DataLoader turning a 20-row list into 4,000 queries. Instrument first (7.9), then optimise the thing the trace points at.


---


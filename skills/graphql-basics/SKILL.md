---
name: graphql-basics
description: Design GraphQL schemas, resolvers, and clients while avoiding N+1 queries and auth leaks.
---

# GraphQL Basics

## When to use

- Adding a GraphQL API or evaluating it against REST for a project.
- Designing schema types, queries, mutations, and pagination.
- Writing resolvers backed by a database or other services.
- Fixing N+1 queries, slow fields, or authorisation gaps.
- Consuming a GraphQL API from a web or mobile client.

## Workflow

1. Design the schema around client needs: types, fields, and relationships first; keep field names in `camelCase` and types in `PascalCase`.
2. Make fields non-null (`String!`) only when the value is guaranteed; a non-null failure nulls the whole parent object.
3. Implement resolvers as thin functions delegating to service/data layers, with the authenticated user on the context object.
4. Authorise inside resolvers or a schema layer per field/object — hiding a field in the client does not protect it.
5. Batch and cache data loading with DataLoader to prevent N+1 queries when resolving lists of related objects.
6. Paginate lists with cursor connections (`edges`, `node`, `pageInfo`) or at minimum `limit`/`offset` with a maximum page size.
7. Return user errors as structured results or typed errors with codes; reserve thrown errors for unexpected failures.
8. Validate and limit queries in production: depth limit, complexity cost, and disable introspection if the API is private.
9. Version by evolving the schema: add fields freely, deprecate with `@deprecated(reason: ...)`, remove only after clients migrate.
10. Test resolvers with integration tests executing real operations against a test database, including unauthorised cases.

```graphql
type User {
  id: ID!
  name: String!
  posts(first: Int = 20, after: String): PostConnection!
}

type Post {
  id: ID!
  title: String!
  author: User!
}

type Query {
  me: User
  post(id: ID!): Post
}

type Mutation {
  createPost(input: CreatePostInput!): Post!
}

input CreatePostInput {
  title: String!
  body: String!
}
```

```js
const resolvers = {
  Query: {
    me: (_, __, ctx) => ctx.user,
    post: (_, { id }, ctx) => ctx.loaders.postById.load(id),
  },
  Post: {
    author: (post, _, ctx) => ctx.loaders.userById.load(post.authorId),
  },
};
```

## Quality checks

- [ ] Schema is documented with descriptions on types and fields.
- [ ] Every resolver checks authorisation for the data it returns.
- [ ] List fields paginate with an enforced maximum size.
- [ ] N+1 patterns are batched with DataLoader or joins.
- [ ] Depth/complexity limits protect the server from abusive queries.
- [ ] Deprecated fields carry a reason and a removal plan.

## Pitfalls

- Exposing database models directly as GraphQL types, leaking internal fields.
- N+1 queries hidden behind innocent-looking nested fields.
- Making everything nullable, pushing null-checks onto every client.
- No query limits, allowing one request to traverse the whole graph.
- Mutations that accept a `userId` argument instead of using the authenticated context.
- Breaking clients by renaming or removing fields without deprecation.

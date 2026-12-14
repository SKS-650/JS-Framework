# 🔮 GraphQL — The Complete Guide

> 🌐 **A query language for your API — ask for exactly what you need**
> Created by Facebook (Meta) · The modern alternative to REST APIs

---

## 📋 Table of Contents

1. [What is GraphQL?](#what-is-graphql)
2. [GraphQL vs REST](#graphql-vs-rest)
3. [Installation & Setup](#installation--setup)
4. [Schema Definition Language (SDL)](#schema-definition-language-sdl)
5. [Queries](#queries)
6. [Mutations](#mutations)
7. [Subscriptions](#subscriptions)
8. [Resolvers](#resolvers)
9. [Arguments & Variables](#arguments--variables)
10. [Fragments](#fragments)
11. [Directives](#directives)
12. [Apollo Server (Backend)](#apollo-server-backend)
13. [Apollo Client (Frontend)](#apollo-client-frontend)
14. [Authentication & Authorization](#authentication--authorization)
15. [DataLoader (N+1 Problem)](#dataloader-n1-problem)
16. [Schema Design Best Practices](#schema-design-best-practices)
17. [Testing GraphQL](#testing-graphql)
18. [Best Practices](#best-practices)

---

## 🧠 What is GraphQL?

**GraphQL** is a **query language for APIs** and a runtime for executing those queries with your existing data. It was developed by Meta in 2012 and open-sourced in 2015.

> 💡 With REST, the server decides what data to send. With GraphQL, the **client decides** exactly what data it needs — no more, no less.

### 🔬 The Core Idea
```graphql
# 🔴 REST Problem: Over-fetching
GET /api/users/42
# Returns ALL user fields even if you only need name + avatar

# 🟢 GraphQL Solution: Request exactly what you need
query {
  user(id: "42") {
    name       # ✅ Only these fields
    avatar     # ✅ come back
  }
}
```

---

## ⚖️ GraphQL vs REST

| Feature | REST 🔵 | GraphQL 🔮 |
|---|---|---|
| Data fetching | Fixed endpoints, fixed responses | Flexible — request exactly what you need |
| Over-fetching | ❌ Common problem | ✅ Eliminated |
| Under-fetching | ❌ Requires multiple requests | ✅ Fetch everything in one request |
| API versioning | Needed (`/v1`, `/v2`) | Usually not needed |
| Schema | Optional (OpenAPI/Swagger) | Required & introspectable |
| Learning curve | 🟢 Low | 🟡 Medium |
| Caching | 🟢 HTTP caching built-in | 🟡 Requires extra setup |
| File uploads | 🟢 Simple | 🟡 More complex |
| Real-time | Via WebSocket (manual) | ✅ Subscriptions built-in |

> ✅ **Use GraphQL when:** clients have varied data needs, you're building mobile apps, you have a complex domain model.
> ✅ **Use REST when:** simplicity matters, heavy file uploads, strong HTTP caching needs.

---

## 🚀 Installation & Setup

```bash
# Server: Apollo Server + Express
npm install @apollo/server express graphql @graphql-tools/schema
npm install --save-dev @graphql-codegen/cli typescript

# Or standalone Apollo Server 4
npm install @apollo/server graphql

# Client: Apollo Client (React)
npm install @apollo/client graphql

# Alternative server: GraphQL Yoga
npm install graphql-yoga graphql
```

---

## 📋 Schema Definition Language (SDL)

The schema is the contract between client and server.

```graphql
# ─── Scalar Types ─────────────────────────────────────────────────────────────
# Built-in: String, Int, Float, Boolean, ID
# Custom scalars:
scalar DateTime
scalar JSON
scalar Upload

# ─── Enums ────────────────────────────────────────────────────────────────────
enum Role {
  ADMIN
  EDITOR
  USER
}

enum PostStatus {
  DRAFT
  PUBLISHED
  ARCHIVED
}

# ─── Types ────────────────────────────────────────────────────────────────────
type User {
  id:        ID!          # ! = Non-nullable (required)
  name:      String!
  email:     String!
  role:      Role!
  avatar:    String       # Nullable (optional)
  posts:     [Post!]!     # Non-null list of non-null posts
  followers: [User!]!
  createdAt: DateTime!
}

type Post {
  id:        ID!
  title:     String!
  content:   String!
  status:    PostStatus!
  author:    User!        # Relationship
  tags:      [String!]!
  viewCount: Int!
  publishedAt: DateTime
  createdAt: DateTime!
  updatedAt: DateTime!
}

# ─── Input Types (for mutations) ──────────────────────────────────────────────
input CreatePostInput {
  title:   String!
  content: String!
  tags:    [String!]
  status:  PostStatus = DRAFT
}

input UpdatePostInput {
  title:   String
  content: String
  tags:    [String!]
  status:  PostStatus
}

input PaginationInput {
  page:  Int = 1
  limit: Int = 10
}

# ─── Query Type (read operations) ─────────────────────────────────────────────
type Query {
  # Users
  me:              User
  user(id: ID!):   User
  users(pagination: PaginationInput, role: Role): UserConnection!

  # Posts
  post(id: ID!):   Post
  posts(pagination: PaginationInput, status: PostStatus): PostConnection!
  myPosts:         [Post!]!
}

# ─── Mutation Type (write operations) ─────────────────────────────────────────
type Mutation {
  # Auth
  register(name: String!, email: String!, password: String!): AuthPayload!
  login(email: String!, password: String!): AuthPayload!
  logout: Boolean!

  # Posts
  createPost(input: CreatePostInput!): Post!
  updatePost(id: ID!, input: UpdatePostInput!): Post!
  deletePost(id: ID!): Boolean!
  publishPost(id: ID!): Post!
}

# ─── Subscription Type (real-time) ────────────────────────────────────────────
type Subscription {
  postCreated: Post!
  postUpdated(id: ID!): Post!
  commentAdded(postId: ID!): Comment!
}

# ─── Connection Pattern (Pagination) ──────────────────────────────────────────
type UserConnection {
  edges:    [UserEdge!]!
  pageInfo: PageInfo!
  total:    Int!
}

type UserEdge {
  node:   User!
  cursor: String!
}

type PageInfo {
  hasNextPage:     Boolean!
  hasPreviousPage: Boolean!
  startCursor:     String
  endCursor:       String
}

type AuthPayload {
  token: String!
  user:  User!
}
```

---

## 🔍 Queries

```graphql
# ─── Basic Query ───────────────────────────────────────────────────────────────
query {
  me {
    id
    name
    email
    role
  }
}

# ─── Named Query with Variables ───────────────────────────────────────────────
query GetUser($id: ID!) {
  user(id: $id) {
    id
    name
    email
    posts {
      id
      title
      status
    }
  }
}
# Variables: { "id": "user_42" }

# ─── Nested Relationships ─────────────────────────────────────────────────────
query GetPost($id: ID!) {
  post(id: $id) {
    id
    title
    content
    author {
      name
      avatar
      posts(pagination: { limit: 3 }) {
        edges {
          node {
            id
            title
          }
        }
      }
    }
    tags
    viewCount
    publishedAt
  }
}

# ─── Multiple Queries in One Request ──────────────────────────────────────────
query DashboardData {
  me { name }
  myPosts { id title status }
}

# ─── Aliasing ─────────────────────────────────────────────────────────────────
query CompareUsers {
  alice: user(id: "1") { name email }
  bob:   user(id: "2") { name email }
}
```

---

## ✏️ Mutations

```graphql
# ─── Create ───────────────────────────────────────────────────────────────────
mutation CreatePost($input: CreatePostInput!) {
  createPost(input: $input) {
    id
    title
    status
    createdAt
  }
}
# Variables:
# {
#   "input": {
#     "title": "My GraphQL Post 🔮",
#     "content": "This is content...",
#     "tags": ["graphql", "api"],
#     "status": "DRAFT"
#   }
# }

# ─── Update ───────────────────────────────────────────────────────────────────
mutation PublishPost($id: ID!) {
  publishPost(id: $id) {
    id
    title
    status
    publishedAt
  }
}

# ─── Delete ───────────────────────────────────────────────────────────────────
mutation DeletePost($id: ID!) {
  deletePost(id: $id)
}

# ─── Auth Mutation ────────────────────────────────────────────────────────────
mutation Login($email: String!, $password: String!) {
  login(email: $email, password: $password) {
    token
    user {
      id
      name
      role
    }
  }
}
```

---

## 📡 Subscriptions

```graphql
# Client subscribes to real-time events
subscription OnPostCreated {
  postCreated {
    id
    title
    author {
      name
      avatar
    }
    createdAt
  }
}

subscription OnCommentAdded($postId: ID!) {
  commentAdded(postId: $postId) {
    id
    text
    author { name }
    createdAt
  }
}
```

---

## ⚙️ Resolvers

Resolvers are the functions that fulfill GraphQL queries.

```typescript
// resolvers/index.ts
import { GraphQLScalarType } from 'graphql';
import { IResolvers } from '@graphql-tools/utils';
import { PubSub } from 'graphql-subscriptions';

const pubsub = new PubSub();

export const resolvers: IResolvers = {
  // ─── Custom Scalars ──────────────────────────────────────────────────────
  DateTime: new GraphQLScalarType({
    name: 'DateTime',
    serialize: (value: Date) => value.toISOString(),
    parseValue: (value: string) => new Date(value),
  }),

  // ─── Query Resolvers ─────────────────────────────────────────────────────
  Query: {
    me: async (_, __, { user, dataSources }) => {
      if (!user) throw new Error('🔒 Not authenticated');
      return dataSources.userAPI.findById(user.id);
    },

    user: async (_, { id }, { dataSources }) => {
      return dataSources.userAPI.findById(id);
    },

    posts: async (_, { pagination, status }, { dataSources }) => {
      return dataSources.postAPI.findAll({ ...pagination, status });
    },
  },

  // ─── Mutation Resolvers ──────────────────────────────────────────────────
  Mutation: {
    login: async (_, { email, password }, { dataSources }) => {
      const user = await dataSources.userAPI.findByEmail(email);
      if (!user) throw new Error('❌ Invalid credentials');

      const valid = await bcrypt.compare(password, user.password);
      if (!valid) throw new Error('❌ Invalid credentials');

      const token = jwt.sign({ id: user.id }, process.env.JWT_SECRET!, { expiresIn: '7d' });
      return { token, user };
    },

    createPost: async (_, { input }, { user, dataSources }) => {
      if (!user) throw new Error('🔒 Not authenticated');

      const post = await dataSources.postAPI.create({
        ...input,
        authorId: user.id,
      });

      // 📡 Publish to subscribers
      pubsub.publish('POST_CREATED', { postCreated: post });
      return post;
    },
  },

  // ─── Subscription Resolvers ──────────────────────────────────────────────
  Subscription: {
    postCreated: {
      subscribe: () => pubsub.asyncIterator(['POST_CREATED']),
    },
  },

  // ─── Type Resolvers (relationships) ─────────────────────────────────────
  Post: {
    author: async (parent, _, { dataSources }) => {
      return dataSources.userAPI.findById(parent.authorId);
    },
  },

  User: {
    posts: async (parent, _, { dataSources }) => {
      return dataSources.postAPI.findByAuthorId(parent.id);
    },
  },
};
```

---

## 🏗️ Apollo Server (Backend)

```typescript
// src/server.ts
import { ApolloServer } from '@apollo/server';
import { expressMiddleware } from '@apollo/server/express4';
import { makeExecutableSchema } from '@graphql-tools/schema';
import express from 'express';
import cors from 'cors';
import { readFileSync } from 'fs';
import { resolvers } from './resolvers';
import { authenticate } from './middleware/auth';

// Load schema from file
const typeDefs = readFileSync('./src/schema.graphql', 'utf8');
const schema = makeExecutableSchema({ typeDefs, resolvers });

const server = new ApolloServer({
  schema,
  formatError: (error) => {
    // 🔒 Don't leak internal error details in production
    if (process.env.NODE_ENV === 'production' && !error.extensions?.isOperational) {
      return new Error('💥 Internal server error');
    }
    return error;
  },
  introspection: process.env.NODE_ENV !== 'production',
});

await server.start();

const app = express();
app.use(express.json());
app.use(cors());

app.use(
  '/graphql',
  expressMiddleware(server, {
    context: async ({ req }) => {
      // 🔑 Attach authenticated user to context
      const user = await authenticate(req);
      return {
        user,
        dataSources: {
          userAPI: new UserAPI(),
          postAPI: new PostAPI(),
        },
      };
    },
  })
);

app.listen(4000, () => {
  console.log('🚀 GraphQL Server running at http://localhost:4000/graphql');
  console.log('🔮 GraphQL Playground: http://localhost:4000/graphql');
});
```

---

## ⚛️ Apollo Client (Frontend)

```bash
npm install @apollo/client graphql
```

```typescript
// src/lib/apolloClient.ts
import { ApolloClient, InMemoryCache, createHttpLink, ApolloLink } from '@apollo/client';
import { setContext } from '@apollo/client/link/context';

const httpLink = createHttpLink({ uri: 'http://localhost:4000/graphql' });

const authLink = setContext((_, { headers }) => {
  const token = localStorage.getItem('token');
  return {
    headers: {
      ...headers,
      authorization: token ? `Bearer ${token}` : '',
    },
  };
});

export const client = new ApolloClient({
  link: authLink.concat(httpLink),
  cache: new InMemoryCache({
    typePolicies: {
      Query: {
        fields: {
          posts: { merge: false }, // Don't merge paginated results
        },
      },
    },
  }),
  defaultOptions: {
    watchQuery: { fetchPolicy: 'cache-and-network' },
    query:      { fetchPolicy: 'network-only' },
  },
});
```

```tsx
// Using Apollo Client in React
import { gql, useQuery, useMutation, useSubscription } from '@apollo/client';

// 📋 Define queries/mutations
const GET_POSTS = gql`
  query GetPosts($status: PostStatus) {
    posts(status: $status) {
      edges {
        node {
          id
          title
          author { name avatar }
          publishedAt
        }
      }
      total
    }
  }
`;

const CREATE_POST = gql`
  mutation CreatePost($input: CreatePostInput!) {
    createPost(input: $input) {
      id
      title
      status
    }
  }
`;

function PostList() {
  // 🔍 Query
  const { data, loading, error, refetch } = useQuery(GET_POSTS, {
    variables: { status: 'PUBLISHED' },
    pollInterval: 30000,  // Poll every 30s
  });

  // ✏️ Mutation
  const [createPost, { loading: creating }] = useMutation(CREATE_POST, {
    // ♻️ Update cache after mutation
    update(cache, { data: { createPost } }) {
      cache.modify({
        fields: {
          posts(existing = []) {
            return [createPost, ...existing];
          },
        },
      });
    },
    onCompleted: () => console.log('✅ Post created!'),
    onError: (err) => console.error('❌ Error:', err.message),
  });

  if (loading) return <p>⏳ Loading posts...</p>;
  if (error) return <p>❌ Error: {error.message}</p>;

  return (
    <div>
      {data.posts.edges.map(({ node: post }) => (
        <article key={post.id}>
          <h2>{post.title}</h2>
          <span>✍️ {post.author.name}</span>
        </article>
      ))}
    </div>
  );
}
```

---

## 🛡️ Authentication & Authorization

```typescript
// Directive-based authorization
const authDirective = {
  typeDefs: `directive @auth(requires: Role = USER) on OBJECT | FIELD_DEFINITION`,
  transformer: (schema) => mapSchema(schema, {
    [MapperKind.OBJECT_FIELD]: (fieldConfig) => {
      const authDir = getDirective(schema, fieldConfig, 'auth')?.[0];
      if (!authDir) return fieldConfig;

      const { resolve = defaultFieldResolver } = fieldConfig;
      return {
        ...fieldConfig,
        async resolve(source, args, context, info) {
          if (!context.user) throw new Error('🔒 Not authenticated');
          if (authDir.requires === 'ADMIN' && context.user.role !== 'ADMIN') {
            throw new Error('🚫 Admin access required');
          }
          return resolve(source, args, context, info);
        },
      };
    },
  }),
};

// In schema
type Mutation {
  deleteUser(id: ID!): Boolean! @auth(requires: ADMIN)
  updatePost(id: ID!, input: UpdatePostInput!): Post! @auth
}
```

---

## 🚀 DataLoader (N+1 Problem)

```typescript
import DataLoader from 'dataloader';

// ❌ N+1 Problem: 100 posts → 100 separate user queries!
Post: {
  author: (post) => UserModel.findById(post.authorId), // 1 query per post!
}

// ✅ DataLoader: Batches multiple IDs into ONE query
class UserAPI {
  private loader = new DataLoader<string, User>(async (ids) => {
    // ✅ ONE query for all users
    const users = await UserModel.find({ _id: { $in: ids } });
    // Return in same order as input IDs
    return ids.map(id => users.find(u => u.id === id) ?? null);
  });

  findById(id: string): Promise<User | null> {
    return this.loader.load(id);
  }

  findManyByIds(ids: string[]): Promise<(User | null)[]> {
    return this.loader.loadMany(ids);
  }
}

// Now in resolver:
Post: {
  author: (post, _, { dataSources }) =>
    dataSources.userAPI.findById(post.authorId), // 🚀 Batched!
}
```

---

## 🎨 Schema Design Best Practices

```graphql
# ✅ Use specific types, not generic JSON
type Product {
  metadata: ProductMetadata!  # ✅
  # metadata: JSON             # ❌ Avoid
}

# ✅ Design mutations as operations, not CRUD
type Mutation {
  publishPost(id: ID!): PublishPostResult!   # ✅ Domain operation
  # updatePost(id: ID!, status: "PUBLISHED") # ❌ Generic update
}

# ✅ Return mutation payloads with error handling
type PublishPostResult {
  post:    Post
  errors:  [UserError!]!
  success: Boolean!
}

type UserError {
  field:   String
  message: String!
}

# ✅ Use connection pattern for pagination
type PostConnection {
  edges:    [PostEdge!]!
  pageInfo: PageInfo!
  total:    Int!
}
```

---

## 🧪 Testing GraphQL

```typescript
import { ApolloServer } from '@apollo/server';
import { schema } from '../src/schema';

describe('🧪 Posts API', () => {
  let server: ApolloServer;

  beforeAll(async () => {
    server = new ApolloServer({ schema });
    await server.start();
  });

  afterAll(() => server.stop());

  it('✅ creates a post', async () => {
    const { body } = await server.executeOperation({
      query: `mutation { createPost(input: { title: "Test", content: "Content" }) { id title } }`,
    }, {
      contextValue: { user: { id: '1', role: 'USER' } },
    });

    expect(body.kind).toBe('single');
    expect(body.singleResult.errors).toBeUndefined();
    expect(body.singleResult.data?.createPost.title).toBe('Test');
  });
});
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🔮 Think in graphs | Design your schema around your domain, not database tables |
| 📋 Document everything | Use SDL comments — they appear in tools like GraphiQL |
| 🛡️ Limit query depth | Prevent deeply nested, expensive queries |
| 🚀 DataLoader | Always use DataLoader for relationship resolvers |
| 📊 Query complexity | Add complexity limits to prevent abuse |
| 🔑 Directive auth | Use `@auth` directives for consistent authorization |
| 🧩 Code generation | Use `graphql-codegen` for type-safe client code |
| ♻️ Pagination | Use cursor-based pagination (Connection pattern) for lists |
| 🏷️ Field deprecation | Use `@deprecated(reason: "...")` instead of removing fields |
| 🔍 Persisted queries | Use in production to reduce bandwidth and improve security |

---

## 📚 Learning Resources

- 🌐 [GraphQL.org](https://graphql.org) — Official specification and tutorials
- 🌐 [Apollo Docs](https://www.apollographql.com/docs) — Best practical guides
- 🎓 [How to GraphQL](https://www.howtographql.com) — Free beginner tutorials
- 📺 YouTube: Fireship, Ben Awad, Academind

---

> 💡 **Pro Tip:** GraphQL's real power isn't just flexible queries — it's the **schema as a contract** between client and server, plus tools like `graphql-codegen` that auto-generate TypeScript types from your schema.

> 🚀 **Next Steps:** Set up `graphql-codegen` to automatically generate TypeScript types from your schema. This gives you end-to-end type safety from server to client.

---
*🔮 GraphQL — Ask for what you need. Get exactly that.*

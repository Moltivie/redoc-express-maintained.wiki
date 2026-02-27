# redoc-express-maintained Documentation

Welcome to the official documentation for **redoc-express-maintained** - a powerful Express.js middleware for serving beautiful ReDoc API documentation with an extensible plugin system.

## What is redoc-express-maintained?

`redoc-express-maintained` is an actively maintained Express.js middleware that renders your OpenAPI/Swagger specifications using ReDoc. It provides a clean, responsive, and customizable documentation interface for your REST APIs.

### Key Features

- **Easy Integration** - Drop-in Express.js middleware
- **Plugin System** - Extend functionality without modifying core code (plugins are configured only via the `plugins` option per route)
- **Built-in Plugins** - Cache, authentication, and metrics out of the box
- **TypeScript Support** - Full type definitions included
- **Security** - `title`, `specUrl`, `nonce`, and ReDoc options are escaped before injection to prevent XSS
- **Zero Config** - Works with sensible defaults
- **Highly Customizable** - Configure every aspect of ReDoc

---

## Installation

```bash
npm install redoc-express-maintained
```

## Quick Start

### Basic Usage (CommonJS)

```javascript
const express = require("express");
const redoc = require("redoc-express-maintained");

const app = express();

// Serve your API documentation
app.get(
  "/docs",
  redoc({
    title: "My API Documentation",
    specUrl: "/api-spec.json", // Your OpenAPI spec URL
  })
);

app.listen(3000, () => {
  console.log("Documentation available at http://localhost:3000/docs");
});
```

### Basic Usage (ESM/TypeScript)

```typescript
import { Express } from "express";
import {
  redocExpressMiddleware,
  type RedocExpressOptions,
} from "redoc-express-maintained";

const app: Express = express();

// Serve your API documentation
app.get(
  "/docs",
  redocExpressMiddleware({
    title: "My API Documentation",
    specUrl: "/api-spec.json", // Your OpenAPI spec URL
  })
);

app.listen(3000, () => {
  console.log("Documentation available at http://localhost:3000/docs");
});
```

> **Note:** For TypeScript/ESM projects, use the **named export** `redocExpressMiddleware` for better type safety and compatibility.

### With Plugins

```javascript
const express = require("express");
const redoc = require("redoc-express-maintained");
const { cachePlugin, authPlugin } = require("redoc-express-maintained/plugins");

const app = express();

app.get(
  "/docs",
  redoc({
    title: "My API Documentation",
    specUrl: "/api-spec.json",
    plugins: [
      cachePlugin({ ttl: 3600 }), // Cache for 1 hour
      authPlugin({ type: "basic", username: "admin", password: "secret" }),
    ],
  })
);

app.listen(3000);
```

---

## Documentation Sections

### [TypeScript & ESM Usage](TypeScript-ESM-Usage)

Essential guide for TypeScript and ESM users:

- Named export syntax (`redocExpressMiddleware`)
- Type imports and definitions
- Migration from v1.x
- Troubleshooting common issues
- **Perfect for**: TypeScript developers and ESM projects

### [Plugin System](Plugin-System)

Learn about the powerful plugin/hook system that allows you to extend functionality:

- Understanding hooks (beforeRender, afterRender, onRequest, onError)
- Plugin lifecycle and execution order
- Error handling and debugging
- **Perfect for**: Understanding how plugins work

### [Built-in Plugins](Built-in-Plugins)

Comprehensive guide to all built-in plugins:

- **Cache Plugin** - Improve performance with response caching
- **Auth Plugin** - Protect your documentation with authentication
- **Metrics Plugin** - Track usage and performance metrics
- **Perfect for**: Adding common features quickly

### [Creating Custom Plugins](Creating-Custom-Plugins)

Step-by-step guide to building your own plugins:

- Plugin structure and best practices
- Real-world examples and use cases
- Testing and debugging tips
- **Perfect for**: Extending with custom functionality

### [Use Cases & Examples](Use-Cases)

Real-world examples and practical use cases:

- Adding analytics tracking
- Custom branding and theming
- Rate limiting and security
- Multi-language support
- **Perfect for**: Getting inspired and learning patterns

---

## Learning Path

**New to the plugin system?** Follow this learning path:

1. **Start Here**: Read the [Quick Start](#-quick-start) above
2. **Understand**: Read [Plugin System](Plugin-System) to understand hooks
3. **Try Built-ins**: Experiment with [Built-in Plugins](Built-in-Plugins)
4. **Create Custom**: Build your own with [Creating Custom Plugins](Creating-Custom-Plugins)
5. **Get Inspired**: Explore [Use Cases & Examples](Use-Cases)

---

## Need Help?

- **Issues**: [GitHub Issues](https://github.com/Malvine/redoc-express-maintained/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Malvine/redoc-express-maintained/discussions)
- **Examples**: See [Use Cases](Use-Cases) for practical examples

---

## API Reference

### `redoc(options)`

Main middleware function.

**Parameters:**

| Option         | Type       | Required | Description                  |
| -------------- | ---------- | -------- | ---------------------------- |
| `title`        | `string`   | Yes      | Page title                   |
| `specUrl`      | `string`   | Yes      | URL to OpenAPI/Swagger spec  |
| `nonce`        | `string`   | No       | CSP nonce for inline scripts |
| `redocOptions` | `object`   | No       | ReDoc configuration options  |
| `plugins`      | `Plugin[]` | No       | Array of plugins to use      |

**Example:**

```javascript
app.get(
  "/docs",
  redoc({
    title: "My API",
    specUrl: "/openapi.json",
    nonce: "secure-nonce-123",
    redocOptions: {
      theme: {
        colors: {
          primary: { main: "#3f51b5" },
        },
      },
    },
    plugins: [cachePlugin()],
  })
);
```

---

## What's New in v2.0

### Plugin/Hook System

The major addition in v2.0 is the **extensible plugin system**:

- **4 Hook Types**: beforeRender, afterRender, onRequest, onError
- **3 Built-in Plugins**: cache, auth, metrics
- **Easy Custom Plugins**: Simple API for creating your own
- **Type-Safe**: Full TypeScript support
- **Error Isolation**: Plugin errors don't break documentation

Read more in the [Plugin System](Plugin-System) guide.

---

## What's New in v2.1

### Security (XSS protection)

Values from middleware options (`title`, `specUrl`, `nonce`, `redocOptions`) are escaped before being injected into the HTML template, so user-controlled input cannot break out of attributes or script context. This prevents XSS when docs are built from untrusted titles, URLs, or options.

### Plugins

- **Render hooks receive options**: `beforeRender` and `afterRender` now receive the current Redoc options as a second argument (when available). Plugins like the cache use this to derive cache keys so different configurations get separate cache entries.
- **Plugins only via options**: The global plugin registry was removed. Plugins are configured only by passing a `plugins` array when creating the middleware; each route can have its own set of plugins.

### Error handling

- **createOnErrorMiddleware**: Exported so you can attach a single error middleware after your ReDoc route. Plugin `onError` hooks run when the route calls `next(error)`. Use the same `plugins` array you pass to the middleware. See the main README for the snippet.

---

## Comparison with Other Solutions

| Feature            | redoc-express-maintained | redoc-express | swagger-ui-express |
| ------------------ | ------------------------ | ------------- | ------------------ |
| Active Maintenance | Yes                      | No            | Yes                |
| Plugin System      | Yes                      | No            | No                 |
| Built-in Cache     | Yes                      | No            | No                 |
| Built-in Auth      | Yes                      | No            | No                 |
| TypeScript         | Yes                      | Partial       | Yes                |
| ReDoc UI           | Yes                      | Yes           | No (Swagger UI)    |

---

## Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/Malvine/redoc-express-maintained/blob/main/CONTRIBUTING.md) for details.

---

## License

MIT © [Contributors](https://github.com/Malvine/redoc-express-maintained/graphs/contributors)

---

**Ready to get started?** Begin with the [Plugin System](Plugin-System) guide!

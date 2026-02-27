# Built-in Plugins

`redoc-express-maintained` comes with **3 production-ready plugins** that cover the most common use cases. These plugins are tested, optimized, and ready to use in production.

---

## Table of Contents

- [Quick Start](#quick-start)
- [Cache Plugin](#cache-plugin)
- [Auth Plugin](#auth-plugin)
- [Metrics Plugin](#metrics-plugin)
- [Using Multiple Built-in Plugins](#using-multiple-built-in-plugins)

---

## Quick Start

Import built-in plugins from the `/plugins` subpath:

```javascript
const {
  cachePlugin,
  authPlugin,
  metricsPlugin,
} = require("redoc-express-maintained/plugins");
```

Or with ES modules:

```javascript
import {
  cachePlugin,
  authPlugin,
  metricsPlugin,
} from "redoc-express-maintained/plugins";
```

---

## Cache Plugin

The **Cache Plugin** stores rendered HTML in memory to improve performance and reduce server load.

### Why Use It?

Rendering ReDoc documentation can be CPU-intensive, especially for large OpenAPI specs. The cache plugin stores the rendered HTML and serves it directly on subsequent requests.

**Performance improvement:**

- First request: ~500ms (rendering time)
- Cached requests: ~5ms (95% faster!)

### Basic Usage

```javascript
const express = require("express");
const redoc = require("redoc-express-maintained");
const { cachePlugin } = require("redoc-express-maintained/plugins");

const app = express();

app.get(
  "/docs",
  redoc({
    title: "My API Documentation",
    specUrl: "/api-spec.json",
    plugins: [
      cachePlugin(), // Use default settings
    ],
  })
);
```

### Configuration Options

```javascript
cachePlugin({
  ttl: 3600, // Time-to-live in seconds (default: 3600 = 1 hour)
  maxSize: 1048576, // Max cache size in bytes (default: 1MB)
  enabled: true, // Enable/disable cache (default: true)
});
```

### How cache keys work

The cache plugin derives a cache key from the Redoc options for each request (`title`, `specUrl`, `nonce`, `redocOptions`). Different documentation configurations (e.g. different `specUrl` or `title`) get separate cache entries, so you can serve multiple docs with one cache plugin and avoid serving the wrong HTML. When render hooks are called without options (legacy case), a single shared key is used.

### Examples

#### 1. Short TTL for Development

```javascript
const cache = cachePlugin({
  ttl: 60, // Cache for 1 minute (good for dev)
});

app.get(
  "/docs",
  redoc({
    title: "API Docs",
    specUrl: "/spec.json",
    plugins: [cache],
  })
);
```

#### 2. Long TTL for Production

```javascript
const cache = cachePlugin({
  ttl: 86400, // Cache for 24 hours
});

app.get(
  "/docs",
  redoc({
    title: "API Docs",
    specUrl: "/spec.json",
    plugins: [cache],
  })
);
```

#### 3. Disable Cache Conditionally

```javascript
const isDevelopment = process.env.NODE_ENV === "development";

const cache = cachePlugin({
  enabled: !isDevelopment, // Disable in dev, enable in prod
});

app.get(
  "/docs",
  redoc({
    title: "API Docs",
    specUrl: "/spec.json",
    plugins: [cache],
  })
);
```

### Cache Management API

The cache plugin exposes methods for managing the cache:

```javascript
const cache = cachePlugin({ ttl: 3600 });

// Get cache statistics
const stats = cache.config.getStats();
console.log(stats);
// Output: { entries: 5, currentSize: 45678, maxSize: 1048576 }

// Clear all cache
cache.config.clearCache();
console.log("Cache cleared!");
```

#### Creating a Cache Management Endpoint

```javascript
const express = require("express");
const redoc = require("redoc-express-maintained");
const { cachePlugin } = require("redoc-express-maintained/plugins");

const app = express();
const cache = cachePlugin({ ttl: 3600 });

// Documentation endpoint with cache
app.get(
  "/docs",
  redoc({
    title: "API Docs",
    specUrl: "/spec.json",
    plugins: [cache],
  })
);

// Cache stats endpoint
app.get("/cache/stats", (req, res) => {
  const stats = cache.config.getStats();
  res.json(stats);
});

// Clear cache endpoint
app.post("/cache/clear", (req, res) => {
  cache.config.clearCache();
  res.json({ message: "Cache cleared successfully" });
});

app.listen(3000);
```

Test it:

```bash
# Get cache statistics
curl http://localhost:3000/cache/stats

# Clear cache
curl -X POST http://localhost:3000/cache/clear
```

### When to Use Cache Plugin

**Use when:**

- OpenAPI spec is large (>1MB)
- Documentation doesn't change frequently
- Serving many concurrent users
- Want to reduce server CPU usage

**Don't use when:**

- Spec changes frequently (every minute)
- Documentation is personalized per user
- Memory is very limited

---

## Auth Plugin

The **Auth Plugin** protects your documentation with authentication. Supports Basic Auth, Bearer Token, and Custom authentication.

### Why Use It?

Internal APIs, beta documentation, or sensitive API specs should not be publicly accessible. The auth plugin adds authentication without writing middleware.

### Authentication Types

The plugin supports 3 authentication methods:

1. **Basic Authentication** (username + password)
2. **Bearer Token** (API key or JWT)
3. **Custom Authentication** (your own logic)

---

### 1. Basic Authentication

```javascript
const { authPlugin } = require("redoc-express-maintained/plugins");

app.get(
  "/docs",
  redoc({
    title: "Internal API",
    specUrl: "/spec.json",
    plugins: [
      authPlugin({
        type: "basic",
        username: "admin",
        password: "secret123",
      }),
    ],
  })
);
```

**How it works:**

1. User visits `/docs`
2. Browser shows authentication dialog
3. User enters username and password
4. If correct → documentation loads
5. If incorrect → 401 Unauthorized

**Test with curl:**

```bash
# Without auth (fails)
curl http://localhost:3000/docs
# Response: 401 Unauthorized

# With auth (succeeds)
curl -u admin:secret123 http://localhost:3000/docs
# Response: HTML documentation
```

---

### 2. Bearer Token Authentication

```javascript
const { authPlugin } = require("redoc-express-maintained/plugins");

app.get(
  "/docs",
  redoc({
    title: "API Documentation",
    specUrl: "/spec.json",
    plugins: [
      authPlugin({
        type: "bearer",
        token: "my-secret-api-key-12345",
      }),
    ],
  })
);
```

**How it works:**

1. Client sends request with `Authorization: Bearer <token>` header
2. Plugin validates the token
3. If valid → documentation loads
4. If invalid → 401 Unauthorized

**Test with curl:**

```bash
# Without token (fails)
curl http://localhost:3000/docs
# Response: 401 Unauthorized

# With token (succeeds)
curl -H "Authorization: Bearer my-secret-api-key-12345" http://localhost:3000/docs
# Response: HTML documentation
```

**Browser usage:**

```javascript
// In your client-side code
fetch("/docs", {
  headers: {
    Authorization: "Bearer my-secret-api-key-12345",
  },
})
  .then((res) => res.text())
  .then((html) => (document.body.innerHTML = html));
```

---

### 3. Custom Authentication

For advanced scenarios like JWT validation, database lookups, or OAuth:

```javascript
const { authPlugin } = require("redoc-express-maintained/plugins");

app.get(
  "/docs",
  redoc({
    title: "API Documentation",
    specUrl: "/spec.json",
    plugins: [
      authPlugin({
        type: "custom",
        validate: async (req) => {
          // Your custom authentication logic
          const token = req.headers.authorization?.replace("Bearer ", "");

          // Example: Validate JWT
          try {
            const decoded = jwt.verify(token, process.env.JWT_SECRET);
            return decoded.role === "admin"; // Only admins can view docs
          } catch (error) {
            return false;
          }
        },
      }),
    ],
  })
);
```

**Custom validate function:**

- **Input:** Express `Request` object
- **Output:** `boolean` or `Promise<boolean>`
  - `true` = Authentication successful
  - `false` = Authentication failed (401 response)

#### Advanced Example: Database Lookup

```javascript
authPlugin({
  type: "custom",
  validate: async (req) => {
    const apiKey = req.headers["x-api-key"];

    if (!apiKey) return false;

    // Check if API key exists in database
    const user = await db.users.findOne({ apiKey });

    if (!user) return false;
    if (user.status !== "active") return false;
    if (user.permissions.includes("view_docs")) return true;

    return false;
  },
});
```

#### Example: IP Whitelist

```javascript
authPlugin({
  type: "custom",
  validate: (req) => {
    const allowedIPs = ["192.168.1.100", "10.0.0.5"];
    const clientIP = req.ip || req.connection.remoteAddress;
    return allowedIPs.includes(clientIP);
  },
});
```

---

### Multiple Authentication Strategies

You can protect different documentation routes with different auth:

```javascript
const { authPlugin } = require("redoc-express-maintained/plugins");

// Public docs (no auth)
app.get(
  "/docs/public",
  redoc({
    title: "Public API",
    specUrl: "/public-spec.json",
    plugins: [], // No auth plugin
  })
);

// Internal docs (basic auth)
app.get(
  "/docs/internal",
  redoc({
    title: "Internal API",
    specUrl: "/internal-spec.json",
    plugins: [
      authPlugin({
        type: "basic",
        username: "employee",
        password: "internal123",
      }),
    ],
  })
);

// Admin docs (bearer token)
app.get(
  "/docs/admin",
  redoc({
    title: "Admin API",
    specUrl: "/admin-spec.json",
    plugins: [
      authPlugin({
        type: "bearer",
        token: process.env.ADMIN_TOKEN,
      }),
    ],
  })
);
```

---

### Custom Error Messages

Customize the authentication failed response:

```javascript
authPlugin({
  type: "basic",
  username: "admin",
  password: "secret",
  realm: "My Company API Documentation", // Shows in browser auth dialog
});
```

---

### Configuration Options

| Option     | Type                                            | Required             | Description                                   |
| ---------- | ----------------------------------------------- | -------------------- | --------------------------------------------- |
| `type`     | `'basic'` \| `'bearer'` \| `'custom'`           | Yes                  | Authentication type                           |
| `username` | `string`                                        | Yes (if type=basic)  | Username for basic auth                       |
| `password` | `string`                                        | Yes (if type=basic)  | Password for basic auth                       |
| `token`    | `string`                                        | Yes (if type=bearer) | Bearer token value                            |
| `validate` | `(req: Request) => boolean \| Promise<boolean>` | Yes (if type=custom) | Custom validation function                    |
| `realm`    | `string`                                        | No                   | Realm for basic auth (default: "Secure Area") |

---

### Security Best Practices

1. **Use environment variables for credentials:**

   ```javascript
   authPlugin({
     type: "basic",
     username: process.env.DOCS_USERNAME,
     password: process.env.DOCS_PASSWORD,
   });
   ```

2. **Use HTTPS in production:**

   ```javascript
   // Enforce HTTPS
   app.use((req, res, next) => {
     if (req.headers["x-forwarded-proto"] !== "https") {
       return res.redirect(`https://${req.headers.host}${req.url}`);
     }
     next();
   });
   ```

3. **Rotate tokens regularly:**

   ```javascript
   // Load token from config/database
   const token = await getActiveToken();
   authPlugin({ type: "bearer", token });
   ```

4. **Combine with rate limiting:**

   ```javascript
   const rateLimit = require("express-rate-limit");

   app.use(
     "/docs",
     rateLimit({
       windowMs: 15 * 60 * 1000, // 15 minutes
       max: 100, // Max 100 requests per 15 minutes
     })
   );
   ```

---

## Metrics Plugin

The **Metrics Plugin** tracks documentation usage, performance, and user behavior.

### Why Use It?

Understanding who accesses your documentation and how they use it helps you:

- Identify popular API endpoints
- Detect performance issues
- Track user engagement
- Make data-driven decisions

### Basic Usage

```javascript
const { metricsPlugin } = require("redoc-express-maintained/plugins");

const metrics = metricsPlugin({
  logToConsole: true, // Log metrics to console
});

app.get(
  "/docs",
  redoc({
    title: "API Documentation",
    specUrl: "/spec.json",
    plugins: [metrics],
  })
);
```

### What It Tracks

The metrics plugin collects:

- **Total requests** - Number of times docs were accessed
- **HTTP methods** - GET, POST, etc. counts
- **Response times** - How long rendering takes
- **User agents** - Browsers and clients used
- **Timestamps** - When requests occurred

### Configuration Options

```javascript
metricsPlugin({
  logToConsole: true, // Log to console (default: false)
  trackUserAgent: true, // Track browser/client (default: true)
  trackResponseTime: true, // Track render time (default: true)
});
```

### Accessing Metrics Data

The plugin exposes a `getMetrics()` function:

```javascript
const metrics = metricsPlugin({ logToConsole: true });

app.get(
  "/docs",
  redoc({
    title: "API Docs",
    specUrl: "/spec.json",
    plugins: [metrics],
  })
);

// Metrics API endpoint
app.get("/metrics/stats", (req, res) => {
  const stats = metrics.config.getMetrics();
  res.json(stats);
});
```

**Example output:**

```json
{
  "totalRequests": 1523,
  "methodCounts": {
    "GET": 1520,
    "HEAD": 3
  },
  "averageResponseTime": 45.3,
  "topUserAgents": [
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64)...",
    "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)...",
    "PostmanRuntime/7.29.2"
  ],
  "requests": [
    {
      "timestamp": "2025-01-15T10:30:45.123Z",
      "method": "GET",
      "path": "/docs",
      "userAgent": "Mozilla/5.0...",
      "responseTime": 42
    }
    // ... more requests
  ]
}
```

### Examples

#### 1. Simple Console Logging

```javascript
const metrics = metricsPlugin({
  logToConsole: true,
});

app.get(
  "/docs",
  redoc({
    title: "API",
    specUrl: "/spec.json",
    plugins: [metrics],
  })
);

// Console output on each request:
// [Metrics] Request: GET /docs | User-Agent: Mozilla/5.0... | Response Time: 45ms
```

#### 2. Dashboard Endpoint

```javascript
const express = require("express");
const redoc = require("redoc-express-maintained");
const { metricsPlugin } = require("redoc-express-maintained/plugins");

const app = express();
const metrics = metricsPlugin();

app.get(
  "/docs",
  redoc({
    title: "API",
    specUrl: "/spec.json",
    plugins: [metrics],
  })
);

// Metrics dashboard
app.get("/admin/metrics", (req, res) => {
  const stats = metrics.config.getMetrics();

  res.send(`
    <html>
      <head><title>Metrics Dashboard</title></head>
      <body>
        <h1>Documentation Metrics</h1>
        <p><strong>Total Requests:</strong> ${stats.totalRequests}</p>
        <p><strong>Average Response Time:</strong> ${
          stats.averageResponseTime
        }ms</p>
        <h2>Top User Agents</h2>
        <ul>
          ${stats.topUserAgents.map((ua) => `<li>${ua}</li>`).join("")}
        </ul>
      </body>
    </html>
  `);
});

app.listen(3000);
```

#### 3. Export Metrics to File

```javascript
const fs = require("fs");
const metrics = metricsPlugin();

app.get(
  "/docs",
  redoc({
    title: "API",
    specUrl: "/spec.json",
    plugins: [metrics],
  })
);

// Export metrics every hour
setInterval(() => {
  const stats = metrics.config.getMetrics();
  const filename = `metrics-${Date.now()}.json`;
  fs.writeFileSync(filename, JSON.stringify(stats, null, 2));
  console.log(`Metrics exported to ${filename}`);
}, 3600000); // 1 hour
```

#### 4. Send to Analytics Service

```javascript
const axios = require("axios");
const metrics = metricsPlugin();

app.get(
  "/docs",
  redoc({
    title: "API",
    specUrl: "/spec.json",
    plugins: [metrics],
  })
);

// Send to analytics service every 5 minutes
setInterval(async () => {
  const stats = metrics.config.getMetrics();

  try {
    await axios.post("https://analytics.example.com/api/metrics", {
      service: "api-docs",
      data: stats,
      timestamp: new Date().toISOString(),
    });
    console.log("Metrics sent to analytics service");
  } catch (error) {
    console.error("Failed to send metrics:", error);
  }
}, 300000); // 5 minutes
```

#### 5. Combine with Prometheus

```javascript
const promClient = require("prom-client");
const metrics = metricsPlugin();

// Prometheus metrics
const docsRequests = new promClient.Counter({
  name: "docs_requests_total",
  help: "Total documentation requests",
});

const docsResponseTime = new promClient.Histogram({
  name: "docs_response_time_seconds",
  help: "Documentation response time",
});

app.get(
  "/docs",
  redoc({
    title: "API",
    specUrl: "/spec.json",
    plugins: [metrics],
  })
);

// Update Prometheus metrics periodically
setInterval(() => {
  const stats = metrics.config.getMetrics();
  docsRequests.inc(stats.totalRequests);
  docsResponseTime.observe(stats.averageResponseTime / 1000);
}, 10000); // Every 10 seconds

// Prometheus scrape endpoint
app.get("/metrics", async (req, res) => {
  res.set("Content-Type", promClient.register.contentType);
  res.end(await promClient.register.metrics());
});
```

---

## Using Multiple Built-in Plugins

All three built-in plugins work together seamlessly:

```javascript
const express = require("express");
const redoc = require("redoc-express-maintained");
const {
  cachePlugin,
  authPlugin,
  metricsPlugin,
} = require("redoc-express-maintained/plugins");

const app = express();

// Configure plugins
const cache = cachePlugin({
  ttl: 3600, // 1 hour cache
});

const auth = authPlugin({
  type: "basic",
  username: process.env.DOCS_USER,
  password: process.env.DOCS_PASS,
});

const metrics = metricsPlugin({
  logToConsole: true,
});

// Use all plugins together
app.get(
  "/docs",
  redoc({
    title: "Protected API Documentation",
    specUrl: "/api-spec.json",
    plugins: [
      metrics, // Track all requests (even unauthorized)
      auth, // Protect with authentication
      cache, // Cache for authenticated users
    ],
  })
);

// Admin endpoints
app.get("/admin/metrics", (req, res) => {
  res.json(metrics.config.getMetrics());
});

app.get("/admin/cache/stats", (req, res) => {
  res.json(cache.config.getStats());
});

app.post("/admin/cache/clear", (req, res) => {
  cache.config.clearCache();
  res.json({ message: "Cache cleared" });
});

app.listen(3000);
```

**Request flow:**

1. User requests `/docs`
2. **Metrics plugin** logs the request
3. **Auth plugin** checks credentials
   - If invalid → return 401
   - If valid → continue
4. **Cache plugin** checks cache
   - If cached → return from cache
   - If not cached → render and cache
5. Return documentation

---

## Configuration Summary

### Cache Plugin

```javascript
cachePlugin({
  ttl: 3600, // Cache duration (seconds)
  maxSize: 1048576, // Max size (bytes)
  enabled: true, // Enable/disable
});
```

### Auth Plugin

```javascript
// Basic Auth
authPlugin({
  type: "basic",
  username: "user",
  password: "pass",
  realm: "Docs",
});

// Bearer Token
authPlugin({
  type: "bearer",
  token: "secret-token",
});

// Custom
authPlugin({
  type: "custom",
  validate: (req) => {
    /* logic */
  },
});
```

### Metrics Plugin

```javascript
metricsPlugin({
  logToConsole: true,
  trackUserAgent: true,
  trackResponseTime: true,
});
```

---

## Next Steps

- **Create your own plugins**: [Creating Custom Plugins](Creating-Custom-Plugins)
- **See real-world examples**: [Use Cases](Use-Cases)
- **Understand the system**: [Plugin System](Plugin-System)

---

**Questions?** Check the [Plugin System](Plugin-System) documentation for more details!

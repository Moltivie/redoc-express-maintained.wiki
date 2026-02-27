# Plugin/Hook System

The plugin system is the core extensibility mechanism in `redoc-express-maintained`. It allows you to modify behavior, add features, and integrate with other systems **without modifying the core package**.

---

## Table of Contents

- [What is a Plugin?](#what-is-a-plugin)
- [Why Use Plugins?](#why-use-plugins)
- [Hook Types](#hook-types)
- [Plugin Lifecycle](#plugin-lifecycle)
- [Creating Your First Plugin](#creating-your-first-plugin)
- [Using Multiple Plugins](#using-multiple-plugins)
- [Error Handling](#error-handling)
- [Best Practices](#best-practices)

---

## What is a Plugin?

A **plugin** is a module that hooks into specific points in the documentation rendering lifecycle. Each plugin can define one or more **hooks** that execute at different stages.

### Plugin Structure

```javascript
const myPlugin = {
  name: "my-plugin", // Required: Unique identifier
  version: "1.0.0", // Optional: Version string
  description: "My first plugin", // Optional: Description
  config: {
    /* ... */
  }, // Optional: Plugin configuration
  hooks: {
    // Required: Hook functions
    beforeRender: (html, options) => {
      /* ... */
    },
    afterRender: (html, options) => {
      /* ... */
    },
    onRequest: (req, res, next) => {
      /* ... */
    },
    onError: (error, req, res, next) => {
      /* ... */
    },
  },
};
```

---

## Why Use Plugins?

### Without Plugins

```javascript
// You would need to modify core code or create complex wrappers
app.use((req, res, next) => {
  // Auth logic
  if (!req.headers.authorization) return res.sendStatus(401);
  next();
});

app.get("/docs", (req, res) => {
  const html = redoc({
    /* ... */
  });
  // Manually inject analytics
  const modified = html.replace(
    "</body>",
    "<script>/* analytics */</script></body>"
  );
  // Manually cache
  cache.set("docs", modified);
  res.send(modified);
});
```

### With Plugins

```javascript
app.get(
  "/docs",
  redoc({
    title: "My API",
    specUrl: "/spec.json",
    plugins: [
      authPlugin({ type: "basic", username: "admin", password: "secret" }),
      analyticsPlugin({ trackingId: "UA-12345" }),
      cachePlugin({ ttl: 3600 }),
    ],
  })
);
```

**Benefits:**

- Clean, declarative code
- Reusable across projects
- Easy to enable/disable features
- Community can share plugins
- Type-safe with TypeScript

---

## Hook Types

Plugins can hook into **4 different lifecycle points**:

### 1. `beforeRender` Hook

**When it runs:** Before the HTML is generated

**Use cases:**

- Modify ReDoc options based on request
- Add custom configuration
- Log rendering start time

**Signature:**

```typescript
beforeRender: (html: string, options: RedocOptions) => string | Promise<string>;
```

**Example:**

```javascript
const configPlugin = {
  name: "config-modifier",
  hooks: {
    beforeRender: (html, options) => {
      // Modify the HTML template before ReDoc renders
      return html.replace(
        "<title>API Docs</title>",
        `<title>${options.title} - Enhanced</title>`
      );
    },
  },
};
```

---

### 2. `afterRender` Hook

**When it runs:** After the HTML is generated, before sending to client

**Use cases:**

- Inject analytics scripts
- Add custom CSS/JavaScript
- Modify branding
- Add watermarks

**Signature:**

```typescript
afterRender: (html: string, options?: RedocOptions) => string | Promise<string>;
```

The second argument `options` (when provided) contains the Redoc options used for this render (e.g. `title`, `specUrl`, `nonce`, `redocOptions`). Plugins such as the cache plugin use it to derive cache keys so different configurations get separate cache entries.

**Example:**

```javascript
const analyticsPlugin = {
  name: "google-analytics",
  config: { trackingId: "UA-12345" },
  hooks: {
    afterRender: (html, options) => {
      const script = `
        <script async src="https://www.googletagmanager.com/gtag/js?id=${this.config.trackingId}"></script>
        <script>
          window.dataLayer = window.dataLayer || [];
          function gtag(){dataLayer.push(arguments);}
          gtag('js', new Date());
          gtag('config', '${this.config.trackingId}');
        </script>
      `;
      return html.replace("</head>", `${script}</head>`);
    },
  },
};
```

---

### 3. `onRequest` Hook

**When it runs:** On every request, **before** rendering

**Use cases:**

- Authentication/authorization
- Rate limiting
- Request logging
- Custom headers
- CORS handling

**Signature:**

```typescript
onRequest: (req: Request, res: Response, next: NextFunction) => void | Promise<void>
```

**Example:**

```javascript
const loggerPlugin = {
  name: "request-logger",
  hooks: {
    onRequest: (req, res, next) => {
      console.log(`[${new Date().toISOString()}] ${req.method} ${req.path}`);
      console.log("Headers:", req.headers);
      console.log("IP:", req.ip);
      next(); // IMPORTANT: Must call next()
    },
  },
};
```

**Important:** Always call `next()` to continue the request chain!

---

### 4. `onError` Hook

**When it runs:** When an error occurs during request handling

**Use cases:**

- Custom error logging
- Error reporting to services (Sentry, etc.)
- Custom error pages
- Alerting

**Signature:**

```typescript
onError: (error: Error, req: Request, res: Response, next: NextFunction) => void | Promise<void>
```

**Example:**

```javascript
const errorReportingPlugin = {
  name: "sentry-errors",
  config: { sentryDsn: "https://..." },
  hooks: {
    onError: (error, req, res, next) => {
      // Report to Sentry
      Sentry.captureException(error, {
        tags: {
          path: req.path,
          method: req.method,
        },
      });

      // Log locally
      console.error("Error in documentation:", error);

      next(error); // Pass to Express error handler
    },
  },
};
```

---

## Plugin Lifecycle

Here's how plugins execute during a request:

```
1. Client Request
   ↓
2. onRequest Hooks (all plugins, in order)
   ↓
3. Authentication/Validation
   ↓
4. beforeRender Hooks (all plugins, in order)
   ↓
5. Generate HTML (ReDoc rendering)
   ↓
6. afterRender Hooks (all plugins, in order)
   ↓
7. Send Response to Client

If error occurs at any point:
   ↓
8. onError Hooks (all plugins, in order)
   ↓
9. Express error handler
```

### Execution Order

Plugins execute in the order they are defined:

```javascript
app.get(
  "/docs",
  redoc({
    title: "API",
    specUrl: "/spec.json",
    plugins: [
      pluginA, // Executes first
      pluginB, // Executes second
      pluginC, // Executes third
    ],
  })
);
```

**For render hooks (beforeRender, afterRender):**

- Each plugin receives the output of the previous plugin
- Forms a processing pipeline

**For request hooks (onRequest, onError):**

- Each plugin must call `next()` to continue
- Forms a middleware chain

---

## Creating Your First Plugin

Let's create a simple plugin that adds a "Last Updated" timestamp to the documentation.

### Step 1: Define the Plugin

```javascript
const { createPlugin } = require("redoc-express-maintained");

const timestampPlugin = createPlugin({
  name: "timestamp-plugin",
  version: "1.0.0",
  description: "Adds a timestamp to documentation",
  hooks: {
    afterRender: (html) => {
      const timestamp = new Date().toISOString();
      const footer = `
        <div style="position: fixed; bottom: 10px; right: 10px; 
                    background: rgba(0,0,0,0.7); color: white; 
                    padding: 5px 10px; border-radius: 4px; font-size: 12px;">
          Last Updated: ${timestamp}
        </div>
      `;
      return html.replace("</body>", `${footer}</body>`);
    },
  },
});
```

### Step 2: Use the Plugin

```javascript
const express = require("express");
const redoc = require("redoc-express-maintained");

const app = express();

app.get(
  "/docs",
  redoc({
    title: "My API",
    specUrl: "/spec.json",
    plugins: [timestampPlugin],
  })
);

app.listen(3000);
```

### Step 3: Test It

Visit `http://localhost:3000/docs` and you'll see a timestamp in the bottom-right corner!

---

## Using Multiple Plugins

Multiple plugins work together seamlessly:

```javascript
const {
  cachePlugin,
  authPlugin,
  metricsPlugin,
} = require("redoc-express-maintained/plugins");
const { createPlugin } = require("redoc-express-maintained");

// Custom plugins
const brandingPlugin = createPlugin({
  name: "branding",
  hooks: {
    afterRender: (html) =>
      html.replace(
        "<body>",
        '<body><header style="background: #3f51b5; color: white; padding: 10px;">My Company</header>'
      ),
  },
});

const loggingPlugin = createPlugin({
  name: "logger",
  hooks: {
    onRequest: (req, res, next) => {
      console.log(`[DOCS] ${req.ip} accessed documentation`);
      next();
    },
  },
});

// Use all plugins together
app.get(
  "/docs",
  redoc({
    title: "API Documentation",
    specUrl: "/spec.json",
    plugins: [
      loggingPlugin, // Logs request
      authPlugin({
        // Checks authentication
        type: "basic",
        username: "admin",
        password: "secret",
      }),
      cachePlugin({
        // Caches rendered HTML
        ttl: 3600,
      }),
      brandingPlugin, // Adds company header
      metricsPlugin({
        // Tracks usage
        logToConsole: true,
      }),
    ],
  })
);
```

**Execution Flow:**

1. `loggingPlugin.onRequest` - Logs the request
2. `authPlugin.onRequest` - Checks credentials
3. Check cache (if hit, return cached HTML)
4. `brandingPlugin.afterRender` - Adds header
5. `metricsPlugin.onRequest` - Records metric
6. Cache result and send response

---

## Error Handling

The plugin system has **built-in error isolation** - if one plugin fails, others continue to work.

### Example: Plugin with Error

```javascript
const faultyPlugin = createPlugin({
  name: "faulty",
  hooks: {
    afterRender: (html) => {
      throw new Error("This plugin has a bug!");
    },
  },
});

const workingPlugin = createPlugin({
  name: "working",
  hooks: {
    afterRender: (html) => {
      return html.replace("</body>", "<footer>Footer</footer></body>");
    },
  },
});

app.get(
  "/docs",
  redoc({
    title: "API",
    specUrl: "/spec.json",
    plugins: [
      faultyPlugin, // This will fail
      workingPlugin, // This will still execute!
    ],
  })
);
```

**What happens:**

1. `faultyPlugin` throws an error
2. Error is caught and logged to console
3. `workingPlugin` executes normally
4. Documentation still renders (footer is added)

### Custom Error Handling

Use the `onError` hook to handle errors:

```javascript
const errorHandlerPlugin = createPlugin({
  name: "error-handler",
  hooks: {
    onError: (error, req, res, next) => {
      // Log to external service
      logToService(error);

      // Send alert if critical
      if (error.message.includes("CRITICAL")) {
        sendAlert(error);
      }

      // Continue error chain
      next(error);
    },
  },
});
```

---

## Best Practices

### DO

1. **Always call `next()`** in `onRequest` and `onError` hooks

   ```javascript
   onRequest: (req, res, next) => {
     // Do work
     next(); // Required!
   };
   ```

2. **Return HTML** in `beforeRender` and `afterRender` hooks

   ```javascript
   afterRender: (html) => {
     return html + "<footer>Footer</footer>"; // Return modified HTML
   };
   ```

3. **Use meaningful plugin names**

   ```javascript
   name: "google-analytics-v4"; // Good
   name: "plugin1"; // Bad
   ```

4. **Include version and description**

   ```javascript
   {
     name: 'my-plugin',
     version: '1.2.0',
     description: 'Adds custom analytics tracking'
   }
   ```

5. **Handle errors gracefully**
   ```javascript
   afterRender: (html) => {
     try {
       return modifyHtml(html);
     } catch (error) {
       console.error("Plugin error:", error);
       return html; // Return original HTML
     }
   };
   ```

### DON'T

1. **Don't forget `next()`**

   ```javascript
   onRequest: (req, res, next) => {
     console.log("Request received");
     // Missing next() - request hangs!
   };
   ```

2. **Don't mutate the original HTML without returning**

   ```javascript
   afterRender: (html) => {
     html += "<footer>Footer</footer>"; // Modifies but doesn't return!
   };
   ```

3. **Don't block the event loop**

   ```javascript
   onRequest: (req, res, next) => {
     for (let i = 0; i < 1000000000; i++) {} // Bad!
     next();
   };
   ```

4. **Don't rely on plugin order for critical logic**

   ```javascript
   // Plugin A
   afterRender: (html) => {
     global.myData = extractData(html); // Bad: relies on global state
     return html;
   };

   // Plugin B
   afterRender: (html) => {
     const data = global.myData; // Bad: depends on Plugin A execution
     return html;
   };
   ```

5. **Don't send response in `onRequest` hook** (unless intentional like auth)
   ```javascript
   onRequest: (req, res, next) => {
     res.send("Custom response"); // Breaks the normal flow
     // Don't call next() if you send a response
   };
   ```

---

## Next Steps

Now that you understand the plugin system:

1. **Explore [Built-in Plugins](Built-in-Plugins)** - See real-world implementations
2. **Read [Creating Custom Plugins](Creating-Custom-Plugins)** - Detailed guide with examples
3. **Check [Use Cases](Use-Cases)** - Get inspired by practical examples

---

## Quick Reference

| Hook           | When                   | Use For             | Signature (2nd arg)   | Must Return | Must Call next() |
| -------------- | ---------------------- | ------------------- | -------------------- | ----------- | ---------------- |
| `beforeRender` | Before HTML generation | Config modification | `options?: RedocOptions` | `string`    | No               |
| `afterRender`  | After HTML generation  | HTML injection      | `options?: RedocOptions` | `string`    | No               |
| `onRequest`    | On each request        | Auth, logging       | `void`      | Yes              |
| `onError`      | On error               | Error handling      | `void`      | Yes              |

---

**Questions?** Check out the [Use Cases](Use-Cases) page for practical examples!

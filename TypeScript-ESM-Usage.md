# TypeScript & ESM Usage Guide

## Overview

Starting with **v2.0.0**, `redoc-express-maintained` provides better ESM and TypeScript support through a named export.

## Why the Change?

The original default export had CommonJS/ESM interoperability issues that caused TypeScript errors when importing with ESM syntax. The named export `redocExpressMiddleware` solves this issue and provides better type inference.

## Import Syntax

### ✅ Recommended for TypeScript/ESM

```typescript
import {
  redocExpressMiddleware,
  type RedocExpressOptions,
} from "redoc-express-maintained";
```

### ✅ CommonJS (Still Supported)

```javascript
const redoc = require("redoc-express-maintained");
```

### ⚠️ Default Import (May cause issues in TypeScript/ESM)

```typescript
import redoc from "redoc-express-maintained"; // Can cause type errors
```

## Complete Examples

### TypeScript Example

```typescript
import express, { Express } from "express";
import {
  redocExpressMiddleware,
  type RedocExpressOptions,
} from "redoc-express-maintained";

const app: Express = express();

const redocOptions: RedocExpressOptions = {
  title: "API Documentation",
  specUrl: "/docs/swagger.json",
  redocOptions: {
    theme: {
      colors: {
        primary: {
          main: "#6EC5AB",
        },
      },
    },
  },
};

app.get("/docs", redocExpressMiddleware(redocOptions));

app.listen(3000, () => {
  console.log("Documentation available at http://localhost:3000/docs");
});
```

### TypeScript with Plugins

```typescript
import express, { Express } from "express";
import {
  redocExpressMiddleware,
  type RedocExpressOptions,
  authPlugin,
  cachePlugin,
  metricsPlugin,
  type Plugin,
} from "redoc-express-maintained";

const app: Express = express();

const plugins: Plugin[] = [
  cachePlugin({ ttl: 3600 }),
  authPlugin({ type: "basic", username: "admin", password: "secret" }),
  metricsPlugin({ logToConsole: true }),
];

const redocOptions: RedocExpressOptions = {
  title: "API Documentation",
  specUrl: "/docs/swagger.json",
  plugins,
};

app.get("/docs", redocExpressMiddleware(redocOptions));

app.listen(3000);
```

### Creating Custom Plugins (TypeScript)

```typescript
import { createPlugin } from "redoc-express-maintained";
import type { Plugin, PluginHooks } from "redoc-express-maintained";
import type { Request, Response, NextFunction } from "express";

const myCustomPlugin: Plugin = createPlugin({
  name: "my-custom-plugin",
  version: "1.0.0",
  hooks: {
    onRequest: (req: Request, res: Response, next: NextFunction) => {
      console.log(`Documentation accessed by ${req.ip}`);
      next();
    },
    afterRender: (html: string, _options?: { title?: string; specUrl?: string }): string => {
      return html.replace("</body>", "<footer>Custom Footer</footer></body>");
    },
  },
});

export default myCustomPlugin;
```

## Available Types

The package exports the following TypeScript types:

```typescript
import type {
  // Core types
  RedocExpressOptions,
  Plugin,

  // Plugin-specific types
  AuthPluginOptions,
  CachePluginOptions,
  MetricsPluginOptions,
  Metric,
} from "redoc-express-maintained";
```

## Migration from Beta to Stable

If you were using beta versions with type assertions:

**Before:**

```typescript
import redoc from "redoc-express-maintained";

app.get(
  "/docs",
  (
    redoc as unknown as (opts: {
      title: string;
      specUrl: string;
    }) => RequestHandler
  )({
    title: "API Docs",
    specUrl: "/docs/swagger.json",
  })
);
```

**After:**

```typescript
import { redocExpressMiddleware } from "redoc-express-maintained";

app.get(
  "/docs",
  redocExpressMiddleware({
    title: "API Docs",
    specUrl: "/docs/swagger.json",
  })
);
```

## Troubleshooting

### Error: "This expression is not callable"

**Solution:** Use the named export instead:

```typescript
import { redocExpressMiddleware } from "redoc-express-maintained";
```

### Error: "Cannot find module"

**Solution:** Ensure you have installed the package:

```bash
npm install redoc-express-maintained
# or
pnpm install redoc-express-maintained
```

### Error: Type issues with plugins

**Solution:** Import types explicitly:

```typescript
import type { Plugin } from "redoc-express-maintained";
```

## ESM Configuration

Ensure your `package.json` or `tsconfig.json` is configured for ESM:

**package.json:**

```json
{
  "type": "module"
}
```

**tsconfig.json:**

```json
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "node",
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true
  }
}
```

## Questions?

- Check our [GitHub Issues](https://github.com/Moltivie/redoc-express-maintained/issues)
- See [Plugin System](Plugin-System) for plugin documentation
- View [Use Cases](Use-Cases) for more examples

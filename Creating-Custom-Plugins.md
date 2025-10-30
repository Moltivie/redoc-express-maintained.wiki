# Creating Custom Plugins

> **NOTE:** Plugin system is available in v2.0.0-beta and later.
> Install with: `npm install redoc-express-maintained@beta`

This guide will teach you how to create your own plugins for `redoc-express-maintained`. Whether you need custom analytics, branding, security features, or integrations, you'll learn how to build production-ready plugins.

---

## Table of Contents

- [Plugin Basics](#plugin-basics)
- [Step-by-Step Tutorial](#step-by-step-tutorial)
- [Real-World Examples](#real-world-examples)
- [Testing Your Plugin](#testing-your-plugin)
- [Publishing Your Plugin](#publishing-your-plugin)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Plugin Basics

### Minimum Plugin Structure

Every plugin needs:
1. **name** - Unique identifier
2. **hooks** - Object with at least one hook function

```javascript
const { createPlugin } = require('redoc-express-maintained');

const myPlugin = createPlugin({
  name: 'my-plugin',
  hooks: {
    afterRender: (html) => html
  }
});
```

### Complete Plugin Structure

```javascript
const myPlugin = createPlugin({
  // Required
  name: 'my-plugin',
  
  // Optional but recommended
  version: '1.0.0',
  description: 'Adds custom functionality',
  
  // Optional configuration
  config: {
    option1: 'value1',
    option2: 'value2'
  },
  
  // Required: At least one hook
  hooks: {
    beforeRender: (html, options) => { /* ... */ },
    afterRender: (html) => { /* ... */ },
    onRequest: (req, res, next) => { /* ... */ },
    onError: (error, req, res, next) => { /* ... */ }
  }
});
```

---

## Step-by-Step Tutorial

Let's build a complete plugin from scratch that adds Google Analytics tracking to your documentation.

### Step 1: Set Up the Project

```bash
# Create a new directory for your plugin
mkdir analytics-plugin
cd analytics-plugin

# Initialize npm
npm init -y

# Install dependencies (if you need them)
npm install --save-dev jest
```

### Step 2: Create the Plugin File

Create `index.js`:

```javascript
/**
 * Google Analytics Plugin for redoc-express-maintained
 * Adds GA4 tracking to documentation pages
 */

function createAnalyticsPlugin(config = {}) {
  // Validate configuration
  if (!config.trackingId) {
    throw new Error('Analytics plugin requires a trackingId');
  }
  
  const {
    trackingId,
    debug = false,
    anonymizeIp = true
  } = config;
  
  return {
    name: 'google-analytics-plugin',
    version: '1.0.0',
    description: 'Adds Google Analytics 4 tracking',
    config,
    
    hooks: {
      afterRender: (html) => {
        if (debug) {
          console.log('[Analytics Plugin] Injecting GA4 script');
        }
        
        // Create the GA4 script
        const gaScript = `
          <!-- Google Analytics 4 -->
          <script async src="https://www.googletagmanager.com/gtag/js?id=${trackingId}"></script>
          <script>
            window.dataLayer = window.dataLayer || [];
            function gtag(){dataLayer.push(arguments);}
            gtag('js', new Date());
            gtag('config', '${trackingId}', {
              ${anonymizeIp ? "'anonymize_ip': true," : ''}
              'page_title': document.title,
              'page_location': window.location.href
            });
          </script>
        `;
        
        // Inject before closing </head> tag
        return html.replace('</head>', `${gaScript}</head>`);
      }
    }
  };
}

module.exports = { createAnalyticsPlugin };
```

### Step 3: Use Your Plugin

Create `test-server.js`:

```javascript
const express = require('express');
const redoc = require('redoc-express-maintained');
const { createAnalyticsPlugin } = require('./index');

const app = express();

// Create the plugin instance
const analyticsPlugin = createAnalyticsPlugin({
  trackingId: 'G-XXXXXXXXXX',  // Your GA4 ID
  debug: true,
  anonymizeIp: true
});

// Use it with redoc
app.get('/docs', redoc({
  title: 'My API Documentation',
  specUrl: 'https://petstore.swagger.io/v2/swagger.json',
  plugins: [analyticsPlugin]
}));

app.listen(3000, () => {
  console.log('Server running at http://localhost:3000/docs');
});
```

### Step 4: Test It

```bash
node test-server.js
```

Visit `http://localhost:3000/docs` and check:
1. Browser console (F12) - No errors
2. Network tab - GA4 script loads
3. GA4 Real-Time reports - See the pageview

---

## Real-World Examples

### Example 1: Custom Header/Footer Plugin

Add company branding to documentation:

```javascript
const { createPlugin } = require('redoc-express-maintained');

const brandingPlugin = createPlugin({
  name: 'company-branding',
  version: '1.0.0',
  
  config: {
    companyName: 'ACME Corporation',
    logoUrl: 'https://example.com/logo.png',
    supportEmail: 'support@example.com'
  },
  
  hooks: {
    afterRender: function(html) {
      const header = `
        <header style="
          background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
          color: white;
          padding: 20px;
          text-align: center;
          box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        ">
          <img src="${this.config.logoUrl}" alt="Logo" style="height: 40px; vertical-align: middle;">
          <h1 style="display: inline; margin-left: 15px; font-size: 24px;">
            ${this.config.companyName} API Documentation
          </h1>
        </header>
      `;
      
      const footer = `
        <footer style="
          background: #f5f5f5;
          padding: 20px;
          text-align: center;
          margin-top: 50px;
          border-top: 1px solid #ddd;
        ">
          <p>© ${new Date().getFullYear()} ${this.config.companyName}. All rights reserved.</p>
          <p>Need help? Contact us at <a href="mailto:${this.config.supportEmail}">${this.config.supportEmail}</a></p>
        </footer>
      `;
      
      return html
        .replace('<body>', `<body>${header}`)
        .replace('</body>', `${footer}</body>`);
    }
  }
});

module.exports = { brandingPlugin };
```

**Usage:**

```javascript
const { brandingPlugin } = require('./branding-plugin');

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [brandingPlugin]
}));
```

---

### Example 2: Rate Limiting Plugin

Protect documentation from abuse:

```javascript
const { createPlugin } = require('redoc-express-maintained');

function rateLimitPlugin(config = {}) {
  const {
    maxRequests = 100,
    windowMs = 15 * 60 * 1000, // 15 minutes
    message = 'Too many requests, please try again later.'
  } = config;
  
  // Store request counts per IP
  const requestCounts = new Map();
  
  // Clean up old entries periodically
  setInterval(() => {
    const now = Date.now();
    for (const [ip, data] of requestCounts.entries()) {
      if (now - data.resetTime > windowMs) {
        requestCounts.delete(ip);
      }
    }
  }, 60000); // Clean every minute
  
  return createPlugin({
    name: 'rate-limit-plugin',
    version: '1.0.0',
    description: 'Rate limiting for documentation',
    config,
    
    hooks: {
      onRequest: (req, res, next) => {
        const ip = req.ip || req.connection.remoteAddress;
        const now = Date.now();
        
        // Get or create entry for this IP
        let entry = requestCounts.get(ip);
        
        if (!entry || now - entry.resetTime > windowMs) {
          // New window
          entry = {
            count: 0,
            resetTime: now
          };
          requestCounts.set(ip, entry);
        }
        
        entry.count++;
        
        // Check if limit exceeded
        if (entry.count > maxRequests) {
          res.status(429).json({
            error: message,
            retryAfter: Math.ceil((entry.resetTime + windowMs - now) / 1000)
          });
          return;
        }
        
        // Add rate limit headers
        res.setHeader('X-RateLimit-Limit', maxRequests);
        res.setHeader('X-RateLimit-Remaining', maxRequests - entry.count);
        res.setHeader('X-RateLimit-Reset', new Date(entry.resetTime + windowMs).toISOString());
        
        next();
      }
    }
  });
}

module.exports = { rateLimitPlugin };
```

**Usage:**

```javascript
const { rateLimitPlugin } = require('./rate-limit-plugin');

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [
    rateLimitPlugin({
      maxRequests: 50,
      windowMs: 10 * 60 * 1000  // 10 minutes
    })
  ]
}));
```

---

### Example 3: Dark Mode Toggle Plugin

Add a dark mode switch:

```javascript
const { createPlugin } = require('redoc-express-maintained');

const darkModePlugin = createPlugin({
  name: 'dark-mode-toggle',
  version: '1.0.0',
  description: 'Adds dark mode toggle button',
  
  hooks: {
    afterRender: (html) => {
      const darkModeScript = `
        <style>
          .dark-mode-toggle {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 9999;
            background: #333;
            color: white;
            border: none;
            border-radius: 50px;
            padding: 10px 20px;
            cursor: pointer;
            box-shadow: 0 2px 8px rgba(0,0,0,0.3);
            transition: all 0.3s;
          }
          .dark-mode-toggle:hover {
            background: #555;
            transform: scale(1.05);
          }
          body.dark-mode {
            background: #1a1a1a !important;
            color: #ffffff !important;
          }
          body.dark-mode div {
            background: #2a2a2a !important;
          }
        </style>
        <button class="dark-mode-toggle" onclick="toggleDarkMode()">
          Dark Mode
        </button>
        <script>
          function toggleDarkMode() {
            document.body.classList.toggle('dark-mode');
            const button = document.querySelector('.dark-mode-toggle');
            if (document.body.classList.contains('dark-mode')) {
              button.textContent = 'Light Mode';
              localStorage.setItem('darkMode', 'enabled');
            } else {
              button.textContent = 'Dark Mode';
              localStorage.setItem('darkMode', 'disabled');
            }
          }
          
          // Restore dark mode preference
          if (localStorage.getItem('darkMode') === 'enabled') {
            document.body.classList.add('dark-mode');
            document.querySelector('.dark-mode-toggle').textContent = 'Light Mode';
          }
        </script>
      `;
      
      return html.replace('</body>', `${darkModeScript}</body>`);
    }
  }
});

module.exports = { darkModePlugin };
```

---

### Example 4: Version Selector Plugin

Allow users to switch between API versions:

```javascript
const { createPlugin } = require('redoc-express-maintained');

function versionSelectorPlugin(versions) {
  if (!Array.isArray(versions) || versions.length === 0) {
    throw new Error('versionSelectorPlugin requires an array of versions');
  }
  
  return createPlugin({
    name: 'version-selector',
    version: '1.0.0',
    description: 'Adds version selector dropdown',
    config: { versions },
    
    hooks: {
      afterRender: function(html) {
        const versionSelector = `
          <div style="
            position: fixed;
            top: 20px;
            left: 20px;
            z-index: 9999;
            background: white;
            padding: 10px;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.2);
          ">
            <label for="version-select" style="margin-right: 10px; font-weight: bold;">
              API Version:
            </label>
            <select id="version-select" onchange="switchVersion(this.value)" style="
              padding: 5px 10px;
              border-radius: 4px;
              border: 1px solid #ddd;
              cursor: pointer;
            ">
              ${this.config.versions.map(v => `
                <option value="${v.url}" ${v.default ? 'selected' : ''}>
                  ${v.label}
                </option>
              `).join('')}
            </select>
          </div>
          <script>
            function switchVersion(url) {
              window.location.href = url;
            }
          </script>
        `;
        
        return html.replace('<body>', `<body>${versionSelector}`);
      }
    }
  });
}

module.exports = { versionSelectorPlugin };
```

**Usage:**

```javascript
const { versionSelectorPlugin } = require('./version-selector-plugin');

app.get('/docs/v1', redoc({
  title: 'API v1',
  specUrl: '/specs/v1.json',
  plugins: [
    versionSelectorPlugin([
      { label: 'v1.0', url: '/docs/v1', default: true },
      { label: 'v2.0', url: '/docs/v2' },
      { label: 'v3.0 (Beta)', url: '/docs/v3' }
    ])
  ]
}));

app.get('/docs/v2', redoc({
  title: 'API v2',
  specUrl: '/specs/v2.json',
  plugins: [
    versionSelectorPlugin([
      { label: 'v1.0', url: '/docs/v1' },
      { label: 'v2.0', url: '/docs/v2', default: true },
      { label: 'v3.0 (Beta)', url: '/docs/v3' }
    ])
  ]
}));
```

---

## Testing Your Plugin

### Unit Testing with Jest

Create `plugin.test.js`:

```javascript
const { createAnalyticsPlugin } = require('./index');

describe('Analytics Plugin', () => {
  test('should throw error without trackingId', () => {
    expect(() => {
      createAnalyticsPlugin({});
    }).toThrow('Analytics plugin requires a trackingId');
  });
  
  test('should inject GA4 script', () => {
    const plugin = createAnalyticsPlugin({
      trackingId: 'G-TEST123'
    });
    
    const html = '<html><head></head><body>Content</body></html>';
    const result = plugin.hooks.afterRender(html);
    
    expect(result).toContain('gtag/js?id=G-TEST123');
    expect(result).toContain('gtag(');
  });
  
  test('should anonymize IP when configured', () => {
    const plugin = createAnalyticsPlugin({
      trackingId: 'G-TEST123',
      anonymizeIp: true
    });
    
    const html = '<html><head></head><body></body></html>';
    const result = plugin.hooks.afterRender(html);
    
    expect(result).toContain('anonymize_ip');
  });
});
```

Run tests:

```bash
npm test
```

### Integration Testing

Create `integration.test.js`:

```javascript
const express = require('express');
const request = require('supertest');
const redoc = require('redoc-express-maintained');
const { createAnalyticsPlugin } = require('./index');

describe('Analytics Plugin Integration', () => {
  let app;
  
  beforeEach(() => {
    app = express();
    const plugin = createAnalyticsPlugin({
      trackingId: 'G-TEST123'
    });
    
    app.get('/docs', redoc({
      title: 'Test Docs',
      specUrl: 'https://petstore.swagger.io/v2/swagger.json',
      plugins: [plugin]
    }));
  });
  
  test('should serve documentation with analytics', async () => {
    const response = await request(app).get('/docs');
    
    expect(response.status).toBe(200);
    expect(response.text).toContain('G-TEST123');
    expect(response.text).toContain('gtag');
  });
});
```

---

## Publishing Your Plugin

### 1. Prepare package.json

```json
{
  "name": "redoc-express-analytics-plugin",
  "version": "1.0.0",
  "description": "Google Analytics plugin for redoc-express-maintained",
  "main": "index.js",
  "keywords": [
    "redoc",
    "express",
    "plugin",
    "analytics",
    "ga4"
  ],
  "author": "Your Name",
  "license": "MIT",
  "peerDependencies": {
    "redoc-express-maintained": "^2.0.0"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/yourusername/redoc-express-analytics-plugin"
  }
}
```

### 2. Create README.md

```markdown
# Analytics Plugin for redoc-express-maintained

Adds Google Analytics 4 tracking to your API documentation.

## Installation

\`\`\`bash
npm install redoc-express-analytics-plugin
\`\`\`

## Usage

\`\`\`javascript
const { createAnalyticsPlugin } = require('redoc-express-analytics-plugin');

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [
    createAnalyticsPlugin({
      trackingId: 'G-XXXXXXXXXX'
    })
  ]
}));
\`\`\`

## Options

- `trackingId` (required) - Your GA4 measurement ID
- `anonymizeIp` (optional) - Anonymize IP addresses (default: true)
- `debug` (optional) - Enable debug logging (default: false)

## License

MIT
```

### 3. Publish to npm

```bash
# Login to npm
npm login

# Publish
npm publish
```

---

## Best Practices

### 1. Validate Configuration

```javascript
function myPlugin(config) {
  if (!config.requiredOption) {
    throw new Error('requiredOption is required');
  }
  
  if (typeof config.number !== 'number') {
    throw new Error('number must be a number');
  }
  
  return createPlugin({ /* ... */ });
}
```

### 2. Provide Defaults

```javascript
function myPlugin(config = {}) {
  const {
    option1 = 'default',
    option2 = 100,
    option3 = true
  } = config;
  
  return createPlugin({ /* ... */ });
}
```

### 3. Handle Errors Gracefully

```javascript
hooks: {
  afterRender: (html) => {
    try {
      return modifyHtml(html);
    } catch (error) {
      console.error('[My Plugin] Error:', error);
      return html; // Return original on error
    }
  }
}
```

### 4. Add TypeScript Types

Create `index.d.ts`:

```typescript
export interface AnalyticsPluginConfig {
  trackingId: string;
  anonymizeIp?: boolean;
  debug?: boolean;
}

export function createAnalyticsPlugin(config: AnalyticsPluginConfig): Plugin;
```

### 5. Document Your Plugin

- Clear README with examples
- JSDoc comments in code
- Example usage
- Configuration options table

### 6. Make it Configurable

```javascript
// Bad: Hard-coded
const plugin = createPlugin({
  hooks: {
    afterRender: (html) => html.replace('</body>', '<footer>© 2025</footer></body>')
  }
});

// Good: Configurable
function footerPlugin(config) {
  return createPlugin({
    hooks: {
      afterRender: (html) => {
        const footer = `<footer>${config.text}</footer>`;
        return html.replace('</body>', `${footer}</body>`);
      }
    }
  });
}
```

---

## Troubleshooting

### Plugin Not Executing

**Problem:** Plugin hooks don't run.

**Solution:**
1. Check plugin is in the `plugins` array
2. Verify hook name is correct (`beforeRender`, not `before_render`)
3. Check console for errors

```javascript
// Verify plugin is registered
plugins: [
  myPlugin  // Correct
]

// Common mistakes
plugins: myPlugin  // Not an array
```

### HTML Not Modified

**Problem:** `afterRender` hook doesn't modify HTML.

**Solution:**
1. Make sure you **return** the modified HTML
2. Check your HTML replacement string is valid

```javascript
// Wrong: Doesn't return
afterRender: (html) => {
  html.replace('</body>', '<footer></footer></body>');
}

// Correct: Returns modified HTML
afterRender: (html) => {
  return html.replace('</body>', '<footer></footer></body>');
}
```

### Request Hangs

**Problem:** Request never completes.

**Solution:**
1. Call `next()` in `onRequest` hook
2. Don't send response AND call `next()`

```javascript
// Wrong: Doesn't call next()
onRequest: (req, res, next) => {
  console.log('Request');
  // Missing next()!
}

// Correct
onRequest: (req, res, next) => {
  console.log('Request');
  next();  // Required
}
```

### TypeScript Errors

**Problem:** Type errors when using plugin.

**Solution:**
1. Add `index.d.ts` with type definitions
2. Export types from your plugin

```typescript
import { Plugin } from 'redoc-express-maintained';

export interface MyPluginConfig {
  option1: string;
  option2?: number;
}

export function myPlugin(config: MyPluginConfig): Plugin;
```

---

## Next Steps

- **See more examples**: [Use Cases](Use-Cases)
- **Learn about built-in plugins**: [Built-in Plugins](Built-in-Plugins)
- **Understand the system**: [Plugin System](Plugin-System)

---

**Ready to build?** Start with a simple plugin and iterate!

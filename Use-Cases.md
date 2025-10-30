# Use Cases & Examples

This page showcases **15 real-world use cases** for the plugin system. Each example is production-ready and demonstrates a different aspect of extensibility.

---

## Table of Contents

1. [Google Analytics Integration](#1-google-analytics-integration)
2. [Custom Branding](#2-custom-branding)
3. [JWT Authentication](#3-jwt-authentication)
4. [Rate Limiting](#4-rate-limiting)
5. [Request Logging](#5-request-logging)
6. [Error Tracking (Sentry)](#6-error-tracking-sentry)
7. [Custom CSS Themes](#7-custom-css-themes)
8. [API Version Selector](#8-api-version-selector)
9. [Multi-Language Support](#9-multi-language-support)
10. [Security Headers](#10-security-headers)
11. [Performance Monitoring](#11-performance-monitoring)
12. [A/B Testing](#12-ab-testing)
13. [Feature Flags](#13-feature-flags)
14. [Custom Search](#14-custom-search)
15. [Webhooks Notification](#15-webhooks-notification)

---

## 1. Google Analytics Integration

Track who views your documentation and which sections they visit.

```javascript
const { createPlugin } = require('redoc-express-maintained');

const analyticsPlugin = createPlugin({
  name: 'google-analytics',
  version: '1.0.0',
  config: { trackingId: 'G-XXXXXXXXXX' },
  
  hooks: {
    afterRender: function(html) {
      const gaScript = `
        <script async src="https://www.googletagmanager.com/gtag/js?id=${this.config.trackingId}"></script>
        <script>
          window.dataLayer = window.dataLayer || [];
          function gtag(){dataLayer.push(arguments);}
          gtag('js', new Date());
          gtag('config', '${this.config.trackingId}');
        </script>
      `;
      return html.replace('</head>', `${gaScript}</head>`);
    }
  }
});

// Use it
app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [analyticsPlugin]
}));
```

**When to use:** Track documentation usage, popular endpoints, and user behavior.

---

## 2. Custom Branding

Add your company logo, colors, and footer to documentation.

```javascript
const { createPlugin } = require('redoc-express-maintained');

const brandingPlugin = createPlugin({
  name: 'company-branding',
  config: {
    companyName: 'ACME Corp',
    logoUrl: 'https://example.com/logo.png',
    primaryColor: '#3f51b5',
    supportEmail: 'support@example.com'
  },
  
  hooks: {
    afterRender: function(html) {
      const header = `
        <header style="background: ${this.config.primaryColor}; color: white; padding: 20px; text-align: center;">
          <img src="${this.config.logoUrl}" alt="Logo" style="height: 40px; vertical-align: middle;">
          <h1 style="display: inline; margin-left: 15px;">${this.config.companyName} API</h1>
        </header>
      `;
      
      const footer = `
        <footer style="background: #f5f5f5; padding: 20px; text-align: center; margin-top: 50px;">
          <p>© ${new Date().getFullYear()} ${this.config.companyName}</p>
          <p>Contact: <a href="mailto:${this.config.supportEmail}">${this.config.supportEmail}</a></p>
        </footer>
      `;
      
      return html
        .replace('<body>', `<body>${header}`)
        .replace('</body>', `${footer}</body>`);
    }
  }
});

app.get('/docs', redoc({
  title: 'API Documentation',
  specUrl: '/spec.json',
  plugins: [brandingPlugin]
}));
```

**When to use:** White-label documentation, add company identity, professional appearance.

---

## 3. JWT Authentication

Protect documentation with JWT tokens.

```javascript
const { authPlugin } = require('redoc-express-maintained/plugins');
const jwt = require('jsonwebtoken');

const jwtAuthPlugin = authPlugin({
  type: 'custom',
  validate: async (req) => {
    const token = req.headers.authorization?.replace('Bearer ', '');
    
    if (!token) return false;
    
    try {
      const decoded = jwt.verify(token, process.env.JWT_SECRET);
      
      // Check if user has 'docs:read' permission
      return decoded.permissions?.includes('docs:read');
    } catch (error) {
      console.error('JWT validation failed:', error.message);
      return false;
    }
  }
});

app.get('/docs', redoc({
  title: 'Protected API Docs',
  specUrl: '/spec.json',
  plugins: [jwtAuthPlugin]
}));
```

**Test it:**

```bash
# Get JWT token (from your auth system)
TOKEN=$(curl -X POST https://api.example.com/auth/login \
  -d '{"username":"user","password":"pass"}' | jq -r '.token')

# Access docs with token
curl -H "Authorization: Bearer $TOKEN" http://localhost:3000/docs
```

**When to use:** Enterprise documentation, role-based access, existing JWT infrastructure.

---

## 4. Rate Limiting

Prevent abuse by limiting requests per IP.

```javascript
const { createPlugin } = require('redoc-express-maintained');

function rateLimitPlugin(config = {}) {
  const { maxRequests = 100, windowMs = 15 * 60 * 1000 } = config;
  const requests = new Map();
  
  // Cleanup old entries every minute
  setInterval(() => {
    const now = Date.now();
    for (const [ip, data] of requests.entries()) {
      if (now - data.resetTime > windowMs) {
        requests.delete(ip);
      }
    }
  }, 60000);
  
  return createPlugin({
    name: 'rate-limit',
    hooks: {
      onRequest: (req, res, next) => {
        const ip = req.ip;
        const now = Date.now();
        
        let data = requests.get(ip);
        if (!data || now - data.resetTime > windowMs) {
          data = { count: 0, resetTime: now };
          requests.set(ip, data);
        }
        
        data.count++;
        
        if (data.count > maxRequests) {
          return res.status(429).json({
            error: 'Too many requests',
            retryAfter: Math.ceil((data.resetTime + windowMs - now) / 1000)
          });
        }
        
        res.setHeader('X-RateLimit-Limit', maxRequests);
        res.setHeader('X-RateLimit-Remaining', maxRequests - data.count);
        next();
      }
    }
  });
}

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [
    rateLimitPlugin({ maxRequests: 50, windowMs: 10 * 60 * 1000 })
  ]
}));
```

**When to use:** Public documentation, prevent DDoS, fair usage enforcement.

---

## 5. Request Logging

Log all documentation access for auditing.

```javascript
const { createPlugin } = require('redoc-express-maintained');
const fs = require('fs');

const loggingPlugin = createPlugin({
  name: 'request-logger',
  hooks: {
    onRequest: (req, res, next) => {
      const logEntry = {
        timestamp: new Date().toISOString(),
        ip: req.ip,
        method: req.method,
        path: req.path,
        userAgent: req.headers['user-agent'],
        referer: req.headers.referer
      };
      
      // Log to file
      fs.appendFileSync('docs-access.log', JSON.stringify(logEntry) + '\n');
      
      // Log to console
      console.log(`[DOCS ACCESS] ${logEntry.ip} - ${logEntry.path}`);
      
      next();
    }
  }
});

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [loggingPlugin]
}));
```

**When to use:** Compliance requirements, security auditing, usage analysis.

---

## 6. Error Tracking (Sentry)

Automatically report errors to Sentry.

```javascript
const { createPlugin } = require('redoc-express-maintained');
const Sentry = require('@sentry/node');

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV
});

const sentryPlugin = createPlugin({
  name: 'sentry-integration',
  hooks: {
    onError: (error, req, res, next) => {
      Sentry.captureException(error, {
        tags: {
          component: 'docs',
          path: req.path
        },
        user: {
          ip_address: req.ip
        },
        extra: {
          method: req.method,
          headers: req.headers
        }
      });
      
      console.error('[Sentry] Error reported:', error.message);
      next(error);
    }
  }
});

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [sentryPlugin]
}));
```

**When to use:** Production monitoring, error tracking, debugging.

---

## 7. Custom CSS Themes

Apply custom styling to documentation.

```javascript
const { createPlugin } = require('redoc-express-maintained');

const darkThemePlugin = createPlugin({
  name: 'dark-theme',
  hooks: {
    afterRender: (html) => {
      const customCSS = `
        <style>
          body {
            background: #1a1a1a !important;
            color: #ffffff !important;
          }
          .redoc-wrap {
            background: #2a2a2a !important;
          }
          h1, h2, h3, h4, h5, h6 {
            color: #ffffff !important;
          }
          a {
            color: #64b5f6 !important;
          }
          code {
            background: #424242 !important;
            color: #66ff66 !important;
          }
        </style>
      `;
      return html.replace('</head>', `${customCSS}</head>`);
    }
  }
});

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [darkThemePlugin]
}));
```

**When to use:** Custom branding, dark mode, accessibility improvements.

---

## 8. API Version Selector

Let users switch between API versions.

```javascript
const { createPlugin } = require('redoc-express-maintained');

function versionSelectorPlugin(versions) {
  return createPlugin({
    name: 'version-selector',
    config: { versions },
    hooks: {
      afterRender: function(html) {
        const selector = `
          <div style="position: fixed; top: 20px; right: 20px; z-index: 9999; background: white; padding: 10px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.2);">
            <select onchange="window.location.href=this.value" style="padding: 8px; border-radius: 4px;">
              ${this.config.versions.map(v => `
                <option value="${v.url}" ${v.current ? 'selected' : ''}>${v.label}</option>
              `).join('')}
            </select>
          </div>
        `;
        return html.replace('<body>', `<body>${selector}`);
      }
    }
  });
}

// v1 endpoint
app.get('/docs/v1', redoc({
  title: 'API v1.0',
  specUrl: '/specs/v1.json',
  plugins: [
    versionSelectorPlugin([
      { label: 'v1.0', url: '/docs/v1', current: true },
      { label: 'v2.0', url: '/docs/v2' }
    ])
  ]
}));

// v2 endpoint
app.get('/docs/v2', redoc({
  title: 'API v2.0',
  specUrl: '/specs/v2.json',
  plugins: [
    versionSelectorPlugin([
      { label: 'v1.0', url: '/docs/v1' },
      { label: 'v2.0', url: '/docs/v2', current: true }
    ])
  ]
}));
```

**When to use:** Multiple API versions, backward compatibility, staged rollouts.

---

## 9. Multi-Language Support

Detect user language and serve localized documentation.

```javascript
const { createPlugin } = require('redoc-express-maintained');

const i18nPlugin = createPlugin({
  name: 'internationalization',
  config: {
    translations: {
      en: { title: 'API Documentation', description: 'Complete API reference' },
      es: { title: 'Documentación API', description: 'Referencia completa de la API' },
      fr: { title: 'Documentation API', description: 'Référence API complète' }
    }
  },
  hooks: {
    beforeRender: function(html, options) {
      // Detect language (simplified)
      const lang = options.lang || 'en';
      const translations = this.config.translations[lang] || this.config.translations.en;
      
      // Replace placeholders
      return html
        .replace('{{title}}', translations.title)
        .replace('{{description}}', translations.description);
    }
  }
});

// Route with language parameter
app.get('/docs/:lang?', (req, res, next) => {
  const lang = req.params.lang || 'en';
  
  redoc({
    title: '{{title}}',
    specUrl: `/specs/${lang}/spec.json`,
    plugins: [i18nPlugin]
  })(req, res, next);
});
```

**Access:**
- English: `http://localhost:3000/docs/en`
- Spanish: `http://localhost:3000/docs/es`
- French: `http://localhost:3000/docs/fr`

**When to use:** International APIs, multi-market products, localization requirements.

---

## 10. Security Headers

Add security headers to protect documentation.

```javascript
const { createPlugin } = require('redoc-express-maintained');

const securityHeadersPlugin = createPlugin({
  name: 'security-headers',
  hooks: {
    onRequest: (req, res, next) => {
      // Prevent clickjacking
      res.setHeader('X-Frame-Options', 'DENY');
      
      // Prevent MIME sniffing
      res.setHeader('X-Content-Type-Options', 'nosniff');
      
      // XSS Protection
      res.setHeader('X-XSS-Protection', '1; mode=block');
      
      // Content Security Policy
      res.setHeader('Content-Security-Policy', 
        "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'");
      
      // Referrer Policy
      res.setHeader('Referrer-Policy', 'no-referrer');
      
      // HSTS (if using HTTPS)
      if (req.secure) {
        res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
      }
      
      next();
    }
  }
});

app.get('/docs', redoc({
  title: 'Secure API Docs',
  specUrl: '/spec.json',
  plugins: [securityHeadersPlugin]
}));
```

**When to use:** Production environments, security compliance, PCI/HIPAA requirements.

---

## 11. Performance Monitoring

Track documentation rendering performance.

```javascript
const { createPlugin } = require('redoc-express-maintained');

const performancePlugin = createPlugin({
  name: 'performance-monitor',
  hooks: {
    onRequest: (req, res, next) => {
      req.startTime = Date.now();
      
      // Override res.send to measure response time
      const originalSend = res.send;
      res.send = function(body) {
        const responseTime = Date.now() - req.startTime;
        
        // Log slow requests
        if (responseTime > 1000) {
          console.warn(`[SLOW] Documentation rendered in ${responseTime}ms`);
        }
        
        // Add header
        res.setHeader('X-Response-Time', `${responseTime}ms`);
        
        return originalSend.call(this, body);
      };
      
      next();
    }
  }
});

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [performancePlugin]
}));
```

**When to use:** Performance optimization, SLA monitoring, debugging slow renders.

---

## 12. A/B Testing

Test different documentation layouts or features.

```javascript
const { createPlugin } = require('redoc-express-maintained');

const abTestPlugin = createPlugin({
  name: 'ab-testing',
  config: {
    experimentName: 'new-layout',
    variantA: '<div class="banner-old">Try our API!</div>',
    variantB: '<div class="banner-new">Supercharge with our API</div>'
  },
  hooks: {
    afterRender: function(html) {
      // Assign variant based on user ID or random
      const variant = Math.random() < 0.5 ? 'A' : 'B';
      const banner = variant === 'A' ? this.config.variantA : this.config.variantB;
      
      // Track variant (send to analytics)
      const trackingScript = `
        <script>
          gtag('event', 'experiment_impression', {
            experiment_id: '${this.config.experimentName}',
            variant_id: '${variant}'
          });
        </script>
      `;
      
      return html
        .replace('<body>', `<body>${banner}`)
        .replace('</body>', `${trackingScript}</body>`);
    }
  }
});

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [abTestPlugin]
}));
```

**When to use:** Optimize documentation UX, test new features, data-driven decisions.

---

## 13. Feature Flags

Enable/disable features dynamically.

```javascript
const { createPlugin } = require('redoc-express-maintained');

function featureFlagPlugin(flags) {
  return createPlugin({
    name: 'feature-flags',
    config: { flags },
    hooks: {
      afterRender: function(html) {
        let modifiedHtml = html;
        
        // Add beta badge if enabled
        if (this.config.flags.showBetaBadge) {
          modifiedHtml = modifiedHtml.replace(
            '<h1>',
            '<h1><span style="background: orange; color: white; padding: 5px; border-radius: 4px; margin-left: 10px;">BETA</span> '
          );
        }
        
        // Add search if enabled
        if (this.config.flags.enableSearch) {
          const searchBar = '<input type="search" placeholder="Search documentation..." />';
          modifiedHtml = modifiedHtml.replace('<body>', `<body>${searchBar}`);
        }
        
        // Add feedback widget if enabled
        if (this.config.flags.enableFeedback) {
          const feedbackWidget = `
            <div style="position: fixed; bottom: 20px; right: 20px;">
              <button onclick="alert('Feedback form would open here')">
                Feedback
              </button>
            </div>
          `;
          modifiedHtml = modifiedHtml.replace('</body>', `${feedbackWidget}</body>`);
        }
        
        return modifiedHtml;
      }
    }
  });
}

// Load flags from environment or config service
const flags = {
  showBetaBadge: process.env.SHOW_BETA_BADGE === 'true',
  enableSearch: process.env.ENABLE_SEARCH === 'true',
  enableFeedback: process.env.ENABLE_FEEDBACK === 'true'
};

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [featureFlagPlugin(flags)]
}));
```

**When to use:** Gradual rollouts, beta features, environment-specific features.

---

## 14. Custom Search

Add custom search functionality.

```javascript
const { createPlugin } = require('redoc-express-maintained');

const searchPlugin = createPlugin({
  name: 'custom-search',
  hooks: {
    afterRender: (html) => {
      const searchWidget = `
        <div style="position: fixed; top: 20px; left: 50%; transform: translateX(-50%); z-index: 9999;">
          <input 
            type="search" 
            id="docs-search" 
            placeholder="Search endpoints..."
            style="padding: 10px; width: 400px; border-radius: 20px; border: 2px solid #ddd;"
            oninput="searchDocs(this.value)"
          />
        </div>
        <script>
          function searchDocs(query) {
            if (!query) {
              document.querySelectorAll('[data-section]').forEach(el => el.style.display = '');
              return;
            }
            
            const lowerQuery = query.toLowerCase();
            document.querySelectorAll('[data-section]').forEach(el => {
              const text = el.textContent.toLowerCase();
              el.style.display = text.includes(lowerQuery) ? '' : 'none';
            });
          }
        </script>
      `;
      return html.replace('<body>', `<body>${searchWidget}`);
    }
  }
});

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [searchPlugin]
}));
```

**When to use:** Improve discoverability, large APIs, enhance user experience.

---

## 15. Webhooks Notification

Notify external systems when documentation is accessed.

```javascript
const { createPlugin } = require('redoc-express-maintained');
const axios = require('axios');

const webhookPlugin = createPlugin({
  name: 'webhook-notifications',
  config: {
    webhookUrl: process.env.WEBHOOK_URL || 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'
  },
  hooks: {
    onRequest: async function(req, res, next) {
      // Send webhook notification (non-blocking)
      axios.post(this.config.webhookUrl, {
        text: `Documentation accessed by ${req.ip}`,
        blocks: [
          {
            type: 'section',
            text: {
              type: 'mrkdwn',
              text: `*Documentation Access*\n*IP:* ${req.ip}\n*Time:* ${new Date().toISOString()}\n*Path:* ${req.path}`
            }
          }
        ]
      }).catch(err => console.error('Webhook failed:', err));
      
      next();
    }
  }
});

app.get('/docs', redoc({
  title: 'API Docs',
  specUrl: '/spec.json',
  plugins: [webhookPlugin]
}));
```

**When to use:** Team notifications, integration with Slack/Teams/Discord, monitoring.

---

## Combining Multiple Use Cases

Here's a production-ready setup combining several plugins:

```javascript
const express = require('express');
const redoc = require('redoc-express-maintained');
const { cachePlugin, authPlugin, metricsPlugin } = require('redoc-express-maintained/plugins');

const app = express();

// Configure all plugins
const cache = cachePlugin({ ttl: 3600 });
const auth = authPlugin({ type: 'basic', username: 'admin', password: process.env.DOCS_PASSWORD });
const metrics = metricsPlugin({ logToConsole: true });

// Custom plugins
const { analyticsPlugin } = require('./plugins/analytics');
const { brandingPlugin } = require('./plugins/branding');
const { securityHeadersPlugin } = require('./plugins/security');

// Production documentation endpoint
app.get('/docs', redoc({
  title: 'Production API Documentation',
  specUrl: '/api/openapi.json',
  plugins: [
    securityHeadersPlugin,  // Security headers
    metrics,                // Track usage
    auth,                   // Protect with auth
    cache,                  // Cache responses
    brandingPlugin,         // Company branding
    analyticsPlugin         // Google Analytics
  ]
}));

app.listen(3000);
```

---

## Need More Ideas?

Check out:
- **[Plugin System](Plugin-System)** - Understanding hooks and lifecycle
- **[Built-in Plugins](Built-in-Plugins)** - Ready-to-use plugins
- **[Creating Custom Plugins](Creating-Custom-Plugins)** - Build your own

---

**Questions?** Open an issue on [GitHub](https://github.com/Malvine/redoc-express-maintained/issues)!


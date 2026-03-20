# Manifest V3 Reference

## Table of Contents
1. [Manifest Structure](#manifest-structure)
2. [Permissions Guide](#permissions-guide)
3. [Content Scripts Configuration](#content-scripts)
4. [Background Service Worker](#background-service-worker)
5. [UI Surface Declarations](#ui-surfaces)
6. [Web Accessible Resources](#web-accessible-resources)
7. [Content Security Policy](#csp)
8. [Internationalization](#i18n)

---

## Manifest Structure {#manifest-structure}

Every field available in manifest.json:

```jsonc
{
  // REQUIRED
  "manifest_version": 3,
  "name": "My Extension",
  "version": "1.0.0",

  // RECOMMENDED
  "description": "What this extension does",
  "icons": {
    "16": "icons/icon-16.png",
    "32": "icons/icon-32.png",
    "48": "icons/icon-48.png",
    "128": "icons/icon-128.png"
  },

  // PERMISSIONS (see detailed guide below)
  "permissions": [],
  "optional_permissions": [],
  "host_permissions": [],
  "optional_host_permissions": [],

  // BACKGROUND
  "background": {
    "service_worker": "src/background/index.js",
    "type": "module"   // enables ES module imports
  },

  // CONTENT SCRIPTS
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["src/content/isolated-world.js"],
      "css": ["src/content/styles.css"],
      "run_at": "document_idle",
      "world": "ISOLATED"
    }
  ],

  // UI SURFACES
  "action": {
    "default_popup": "src/popup/index.html",
    "default_icon": { "16": "icons/icon-16.png", "128": "icons/icon-128.png" },
    "default_title": "Click to open"
  },
  "side_panel": {
    "default_path": "src/sidepanel/index.html"
  },
  "options_ui": {
    "page": "src/options/index.html",
    "open_in_tab": true
  },
  "devtools_page": "src/devtools/index.html",
  "chrome_url_overrides": {
    "newtab": "src/newtab/index.html"
  },

  // SECURITY
  "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'"
  },

  // RESOURCES
  "web_accessible_resources": [
    {
      "resources": ["images/*", "styles/*"],
      "matches": ["<all_urls>"]
    }
  ],

  // i18n
  "default_locale": "en"
}
```

---

## Permissions Guide {#permissions-guide}

### Permission Types

| Type | When to Use | User Impact |
|------|------------|-------------|
| `permissions` | Always needed | Shown at install |
| `optional_permissions` | Needed sometimes | Requested at runtime |
| `host_permissions` | Access to specific websites | Shown at install |
| `optional_host_permissions` | Access to sites sometimes | Requested at runtime |

### Common Permissions

| Permission | What It Grants | Required For |
|-----------|---------------|-------------|
| `storage` | `chrome.storage.local/sync/session` | Persisting any data |
| `activeTab` | Temporary access to the current tab when user clicks extension | Running scripts on the current page |
| `tabs` | `chrome.tabs.query()`, read tab URLs/titles | Knowing what pages are open |
| `scripting` | `chrome.scripting.executeScript()` | Programmatically injecting scripts |
| `sidePanel` | `chrome.sidePanel.*` | Using the side panel API |
| `contextMenus` | `chrome.contextMenus.*` | Adding right-click menu items |
| `notifications` | `chrome.notifications.*` | Showing desktop notifications |
| `alarms` | `chrome.alarms.*` | Scheduling recurring tasks |
| `bookmarks` | `chrome.bookmarks.*` | Reading/writing bookmarks |
| `history` | `chrome.history.*` | Reading browsing history |
| `cookies` | `chrome.cookies.*` | Reading/writing cookies |
| `downloads` | `chrome.downloads.*` | Managing downloads |
| `webRequest` | `chrome.webRequest.*` | Observing network requests |
| `declarativeNetRequest` | `chrome.declarativeNetRequest.*` | Blocking/modifying network requests (MV3 way) |
| `identity` | `chrome.identity.*` | OAuth2 authentication |
| `management` | `chrome.management.*` | Managing other extensions |
| `unlimitedStorage` | No 10MB storage limit | Large data storage |
| `clipboardRead` / `clipboardWrite` | Clipboard access | Reading from or writing to clipboard |
| `tts` | `chrome.tts.*` | Text-to-speech |

### Host Permissions

Control which websites the extension can access:

```jsonc
"host_permissions": [
  "<all_urls>",                    // All websites (triggers strong warning)
  "https://example.com/*",         // Specific domain
  "https://*.example.com/*",       // All subdomains
  "*://example.com/*",             // HTTP and HTTPS
  "https://example.com/api/*"      // Specific path
]
```

### Requesting Optional Permissions at Runtime

```javascript
// Check if we have a permission
const hasPermission = await chrome.permissions.contains({
  permissions: ['bookmarks'],
});

// Request it (must be triggered by user gesture like a button click)
if (!hasPermission) {
  const granted = await chrome.permissions.request({
    permissions: ['bookmarks'],
  });

  if (granted) {
    // Permission was granted — use the API
  } else {
    // Permission was denied — show fallback
  }
}
```

### Choosing Permissions Wisely

1. **Start with zero permissions.** Add only what you need.
2. **Prefer `activeTab` over host permissions** when you only need the current page.
3. **Use optional permissions** for features that not all users need.
4. **Avoid `<all_urls>`** unless the extension truly works on every website.

Each permission you add is shown to users during installation. Users are more likely to install extensions that request fewer permissions.

---

## Content Scripts Configuration {#content-scripts}

### Match Patterns

```jsonc
"content_scripts": [
  {
    "matches": ["<all_urls>"],                    // Every page
    "matches": ["https://example.com/*"],         // Specific domain
    "matches": ["*://*.example.com/*"],            // All subdomains
    "matches": ["https://example.com/app/*"],      // Specific path
    "exclude_matches": ["*://example.com/admin/*"] // Exclude paths
  }
]
```

### Run Timing

| `run_at` Value | When It Runs | Best For |
|---------------|-------------|----------|
| `document_start` | Before DOM exists, before any page scripts | Intercepting page JS (MAIN world), monkey-patching |
| `document_idle` | After DOM is ready (default) | Reading/modifying DOM, most content scripts |
| `document_end` | After DOM is parsed but before images/subresources | DOM manipulation that should happen early |

### World Configuration

```jsonc
"content_scripts": [
  {
    "matches": ["<all_urls>"],
    "js": ["src/content/main-world.js"],
    "run_at": "document_start",
    "world": "MAIN"              // Runs in page's JS context
  },
  {
    "matches": ["<all_urls>"],
    "js": ["src/content/isolated-world.js"],
    "run_at": "document_idle",
    "world": "ISOLATED"          // Default — runs in extension sandbox
  }
]
```

### Programmatic Injection

Instead of declaring content scripts in the manifest, inject them on demand:

```javascript
// In background service worker
await chrome.scripting.executeScript({
  target: { tabId: tab.id },
  files: ['src/content/my-script.js'],
  world: 'MAIN', // or 'ISOLATED' (default)
});

// Or inject a function directly
await chrome.scripting.executeScript({
  target: { tabId: tab.id },
  func: (greeting) => {
    document.title = greeting;
  },
  args: ['Hello from extension!'],
});
```

Programmatic injection requires the `scripting` permission and either `activeTab` or host permissions for the target page.

---

## Background Service Worker {#background-service-worker}

```jsonc
"background": {
  "service_worker": "src/background/index.js",
  "type": "module"    // Required for ES module imports
}
```

### Service Worker Lifecycle

The service worker is NOT persistent. Chrome starts it when:
- The extension is installed or updated
- A message is received (`chrome.runtime.onMessage`)
- An alarm fires (`chrome.alarms`)
- A user clicks the extension icon
- A context menu item is clicked
- An event the extension is listening for fires

Chrome stops it after ~30 seconds of inactivity.

### Implications for Your Code

```javascript
// BAD — state lost when service worker restarts
let cache = new Map();

// GOOD — persist to chrome.storage
chrome.runtime.onMessage.addListener((msg, sender, sendResponse) => {
  if (msg.type === 'GET_DATA') {
    chrome.storage.session.get('cache').then(({ cache }) => {
      sendResponse(cache || {});
    });
    return true; // async
  }
});
```

---

## UI Surface Declarations {#ui-surfaces}

See `references/ui-surfaces.md` for detailed implementation guides.

```jsonc
// Popup — small window when clicking extension icon
"action": {
  "default_popup": "src/popup/index.html"
}

// Side panel — persistent panel alongside web pages
"side_panel": {
  "default_path": "src/sidepanel/index.html"
}

// Options page — settings page for the extension
"options_ui": {
  "page": "src/options/index.html",
  "open_in_tab": true              // false = embedded in chrome://extensions
}

// DevTools panel — inside Chrome DevTools
"devtools_page": "src/devtools/index.html"

// New tab override — replaces the new tab page
"chrome_url_overrides": {
  "newtab": "src/newtab/index.html"
}
```

---

## Web Accessible Resources {#web-accessible-resources}

Files that web pages (or content scripts in MAIN world) can access:

```jsonc
"web_accessible_resources": [
  {
    "resources": ["images/*", "fonts/*", "_locales/*"],
    "matches": ["<all_urls>"]
  },
  {
    "resources": ["api-helper.js"],
    "matches": ["https://example.com/*"]  // Only this domain
  }
]
```

Access from content scripts or web pages:
```javascript
const url = chrome.runtime.getURL('images/logo.png');
// url = "chrome-extension://<extension-id>/images/logo.png"
```

---

## Content Security Policy {#csp}

MV3 enforces a strict CSP. You cannot:
- Use `eval()`, `new Function()`, or `setTimeout/setInterval` with strings
- Load scripts from external URLs (CDNs)
- Use inline scripts in HTML (`<script>alert('hi')</script>`)

```jsonc
// Default CSP (applied automatically if not specified)
"content_security_policy": {
  "extension_pages": "script-src 'self'; object-src 'self'"
}

// To connect to external APIs, add connect-src:
"content_security_policy": {
  "extension_pages": "script-src 'self'; object-src 'self'; connect-src 'self' https://api.example.com"
}
```

---

## Internationalization {#i18n}

### Setting Up i18n

1. Add `"default_locale": "en"` to manifest
2. Create `public/_locales/en/messages.json`:

```json
{
  "extension_name": {
    "message": "My Extension"
  },
  "extension_description": {
    "message": "Does useful things"
  },
  "greeting": {
    "message": "Hello, $USER$!",
    "description": "Greeting shown to user",
    "placeholders": {
      "user": {
        "content": "$1",
        "example": "World"
      }
    }
  }
}
```

3. Use in manifest:
```jsonc
"name": "__MSG_extension_name__",
"description": "__MSG_extension_description__"
```

4. Use in JavaScript:
```javascript
const greeting = chrome.i18n.getMessage('greeting', ['Alice']);
// "Hello, Alice!"
```

5. Use in HTML:
```html
<span data-i18n="greeting">Hello!</span>
<script>
  document.querySelectorAll('[data-i18n]').forEach(el => {
    el.textContent = chrome.i18n.getMessage(el.dataset.i18n);
  });
</script>
```

### Adding Languages

Create additional locale directories:
```
public/_locales/
├── en/messages.json
├── es/messages.json
├── fr/messages.json
└── ja/messages.json
```

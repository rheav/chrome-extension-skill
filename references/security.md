# Chrome Extension Security

## Table of Contents
1. [Content Security Policy (CSP)](#csp)
2. [Input Sanitization](#sanitization)
3. [Permission Scoping](#permissions)
4. [Message Validation](#message-validation)
5. [Secure Storage](#storage)
6. [Common Vulnerabilities](#vulnerabilities)

---

## Content Security Policy (CSP) {#csp}

MV3 enforces a strict CSP by default. Understanding what's blocked and why prevents frustration.

### What MV3 Blocks

| Blocked Pattern | Why | Alternative |
|----------------|-----|-------------|
| `eval()`, `new Function()` | Code injection risk | Rewrite logic without eval |
| Inline `<script>` tags | XSS vector | Use separate .js files |
| `setTimeout('string')` | Hidden eval | Use `setTimeout(function)` |
| Remote scripts (`<script src="https://cdn...">`) | Supply chain attack | Bundle dependencies locally |
| `document.write()` | DOM manipulation risk | Use `createElement` + `appendChild` |

### Custom CSP

You can relax CSP for `connect-src` (API calls), but NOT for `script-src`:

```json
"content_security_policy": {
  "extension_pages": "script-src 'self'; object-src 'self'; connect-src 'self' https://api.example.com https://*.supabase.co"
}
```

### CSP Does NOT Apply to Content Scripts

Content scripts run in web pages, which have their own CSP. Your extension's CSP only governs extension pages (popup, sidepanel, options, etc.).

---

## Input Sanitization {#sanitization}

### Never Trust Page Content

Content scripts read from web pages — pages can contain malicious HTML:

```javascript
// BAD — XSS vulnerability
element.innerHTML = pageElement.textContent;

// GOOD — use textContent for text, createElement for structure
element.textContent = pageElement.textContent;

// GOOD — if you need HTML, sanitize it
function sanitizeHTML(html) {
  const div = document.createElement('div');
  div.textContent = html; // escapes all HTML
  return div.innerHTML;
}
```

### URL Sanitization

```javascript
function isSafeURL(url) {
  try {
    const parsed = new URL(url);
    return ['http:', 'https:'].includes(parsed.protocol);
  } catch {
    return false;
  }
}

// BAD
window.open(userProvidedURL);

// GOOD
if (isSafeURL(userProvidedURL)) {
  window.open(userProvidedURL);
}
```

### Sanitize Before Storage

```javascript
// BAD — storing raw user/page input
await chrome.storage.local.set({ notes: rawInput });

// GOOD — sanitize first
function sanitizeForStorage(input) {
  if (typeof input !== 'string') return '';
  return input.slice(0, 10000); // limit size
}

await chrome.storage.local.set({ notes: sanitizeForStorage(rawInput) });
```

---

## Permission Scoping {#permissions}

### Principle of Least Privilege

```jsonc
// BAD — requests everything upfront
"permissions": ["tabs", "storage", "bookmarks", "history", "cookies"],
"host_permissions": ["<all_urls>"]

// GOOD — minimum needed, optional for extras
"permissions": ["storage", "activeTab"],
"optional_permissions": ["bookmarks"],
"optional_host_permissions": ["https://api.example.com/*"]
```

### activeTab vs. host_permissions

`activeTab` grants temporary access to ONLY the current tab when the user clicks your extension. It's much less scary than `<all_urls>`:

| | `activeTab` | `host_permissions: ["<all_urls>"]` |
|---|---|---|
| Access scope | Current tab only | All tabs |
| When active | After user click | Always |
| Install warning | Minimal | "Read and change all your data on all websites" |
| User trust | High | Low |

Use `activeTab` whenever you only need the current page.

---

## Message Validation {#message-validation}

### Validate All Incoming Messages

```javascript
// Background message handler
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  // Validate message shape
  if (!message || typeof message !== 'object') return;
  if (!message.type || typeof message.type !== 'string') return;

  // Validate sender is from our extension
  if (sender.id !== chrome.runtime.id) return;

  // Validate specific message types
  if (message.type === 'SAVE_DATA') {
    if (!message.data || typeof message.data !== 'object') {
      sendResponse({ error: 'Invalid data' });
      return;
    }
  }

  // Process message...
});
```

### Bridge Message Validation

For MAIN ↔ ISOLATED world communication, the nonce-based bridge (see messaging-patterns.md) already provides authentication. Additional checks:

```javascript
window.addEventListener('message', (event) => {
  // Only accept messages from the same window
  if (event.source !== window) return;

  // Only accept messages with our bridge ID
  if (event.data?.source !== BRIDGE_ID) return;

  // Validate the nonce
  if (event.data.nonce !== trustedNonce) return;

  // Now it's safe to process
});
```

---

## Secure Storage {#storage}

### What to Store and What Not To

| Data Type | Where to Store | Notes |
|-----------|---------------|-------|
| User preferences | `chrome.storage.sync` | Syncs across devices |
| Extension state | `chrome.storage.local` | Persists across sessions |
| Temporary/session data | `chrome.storage.session` | Lost when browser closes |
| API keys | Never in extension code | Use server-side proxy |
| User credentials | Never store raw | Use `chrome.identity` for OAuth |

### Never Hardcode Secrets

```javascript
// BAD — anyone can read your extension's source code
const API_KEY = 'sk-abc123...';

// GOOD — use a server-side proxy
const response = await fetch('https://your-server.com/api/proxy', {
  method: 'POST',
  body: JSON.stringify({ query: userQuery }),
});
```

Extension source code is NOT secret. Users can view it at `chrome-extension://<id>/` or by extracting the .crx file. Never embed API keys, tokens, or passwords.

---

## Common Vulnerabilities {#vulnerabilities}

### 1. Cross-Site Scripting (XSS)

```javascript
// VULNERABLE — inserting page content as HTML
document.getElementById('output').innerHTML = pageData;

// SAFE — use textContent or DOM APIs
document.getElementById('output').textContent = pageData;
```

### 2. Message Spoofing

```javascript
// VULNERABLE — no sender validation
chrome.runtime.onMessage.addListener((msg) => {
  executeCommand(msg.command); // anyone could send this
});

// SAFE — validate sender
chrome.runtime.onMessage.addListener((msg, sender) => {
  if (sender.id !== chrome.runtime.id) return;
  executeCommand(msg.command);
});
```

### 3. Excessive Permissions

Request only what you need. Review permissions regularly and remove unused ones.

### 4. Data Leakage via Web Accessible Resources

Files declared in `web_accessible_resources` can be read by ANY website. Don't put sensitive data in these files.

```jsonc
// BAD — exposes config to all websites
"web_accessible_resources": [{
  "resources": ["config.json"],
  "matches": ["<all_urls>"]
}]

// GOOD — only expose what's needed, limit scope
"web_accessible_resources": [{
  "resources": ["icons/*"],
  "matches": ["https://myapp.com/*"]
}]
```

### 5. Prototype Pollution in Message Handlers

```javascript
// VULNERABLE — spreading untrusted data onto objects
Object.assign(settings, message.data);

// SAFE — explicitly pick known fields
settings.theme = message.data.theme;
settings.fontSize = message.data.fontSize;
```

### Security Checklist

Before publishing, verify:
- [ ] No `eval()`, `new Function()`, or `setTimeout` with strings
- [ ] No `innerHTML` with untrusted content
- [ ] All messages validated (type, shape, sender)
- [ ] No hardcoded API keys or secrets
- [ ] Permissions are minimal (nothing unused)
- [ ] Web accessible resources are scoped to specific domains
- [ ] URL inputs are validated before use
- [ ] Storage inputs are sanitized and size-limited
- [ ] Bridge uses nonce authentication
- [ ] CSP is as strict as possible

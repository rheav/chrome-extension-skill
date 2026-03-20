---
name: chrome-extension
description: >
  Build Chrome extensions from scratch or add features to existing ones using Manifest V3.
  Covers the full lifecycle: scaffolding, content scripts, background service workers, UI surfaces
  (popup, sidepanel, options page, devtools panel, new tab override, content-injected UI),
  Chrome APIs, cross-context messaging, testing, security, and Chrome Web Store publishing.
  Supports React, Vanilla JS, and Web Components.

  Use this skill whenever the user mentions Chrome extensions, browser extensions, content scripts,
  manifest.json, chrome.* APIs, extension popup, sidepanel, service workers for extensions,
  or anything related to building, debugging, or publishing browser extensions.
  Also trigger when the user wants to intercept web requests, inject UI into pages,
  modify page content, or build browser tooling — even if they don't say "extension" explicitly.
---

# Chrome Extension Builder

This skill guides you through building Chrome extensions using **Manifest V3** (MV3), the current and required manifest version for Chrome Web Store submissions.

Chrome extensions are small programs that customize the browser experience. They run in a special sandboxed environment with access to Chrome APIs that normal web pages cannot use — like reading tab URLs, storing data, intercepting network requests, or adding UI panels to the browser.

## How This Skill Is Organized

This file covers the core workflow and architecture. Detailed references are in the `references/` folder — read them as needed, not all upfront:

| Reference | When to Read |
|-----------|-------------|
| `references/project-scaffolding.md` | Starting a new extension or setting up build tooling |
| `references/manifest-v3.md` | Configuring manifest.json, permissions, or content security policy |
| `references/chrome-apis.md` | Using any chrome.* API (storage, tabs, scripting, etc.) |
| `references/messaging-patterns.md` | Communication between content scripts, background, popup, sidepanel |
| `references/ui-surfaces.md` | Building popup, sidepanel, options page, devtools panel, new tab, or injected UI |
| `references/testing.md` | Setting up tests, mocking chrome APIs |
| `references/security.md` | CSP, input sanitization, permission scoping |
| `references/publishing.md` | Packaging and submitting to Chrome Web Store |

## Core Architecture

A Chrome extension has up to four execution contexts that communicate via message passing:

```
┌─────────────────────────────────────────────────────┐
│                    BROWSER                           │
│                                                      │
│  ┌──────────────┐    ┌───────────────────────────┐  │
│  │  Background   │    │     Extension UI           │  │
│  │  Service      │◄──►│  (popup / sidepanel /     │  │
│  │  Worker       │    │   options / devtools /     │  │
│  │              │    │   new tab)                 │  │
│  └──────┬───────┘    └───────────────────────────┘  │
│         │                                            │
│         │  chrome.runtime messaging                  │
│         │                                            │
│  ┌──────▼───────────────────────────────────────┐   │
│  │              WEB PAGE (per tab)               │   │
│  │                                               │   │
│  │  ┌─────────────────┐  ┌──────────────────┐   │   │
│  │  │  ISOLATED World  │  │   MAIN World     │   │   │
│  │  │  Content Script  │◄─►  Content Script  │   │   │
│  │  │                  │  │                  │   │   │
│  │  │  Has chrome.*    │  │  Has page's JS   │   │   │
│  │  │  APIs            │  │  (fetch, DOM)    │   │   │
│  │  └─────────────────┘  └──────────────────┘   │   │
│  └───────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

### The Four Contexts Explained

1. **Background Service Worker** — The extension's "brain." Runs in the background (no UI), handles events, manages state, coordinates between other parts. It is *not* a long-running process — Chrome starts it when needed and stops it when idle (this is a key MV3 change from MV2).

2. **Extension UI Pages** — HTML pages the extension owns: popup (click the icon), sidepanel (persistent side panel), options page (settings), devtools panel (inside DevTools), or new tab override. These are normal web pages with access to chrome.* APIs.

3. **Content Scripts (ISOLATED world)** — JavaScript injected into web pages that runs in an isolated sandbox. Can read/modify the page's DOM but CANNOT access the page's JavaScript variables or functions. CAN use chrome.* APIs (like `chrome.runtime.sendMessage`).

4. **Content Scripts (MAIN world)** — JavaScript injected into the page's actual JS context. CAN access the page's variables, intercept `fetch`/`XMLHttpRequest`, and interact with page scripts. CANNOT use chrome.* APIs. Communicates with ISOLATED world via `window.postMessage`.

### When You Need Each Context

| I want to... | Context to use |
|--------------|---------------|
| React to browser events (tab changes, installs) | Background service worker |
| Store/retrieve persistent data | Background (via chrome.storage) |
| Show a small UI when user clicks extension icon | Popup |
| Show a persistent panel alongside web pages | Sidepanel |
| Provide a settings/configuration page | Options page |
| Add tools inside Chrome DevTools | Devtools panel |
| Replace the new tab page | New tab override |
| Read or modify a web page's HTML | Content script (ISOLATED) |
| Intercept the page's network requests | Content script (MAIN world) |
| Access the page's JavaScript variables | Content script (MAIN world) |
| Inject floating UI into a web page | Content script (creates shadow DOM) |

## Workflow: Building a New Extension

### Step 1: Clarify What the Extension Does

Before writing code, establish:
- **What does the extension do?** (one sentence)
- **Which web pages does it work on?** (all pages, specific domains, or no pages)
- **What UI does it need?** (popup, sidepanel, options, injected UI, none)
- **What Chrome APIs does it need?** (storage, tabs, scripting, etc.)
- **Does it need to read/modify page content?** (content scripts)
- **Does it need to intercept network requests?** (MAIN world content script)

### Step 2: Scaffold the Project

Read `references/project-scaffolding.md` for the full setup guide. The default stack is:

- **Vite** — fast build tool with hot module replacement (HMR)
- **CRXJS** — Vite plugin that understands Chrome extension structure
- **React** (optional) — for complex UIs; use Vanilla JS or Web Components for simple ones

Choose the right level of tooling:

| Extension Complexity | Recommended Setup |
|---------------------|-------------------|
| Simple (popup-only, no build step) | Vanilla JS, no bundler |
| Moderate (1-2 UI surfaces, some APIs) | Vite + CRXJS + Vanilla JS or Web Components |
| Complex (multiple UIs, content scripts, messaging) | Vite + CRXJS + React |

### Step 3: Configure the Manifest

Read `references/manifest-v3.md`. The manifest.json (or manifest.config.js with CRXJS) declares:
- Extension name, version, description
- Permissions needed (principle of least privilege — only request what you use)
- Content scripts and which pages they run on
- Background service worker entry point
- UI page paths (popup, sidepanel, options, etc.)
- Icons

### Step 4: Build the Features

Work through each feature the extension needs. For each, identify which context it belongs to and follow the relevant patterns:

- **Reading/modifying pages** → Content scripts. See `references/messaging-patterns.md` for the bridge pattern between MAIN and ISOLATED worlds.
- **Chrome API usage** → See `references/chrome-apis.md` for common APIs with examples.
- **Extension UI** → See `references/ui-surfaces.md` for each surface type.

### Step 5: Handle Messaging

Extensions almost always need communication between contexts. Read `references/messaging-patterns.md` for:
- Content script ↔ Background messaging
- MAIN world ↔ ISOLATED world bridge pattern
- Background ↔ UI (popup/sidepanel) messaging
- Tab-specific message routing

### Step 6: Test

Read `references/testing.md` for setting up Vitest with Chrome API mocks.

### Step 7: Package and Publish

Read `references/publishing.md` for building, zipping, and submitting to Chrome Web Store.

## Key Principles

1. **Manifest V3 only.** MV2 is deprecated. Always use `"manifest_version": 3`. Background pages are replaced by service workers. `chrome.browserAction` is replaced by `chrome.action`. Remote code execution is not allowed.

2. **Service workers are ephemeral.** The background service worker can be terminated at any time. Never store state in global variables — use `chrome.storage` instead. Design for statelessness.

3. **Principle of least privilege.** Only request the permissions your extension actually uses. Users see permission warnings during install — excessive permissions scare users away.

4. **Content scripts are sandboxed.** ISOLATED world scripts cannot access page JS. If you need page JS access, use a MAIN world script with a bridge pattern to communicate back.

5. **Message passing is the backbone.** Contexts cannot directly call each other's functions. All communication happens through `chrome.runtime.sendMessage`, `chrome.tabs.sendMessage`, or `window.postMessage` (for MAIN ↔ ISOLATED).

6. **Security matters.** Never use `eval()`, `innerHTML` with untrusted content, or load remote scripts. Chrome's Content Security Policy blocks many unsafe patterns by default — work with it, not against it. See `references/security.md`.

7. **Modular by default.** Every distinct concern gets its own file and folder. This is critical — extensions touch many contexts and APIs, so without strong separation the codebase becomes tangled fast. Follow these rules:
   - **One module, one job.** A fetch interceptor and an XHR interceptor are separate files, not one "network.js" monolith. A DOM observer is its own module. A bridge is its own module.
   - **Handlers are individual files.** Each message handler domain (network, DOM, storage, auth, etc.) lives in its own file under `background/handlers/`. The router in `background/index.js` imports and aggregates them.
   - **UI components are individual files.** Each React component, Web Component, or UI panel gets its own file. A `RequestRow`, `FilterBar`, `NetworkPanel`, and `StatusBar` are four separate files — not one giant component.
   - **Shared code goes in `utils/` or `modules/`.** Messaging helpers, storage wrappers, logger, and constants each get their own file. Group related utilities in subdirectories when they grow (e.g., `utils/storage/`, `utils/formatting/`).
   - **Contexts own their entry points.** Each content script world, each UI surface, and the background service worker has a dedicated entry file that imports modules — entry files should be thin orchestrators, not containers of logic.
   - **Hooks and contexts are separate files.** React hooks (`useTabInfo`, `useMessages`, `useStorage`) and context providers (`ThemeContext`, `ToastContext`) each get their own file under `hooks/` and `contexts/` respectively.

   The goal: any developer should be able to find functionality by looking at the file tree. If you need to search inside files to find where something lives, the codebase isn't modular enough.

## Common Patterns

### Pattern: Message Router (Background)

The service worker's `index.js` is a thin entry file — it imports handler modules and wires them into a router. Each handler domain (network, storage, DOM, etc.) lives in its own file under `handlers/`.

```javascript
// background/index.js — thin entry point
import { networkHandlers } from './handlers/network.js';
import { storageHandlers } from './handlers/storage.js';
import { domHandlers } from './handlers/dom.js';

// Aggregate all handler modules into one lookup table
const handlerModules = [networkHandlers, storageHandlers, domHandlers];
const handlers = Object.assign({}, ...handlerModules);

// Router — dispatches by message.type
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (!message?.type || typeof message.type !== 'string') return;

  const handler = handlers[message.type];
  if (!handler) return;

  try {
    const result = handler(message, sender);

    if (result instanceof Promise) {
      result
        .then(sendResponse)
        .catch(err => sendResponse({ error: err.message }));
      return true; // keeps channel open for async
    }

    sendResponse(result);
  } catch (err) {
    sendResponse({ error: err.message });
  }
});

// Tab cleanup — each handler module can export __onTabRemoved
chrome.tabs.onRemoved.addListener((tabId) => {
  handlerModules.forEach(mod => mod.__onTabRemoved?.(tabId));
});
```

```javascript
// background/handlers/network.js — one handler domain per file
const requestCache = new Map();

export const networkHandlers = {
  NETWORK_REQUEST: (message, sender) => {
    const tabId = sender.tab?.id;
    if (!tabId) return;
    const requests = requestCache.get(tabId) || [];
    requests.push(message.data);
    requestCache.set(tabId, requests);
    // Forward to sidepanel
    chrome.runtime.sendMessage({
      type: 'NETWORK_REQUEST_UPDATE',
      data: message.data,
      tabId,
    });
  },

  GET_NETWORK_LOG: (message) => {
    return requestCache.get(message.data.tabId) || [];
  },

  CLEAR_NETWORK_LOG: (message) => {
    requestCache.delete(message.data.tabId);
    return { success: true };
  },

  __onTabRemoved: (tabId) => {
    requestCache.delete(tabId);
  },
};
```

### Pattern: Safe Content Script Communication

```javascript
// content-script.js (ISOLATED world)
// Send data to background
const response = await chrome.runtime.sendMessage({
  type: 'GET_PAGE_DATA',
  data: { url: window.location.href }
});

// Listen for messages FROM background
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === 'HIGHLIGHT_ELEMENT') {
    document.querySelector(message.selector)?.classList.add('highlight');
    sendResponse({ done: true });
  }
});
```

### Pattern: Feature Flags (Compile-Time)

Use Vite's `define` option to create compile-time feature flags that enable dead-code elimination:

```javascript
// vite.config.js
export default defineConfig({
  define: {
    __ENABLE_ANALYTICS__: JSON.stringify(false),
    __DEBUG_MODE__: JSON.stringify(mode === 'development'),
  },
});

// In your code — disabled features are removed entirely from the build
if (__ENABLE_ANALYTICS__) {
  trackEvent('page_view');
}
```

### Pattern: Storage with Reactivity

```javascript
// Read with a default value
const { theme } = await chrome.storage.local.get({ theme: 'light' });

// Write
await chrome.storage.local.set({ theme: 'dark' });

// React to changes (works across all extension contexts)
chrome.storage.onChanged.addListener((changes, area) => {
  if (area === 'local' && changes.theme) {
    applyTheme(changes.theme.newValue);
  }
});
```

## Troubleshooting Quick Reference

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| "Extension context invalidated" | Extension was reloaded while content script was running | Wrap chrome.runtime calls in try/catch; handle gracefully |
| Content script can't access page JS | Running in ISOLATED world (default) | Use MAIN world script + bridge pattern |
| Background script state disappears | Service worker was terminated | Use chrome.storage instead of global variables |
| `chrome.action` is undefined | Missing "action" in manifest.json | Add `"action": {}` to manifest |
| Permission denied for API | Missing permission in manifest | Add the required permission to manifest.json |
| CORS error from extension | Dev server not configured for extension origin | Add `chrome-extension://*` to dev server CORS |
| CSS conflicts on injected UI | Extension styles leak into page (or vice versa) | Use Shadow DOM for injected UI |
| HMR not working | CRXJS version mismatch or Vite config issue | Check CRXJS compatibility; use `@crxjs/vite-plugin@latest` |

## Framework Decision Guide

| Factor | React | Vanilla JS | Web Components |
|--------|-------|-----------|----------------|
| Best for | Complex UIs with state | Simple popups, small scripts | Reusable components, page-injected UI |
| Bundle size | ~40KB gzipped | 0KB | 0KB |
| Learning curve | Moderate | Low | Moderate |
| Shadow DOM support | Needs wrapper | Manual | Built-in |
| HMR in extension | Yes (with CRXJS) | Yes (with Vite) | Yes (with Vite) |
| When to choose | Multiple interactive views, complex state | Single-page popup, minimal interactivity | Injecting UI into web pages, encapsulation needed |

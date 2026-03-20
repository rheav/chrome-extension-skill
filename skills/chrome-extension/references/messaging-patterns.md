# Messaging Patterns

Chrome extensions use message passing to communicate between contexts. There is no shared memory — every interaction is an explicit message.

## Table of Contents
1. [Message Flow Overview](#overview)
2. [Basic Messaging](#basic-messaging)
3. [Message Router Pattern](#message-router)
4. [MAIN ↔ ISOLATED Bridge Pattern](#bridge-pattern)
5. [Long-Lived Connections (Ports)](#ports)
6. [Tab-Specific Messaging](#tab-messaging)
7. [Message Type Constants](#message-types)
8. [Error Handling](#error-handling)

---

## Message Flow Overview {#overview}

```
MAIN World ──window.postMessage──► ISOLATED World ──chrome.runtime──► Background
                                                                        │
                                    Popup / Sidepanel ◄──chrome.runtime─┘
```

| From → To | Method |
|-----------|--------|
| Content (ISOLATED) → Background | `chrome.runtime.sendMessage()` |
| Background → Content (ISOLATED) | `chrome.tabs.sendMessage(tabId, msg)` |
| Popup/Sidepanel → Background | `chrome.runtime.sendMessage()` |
| Background → Popup/Sidepanel | `chrome.runtime.sendMessage()` (they listen) |
| MAIN World → ISOLATED World | `window.postMessage()` (bridge pattern) |
| ISOLATED World → MAIN World | `window.postMessage()` (bridge pattern) |
| Extension → Extension (any context) | `chrome.runtime.sendMessage()` |

---

## Basic Messaging {#basic-messaging}

### Sending a Message

```javascript
// From any extension context to the background service worker:
const response = await chrome.runtime.sendMessage({
  type: 'GET_SETTINGS',
  data: { key: 'theme' },
});
console.log(response); // { value: 'dark' }
```

### Receiving and Responding

```javascript
// In the background service worker:
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === 'GET_SETTINGS') {
    // Synchronous response
    const settings = { value: 'dark' };
    sendResponse(settings);
  }

  if (message.type === 'FETCH_DATA') {
    // Async response — MUST return true to keep channel open
    fetchData(message.data.url).then(data => {
      sendResponse({ data });
    });
    return true; // <-- This is critical for async responses
  }
});
```

The `return true` is the most common source of bugs. If you forget it, `sendResponse` becomes invalid before your async operation completes and the sender gets `undefined`.

### Sender Information

The `sender` parameter tells you who sent the message:

```javascript
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  sender.tab;        // Tab object if from content script (undefined if from popup/sidepanel)
  sender.tab?.id;    // Tab ID
  sender.tab?.url;   // Tab URL
  sender.id;         // Extension ID
  sender.origin;     // Origin of the sender
  sender.frameId;    // Frame ID (0 = main frame)
});
```

---

## Message Router Pattern {#message-router}

For extensions with many message types, use a router instead of a giant if/else chain:

```javascript
// background/handlers/settings.js
export const settingsHandlers = {
  GET_SETTINGS: async (message) => {
    const data = await chrome.storage.local.get(message.data.key);
    return data;
  },

  SET_SETTINGS: async (message) => {
    await chrome.storage.local.set({ [message.data.key]: message.data.value });
    return { success: true };
  },
};

// background/handlers/tabs.js
export const tabHandlers = {
  GET_TAB_INFO: (message, sender) => {
    return {
      tabId: sender.tab?.id,
      url: sender.tab?.url,
    };
  },
};
```

```javascript
// background/index.js
import { settingsHandlers } from './handlers/settings.js';
import { tabHandlers } from './handlers/tabs.js';

// Merge all handlers into one lookup table
const handlers = {
  ...settingsHandlers,
  ...tabHandlers,
};

chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  // Validate message shape
  if (!message?.type || typeof message.type !== 'string') return;

  const handler = handlers[message.type];
  if (!handler) return;

  try {
    const result = handler(message, sender);

    if (result instanceof Promise) {
      result
        .then(sendResponse)
        .catch(err => sendResponse({ error: err.message }));
      return true; // async — keep channel open
    }

    sendResponse(result);
  } catch (err) {
    sendResponse({ error: err.message });
  }
});
```

### Adding Tab Cleanup

Handlers can export a cleanup function that runs when a tab is closed:

```javascript
// background/handlers/cache.js
const tabCache = new Map();

export const cacheHandlers = {
  CACHE_DATA: (message, sender) => {
    const tabId = sender.tab?.id;
    if (!tabId) return { error: 'No tab ID' };

    tabCache.set(tabId, message.data);
    return { success: true };
  },

  GET_CACHED: (message) => {
    return tabCache.get(message.data.tabId) || null;
  },

  // Special key — called when a tab is closed
  __onTabRemoved: (tabId) => {
    tabCache.delete(tabId);
  },
};
```

```javascript
// background/index.js — add tab cleanup
const onTabRemovedHooks = Object.values(handlers)
  .map(h => h.__onTabRemoved)
  .filter(Boolean);

chrome.tabs.onRemoved.addListener((tabId) => {
  onTabRemovedHooks.forEach(hook => hook(tabId));
});
```

---

## MAIN ↔ ISOLATED Bridge Pattern {#bridge-pattern}

Content scripts in MAIN world cannot use chrome.* APIs. Content scripts in ISOLATED world cannot access page JavaScript. The bridge pattern connects them via `window.postMessage`.

### Why a Bridge?

```
Page's JavaScript ←→ MAIN World Script ←→ ISOLATED World Script ←→ Background
     (variables,         (can see              (can use              (chrome
      fetch, XHR)        page JS)              chrome.* APIs)        APIs)
```

Without a bridge, MAIN world scripts have no way to send data to the background.

### Secure Bridge Implementation

The bridge uses a random nonce (one-time code) to prevent other scripts on the page from impersonating extension messages:

```javascript
// content/modules/bridge.js

const BRIDGE_ID = 'my-extension-bridge';

// ---- MAIN WORLD SIDE ----

export function initBridgeSender() {
  const nonce = crypto.randomUUID();
  let connected = false;

  // Send handshake to ISOLATED world
  window.postMessage({
    source: BRIDGE_ID,
    direction: 'to-isolated',
    type: '__HANDSHAKE__',
    nonce,
  }, '*');

  // Listen for ACK
  window.addEventListener('message', (event) => {
    if (event.source !== window) return;
    if (event.data?.source !== BRIDGE_ID) return;
    if (event.data?.direction !== 'to-main') return;

    if (event.data.type === '__HANDSHAKE_ACK__' && event.data.nonce === nonce) {
      connected = true;
    }
  });

  return {
    send(type, data) {
      if (!connected) {
        console.warn('Bridge not connected yet');
        return;
      }
      window.postMessage({
        source: BRIDGE_ID,
        direction: 'to-isolated',
        nonce,
        type,
        data,
      }, '*');
    },
  };
}

// ---- ISOLATED WORLD SIDE ----

export function initBridgeReceiver(onMessage) {
  let trustedNonce = null;

  window.addEventListener('message', (event) => {
    if (event.source !== window) return;
    if (event.data?.source !== BRIDGE_ID) return;
    if (event.data?.direction !== 'to-isolated') return;

    // Capture nonce from handshake
    if (event.data.type === '__HANDSHAKE__') {
      trustedNonce = event.data.nonce;
      // Send ACK back to MAIN world
      window.postMessage({
        source: BRIDGE_ID,
        direction: 'to-main',
        type: '__HANDSHAKE_ACK__',
        nonce: trustedNonce,
      }, '*');
      return;
    }

    // Validate nonce on all subsequent messages
    if (event.data.nonce !== trustedNonce) return;

    // Forward to callback
    onMessage(event.data.type, event.data.data);
  });
}
```

### Using the Bridge

```javascript
// content/main-world.js (MAIN world)
import { initBridgeSender } from './modules/bridge.js';

const bridge = initBridgeSender();

// Intercept fetch and send data through bridge
const originalFetch = window.fetch;
window.fetch = async (...args) => {
  const response = await originalFetch(...args);
  bridge.send('NETWORK_REQUEST', {
    url: args[0],
    status: response.status,
  });
  return response;
};
```

```javascript
// content/isolated-world.js (ISOLATED world)
import { initBridgeReceiver } from './modules/bridge.js';

initBridgeReceiver((type, data) => {
  // Forward to background via chrome.runtime
  chrome.runtime.sendMessage({ type, data });
});
```

---

## Long-Lived Connections (Ports) {#ports}

For ongoing communication (streaming data, persistent connections), use ports instead of one-shot messages:

```javascript
// Content script — open a port
const port = chrome.runtime.connect({ name: 'data-stream' });

// Send messages through the port
port.postMessage({ type: 'SUBSCRIBE', channel: 'updates' });

// Receive messages
port.onMessage.addListener((msg) => {
  console.log('Received:', msg);
});

// Handle disconnection
port.onDisconnect.addListener(() => {
  console.log('Port disconnected');
});
```

```javascript
// Background — accept port connections
chrome.runtime.onConnect.addListener((port) => {
  if (port.name !== 'data-stream') return;

  port.onMessage.addListener((msg) => {
    if (msg.type === 'SUBSCRIBE') {
      // Send updates through the port
      const interval = setInterval(() => {
        port.postMessage({ type: 'UPDATE', data: getLatestData() });
      }, 1000);

      port.onDisconnect.addListener(() => {
        clearInterval(interval);
      });
    }
  });
});
```

### When to Use Ports vs. Messages

| Use Case | Method |
|----------|--------|
| Request/response (ask and get answer) | `sendMessage` |
| Streaming data | Ports |
| Real-time updates | Ports |
| Simple notifications (fire and forget) | `sendMessage` |
| Heavy bidirectional communication | Ports |

---

## Tab-Specific Messaging {#tab-messaging}

### Sending to a Specific Tab's Content Script

```javascript
// From background to a specific tab
const response = await chrome.tabs.sendMessage(tabId, {
  type: 'HIGHLIGHT_ELEMENT',
  data: { selector: '.target' },
});
```

### Broadcasting to All Tabs

```javascript
// From background — send to all tabs
const tabs = await chrome.tabs.query({});
for (const tab of tabs) {
  try {
    await chrome.tabs.sendMessage(tab.id, {
      type: 'SETTINGS_CHANGED',
      data: newSettings,
    });
  } catch (err) {
    // Tab might not have a content script — that's OK
  }
}
```

### Forwarding Between Contexts

A common pattern: background receives data from a content script and forwards it to the sidepanel/popup:

```javascript
// Background service worker
chrome.runtime.onMessage.addListener((message, sender) => {
  if (message.type === 'PAGE_DATA') {
    // Add the tab ID so the UI knows which tab it came from
    chrome.runtime.sendMessage({
      ...message,
      tabId: sender.tab?.id,
    });
    // Note: this broadcast goes to popup/sidepanel/options
    // (not back to content scripts — those use chrome.tabs.sendMessage)
  }
});
```

---

## Message Type Constants {#message-types}

Centralize message types to avoid typos:

```javascript
// utils/messaging.js
export const MSG = {
  // Storage
  GET_SETTINGS: 'GET_SETTINGS',
  SET_SETTINGS: 'SET_SETTINGS',

  // Network
  NETWORK_REQUEST: 'NETWORK_REQUEST',
  GET_NETWORK_LOG: 'GET_NETWORK_LOG',
  CLEAR_NETWORK_LOG: 'CLEAR_NETWORK_LOG',

  // DOM
  DOM_MUTATION: 'DOM_MUTATION',
  GET_DOM_TREE: 'GET_DOM_TREE',
};

// Helper function for sending messages
export async function sendMessage(type, data = {}) {
  try {
    return await chrome.runtime.sendMessage({ type, data });
  } catch (err) {
    if (err.message?.includes('Extension context invalidated')) {
      return null; // Extension was reloaded — not an error
    }
    console.error(`Message failed [${type}]:`, err);
    return null;
  }
}

// Helper for sending to a tab
export async function sendTabMessage(tabId, type, data = {}) {
  try {
    return await chrome.tabs.sendMessage(tabId, { type, data });
  } catch (err) {
    return null;
  }
}
```

---

## Error Handling {#error-handling}

### Common Messaging Errors

| Error | Cause | Fix |
|-------|-------|-----|
| "Could not establish connection. Receiving end does not exist." | No listener registered in the target context | Ensure the target has `chrome.runtime.onMessage.addListener` |
| "Extension context invalidated" | Extension was reloaded/updated while message was in flight | Wrap in try/catch; return null gracefully |
| Response is `undefined` | Handler didn't call `sendResponse`, or forgot `return true` for async | Always call `sendResponse`; return `true` for async handlers |
| "The message port closed before a response was received" | Handler returned without calling `sendResponse` | Ensure every handler path calls `sendResponse` |

### Defensive Messaging Wrapper

```javascript
export async function safeSendMessage(type, data) {
  try {
    const response = await chrome.runtime.sendMessage({ type, data });
    if (chrome.runtime.lastError) {
      console.warn('Runtime error:', chrome.runtime.lastError.message);
      return null;
    }
    return response;
  } catch (err) {
    // Extension context invalidated, receiving end doesn't exist, etc.
    return null;
  }
}
```

# Testing Chrome Extensions

## Table of Contents
1. [Test Setup with Vitest](#setup)
2. [Chrome API Mocks](#mocks)
3. [Testing Background Handlers](#background-tests)
4. [Testing React Components](#component-tests)
5. [Testing Content Scripts](#content-tests)
6. [Testing Storage Logic](#storage-tests)
7. [Integration Testing Tips](#integration)

---

## Test Setup with Vitest {#setup}

### Install Dependencies

```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom
```

### Configure Vitest

```javascript
// vitest.config.js (or in vite.config.js)
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,          // no need to import describe/it/expect
    environment: 'jsdom',   // simulate browser DOM
    setupFiles: ['tests/setup.js'],
  },
});
```

---

## Chrome API Mocks {#mocks}

Chrome APIs don't exist in the test environment. Create comprehensive mocks in the setup file:

```javascript
// tests/setup.js
const mockStorage = {};

globalThis.chrome = {
  runtime: {
    id: 'test-extension-id',
    lastError: null,
    getURL: (path) => `chrome-extension://test-extension-id/${path}`,

    sendMessage: vi.fn((message) => Promise.resolve(undefined)),

    onMessage: {
      addListener: vi.fn(),
      removeListener: vi.fn(),
      hasListener: vi.fn(() => false),
    },

    onInstalled: {
      addListener: vi.fn(),
    },

    onConnect: {
      addListener: vi.fn(),
    },
  },

  storage: {
    local: {
      get: vi.fn((keys) => {
        if (keys === null) return Promise.resolve({ ...mockStorage });
        if (typeof keys === 'string') {
          return Promise.resolve({ [keys]: mockStorage[keys] });
        }
        // keys is an object with defaults
        const result = {};
        for (const [key, defaultVal] of Object.entries(keys)) {
          result[key] = key in mockStorage ? mockStorage[key] : defaultVal;
        }
        return Promise.resolve(result);
      }),

      set: vi.fn((items) => {
        Object.assign(mockStorage, items);
        return Promise.resolve();
      }),

      remove: vi.fn((keys) => {
        const keyList = Array.isArray(keys) ? keys : [keys];
        keyList.forEach(k => delete mockStorage[k]);
        return Promise.resolve();
      }),

      clear: vi.fn(() => {
        Object.keys(mockStorage).forEach(k => delete mockStorage[k]);
        return Promise.resolve();
      }),

      getBytesInUse: vi.fn(() => Promise.resolve(0)),
    },

    sync: {
      get: vi.fn((keys) => Promise.resolve(typeof keys === 'object' ? { ...keys } : {})),
      set: vi.fn(() => Promise.resolve()),
      remove: vi.fn(() => Promise.resolve()),
    },

    session: {
      get: vi.fn(() => Promise.resolve({})),
      set: vi.fn(() => Promise.resolve()),
    },

    onChanged: {
      addListener: vi.fn(),
      removeListener: vi.fn(),
    },
  },

  tabs: {
    query: vi.fn(() => Promise.resolve([
      { id: 1, url: 'https://example.com', title: 'Example', active: true },
    ])),

    create: vi.fn((options) => Promise.resolve({ id: 2, ...options })),
    update: vi.fn(() => Promise.resolve()),
    remove: vi.fn(() => Promise.resolve()),
    reload: vi.fn(() => Promise.resolve()),
    sendMessage: vi.fn(() => Promise.resolve()),

    onActivated: {
      addListener: vi.fn(),
      removeListener: vi.fn(),
    },
    onUpdated: {
      addListener: vi.fn(),
      removeListener: vi.fn(),
    },
    onRemoved: {
      addListener: vi.fn(),
      removeListener: vi.fn(),
    },
  },

  action: {
    setBadgeText: vi.fn(() => Promise.resolve()),
    setBadgeBackgroundColor: vi.fn(() => Promise.resolve()),
    setIcon: vi.fn(() => Promise.resolve()),
    setTitle: vi.fn(() => Promise.resolve()),
    onClicked: {
      addListener: vi.fn(),
    },
  },

  sidePanel: {
    open: vi.fn(() => Promise.resolve()),
    setOptions: vi.fn(() => Promise.resolve()),
    setPanelBehavior: vi.fn(() => Promise.resolve()),
  },

  scripting: {
    executeScript: vi.fn(() => Promise.resolve([{ result: undefined }])),
    insertCSS: vi.fn(() => Promise.resolve()),
    removeCSS: vi.fn(() => Promise.resolve()),
  },

  contextMenus: {
    create: vi.fn(),
    remove: vi.fn(),
    removeAll: vi.fn(() => Promise.resolve()),
    onClicked: {
      addListener: vi.fn(),
    },
  },

  notifications: {
    create: vi.fn(() => Promise.resolve('notification-id')),
    clear: vi.fn(() => Promise.resolve()),
    onClicked: {
      addListener: vi.fn(),
    },
  },

  alarms: {
    create: vi.fn(() => Promise.resolve()),
    get: vi.fn(() => Promise.resolve(null)),
    clear: vi.fn(() => Promise.resolve()),
    clearAll: vi.fn(() => Promise.resolve()),
    onAlarm: {
      addListener: vi.fn(),
    },
  },

  i18n: {
    getMessage: vi.fn((key) => key),
    getUILanguage: vi.fn(() => 'en'),
  },
};
```

### Resetting Mocks Between Tests

```javascript
// tests/setup.js (add at the bottom)
afterEach(() => {
  // Clear all mock call history
  vi.clearAllMocks();

  // Reset mock storage
  Object.keys(mockStorage).forEach(k => delete mockStorage[k]);
});
```

---

## Testing Background Handlers {#background-tests}

```javascript
// tests/background/handlers.test.js
import { describe, it, expect, vi, beforeEach } from 'vitest';

// Import your handlers
import { settingsHandlers } from '../../src/background/handlers/settings.js';

describe('Settings Handlers', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it('GET_SETTINGS returns stored value', async () => {
    // Arrange — pre-populate storage
    await chrome.storage.local.set({ theme: 'dark' });

    // Act
    const result = await settingsHandlers.GET_SETTINGS({
      data: { key: 'theme' },
    });

    // Assert
    expect(result).toEqual({ theme: 'dark' });
  });

  it('SET_SETTINGS saves to storage', async () => {
    // Act
    const result = await settingsHandlers.SET_SETTINGS({
      data: { key: 'theme', value: 'dark' },
    });

    // Assert
    expect(result).toEqual({ success: true });
    expect(chrome.storage.local.set).toHaveBeenCalledWith({ theme: 'dark' });
  });
});
```

### Testing the Message Router

```javascript
// tests/background/router.test.js
describe('Message Router', () => {
  let listener;

  beforeEach(() => {
    // Capture the listener registered by the router
    // (import the background module to trigger registration)
    listener = chrome.runtime.onMessage.addListener.mock.calls[0]?.[0];
  });

  it('dispatches to correct handler', () => {
    const sendResponse = vi.fn();
    const sender = { tab: { id: 1 } };

    listener({ type: 'GET_SETTINGS', data: { key: 'theme' } }, sender, sendResponse);

    // For async handlers, check that true was returned
    // and sendResponse was eventually called
  });

  it('ignores messages without type', () => {
    const sendResponse = vi.fn();
    const result = listener({ data: 'no type' }, {}, sendResponse);

    expect(result).toBeUndefined();
    expect(sendResponse).not.toHaveBeenCalled();
  });

  it('returns error for handler exceptions', () => {
    const sendResponse = vi.fn();
    // Trigger a handler that throws
    listener({ type: 'BROKEN_HANDLER' }, {}, sendResponse);

    expect(sendResponse).toHaveBeenCalledWith(
      expect.objectContaining({ error: expect.any(String) })
    );
  });
});
```

---

## Testing React Components {#component-tests}

```javascript
// tests/components/Popup.test.jsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import App from '../../src/popup/App.jsx';

describe('Popup App', () => {
  it('displays current tab title', async () => {
    chrome.tabs.query.mockResolvedValue([
      { id: 1, url: 'https://example.com', title: 'Example Page' },
    ]);

    render(<App />);

    await waitFor(() => {
      expect(screen.getByText(/Example Page/)).toBeDefined();
    });
  });

  it('toggles enabled state', async () => {
    chrome.storage.local.get.mockResolvedValue({ enabled: true });

    render(<App />);

    const button = await screen.findByRole('button', { name: /disable/i });
    fireEvent.click(button);

    expect(chrome.storage.local.set).toHaveBeenCalledWith({ enabled: false });
  });
});
```

---

## Testing Content Scripts {#content-tests}

Content scripts interact with the DOM, so use jsdom:

```javascript
// tests/content/dom-observer.test.js
import { describe, it, expect, vi } from 'vitest';
import { createDOMObserver } from '../../src/content/modules/dom-observer.js';

describe('DOM Observer', () => {
  it('calls onAdded when elements are added', async () => {
    const onAdded = vi.fn();
    const observer = createDOMObserver({ onAdded });

    observer.start();

    // Add an element to the DOM
    const div = document.createElement('div');
    div.className = 'test-element';
    document.body.appendChild(div);

    // MutationObserver is async — wait for callback
    await new Promise(resolve => setTimeout(resolve, 0));

    expect(onAdded).toHaveBeenCalled();

    observer.stop();
    document.body.removeChild(div);
  });
});
```

---

## Testing Storage Logic {#storage-tests}

```javascript
// tests/utils/storage.test.js
import { getStorage, setStorage, watchStorage } from '../../src/utils/storage.js';

describe('Storage Utils', () => {
  it('getStorage returns default when key missing', async () => {
    const result = await getStorage('missing-key', 'default-value');
    expect(result).toBe('default-value');
  });

  it('setStorage calls chrome.storage.local.set', async () => {
    await setStorage('key', 'value');
    expect(chrome.storage.local.set).toHaveBeenCalledWith({ key: 'value' });
  });

  it('watchStorage subscribes to changes', () => {
    const callback = vi.fn();
    watchStorage('theme', callback);

    expect(chrome.storage.onChanged.addListener).toHaveBeenCalled();
  });
});
```

---

## Integration Testing Tips {#integration}

### Testing Message Flow End-to-End

For testing that messages flow correctly between components:

```javascript
// tests/integration/message-flow.test.js
describe('Content → Background → Sidepanel flow', () => {
  it('network request flows through pipeline', async () => {
    // 1. Simulate content script sending a message
    const message = { type: 'NETWORK_REQUEST', data: { url: 'https://api.test.com' } };
    const sender = { tab: { id: 42 } };

    // 2. Call the background handler directly
    const handler = networkHandlers.NETWORK_REQUEST;
    const result = handler(message, sender);

    // 3. Verify it forwarded to sidepanel
    expect(chrome.runtime.sendMessage).toHaveBeenCalledWith(
      expect.objectContaining({
        type: 'NETWORK_REQUEST_UPDATE',
        tabId: 42,
      })
    );
  });
});
```

### Manual Testing Checklist

Some things can only be tested manually:

- [ ] Extension installs without errors
- [ ] Popup opens and displays correctly
- [ ] Side panel opens and tracks tabs
- [ ] Content scripts inject on target pages
- [ ] Messages flow between contexts
- [ ] Extension survives service worker restart
- [ ] Extension works after Chrome restart
- [ ] All UI surfaces render in both light and dark mode
- [ ] No console errors in any context
- [ ] Extension works in incognito mode (if applicable)

### Running Tests

```bash
# Single run
npm test

# Watch mode (re-runs on file changes)
npm run test:watch

# With coverage
npx vitest run --coverage
```

# Extension UI Surfaces

Chrome extensions can display UI in several places. Each surface has different characteristics and is suited for different purposes.

## Table of Contents
1. [Surface Comparison](#comparison)
2. [Popup](#popup)
3. [Side Panel](#side-panel)
4. [Options Page](#options-page)
5. [DevTools Panel](#devtools-panel)
6. [New Tab Override](#new-tab)
7. [Content Script UI Injection](#content-ui)

---

## Surface Comparison {#comparison}

| Surface | Persistent? | Size | Access to chrome.* | Best For |
|---------|------------|------|-------------------|----------|
| **Popup** | No (closes on blur) | Small (~400x600px) | Yes | Quick actions, status display |
| **Side Panel** | Yes (stays open) | Medium (sidebar width) | Yes | Dashboards, ongoing tools |
| **Options Page** | Yes (full tab) | Full page | Yes | Settings, configuration |
| **DevTools Panel** | Yes (while DevTools open) | Full DevTools panel | Limited | Developer tools, inspection |
| **New Tab** | Yes (full tab) | Full page | Yes | Dashboard, start page |
| **Content UI** | Yes (while page is open) | Custom (overlay/widget) | No (ISOLATED) / Partial | In-page tools, annotations, overlays |

---

## Popup {#popup}

The popup appears when the user clicks the extension's toolbar icon. It closes as soon as the user clicks away.

### Manifest

```json
"action": {
  "default_popup": "src/popup/index.html",
  "default_icon": {
    "16": "public/icons/icon-16.png",
    "128": "public/icons/icon-128.png"
  },
  "default_title": "Click to open"
}
```

### HTML Template

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <style>
    /* Set a fixed size — popups don't auto-size well */
    body {
      width: 350px;
      min-height: 200px;
      margin: 0;
      padding: 16px;
      font-family: system-ui, sans-serif;
    }
  </style>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="./main.jsx"></script>
</body>
</html>
```

### React Popup Example

```jsx
// popup/App.jsx
import { useState, useEffect } from 'react';

export default function App() {
  const [tab, setTab] = useState(null);
  const [enabled, setEnabled] = useState(true);

  useEffect(() => {
    // Get current tab info
    chrome.tabs.query({ active: true, currentWindow: true }).then(([tab]) => {
      setTab(tab);
    });

    // Load saved state
    chrome.storage.local.get({ enabled: true }).then(({ enabled }) => {
      setEnabled(enabled);
    });
  }, []);

  const toggleEnabled = async () => {
    const newValue = !enabled;
    setEnabled(newValue);
    await chrome.storage.local.set({ enabled: newValue });
  };

  return (
    <div>
      <h2>My Extension</h2>
      {tab && <p>Current page: {tab.title}</p>}
      <button onClick={toggleEnabled}>
        {enabled ? 'Disable' : 'Enable'}
      </button>
    </div>
  );
}
```

### Vanilla JS Popup Example

```javascript
// popup/popup.js
document.addEventListener('DOMContentLoaded', async () => {
  const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
  document.getElementById('page-title').textContent = tab.title;

  const toggleBtn = document.getElementById('toggle');
  const { enabled = true } = await chrome.storage.local.get('enabled');

  toggleBtn.textContent = enabled ? 'Disable' : 'Enable';
  toggleBtn.addEventListener('click', async () => {
    const newValue = !enabled;
    await chrome.storage.local.set({ enabled: newValue });
    toggleBtn.textContent = newValue ? 'Disable' : 'Enable';
  });
});
```

### Popup Tips

- **Set explicit dimensions** in CSS. Without them, the popup may appear tiny or overflow.
- **Load fast.** Users expect instant feedback. Avoid heavy initialization.
- **Don't rely on persistence.** The popup is destroyed when closed. Save state to `chrome.storage`.
- **No `alert()`/`confirm()`/`prompt()`.** These don't work in popups. Use custom UI instead.

---

## Side Panel {#side-panel}

The side panel (Chrome 114+) provides a persistent sidebar alongside web pages. Unlike popups, it stays open as the user navigates.

### Manifest

```json
"side_panel": {
  "default_path": "src/sidepanel/index.html"
}
```

**Permission:** `sidePanel`

### Opening the Side Panel

Users can open it from the extension's context menu, or you can open it programmatically:

```javascript
// Open on action click (instead of popup)
chrome.sidePanel.setPanelBehavior({ openPanelOnActionClick: true });

// Or open programmatically (requires user gesture context)
chrome.sidePanel.open({ tabId: tab.id });
```

If using `openPanelOnActionClick: true`, remove `default_popup` from the manifest — you can't have both.

### Dynamic Content Per Tab

Change the sidepanel content based on which tab is active:

```javascript
// In background service worker
chrome.tabs.onActivated.addListener(async ({ tabId }) => {
  const tab = await chrome.tabs.get(tabId);

  if (tab.url?.includes('github.com')) {
    await chrome.sidePanel.setOptions({
      tabId,
      path: 'src/sidepanel/github.html',
    });
  } else {
    await chrome.sidePanel.setOptions({
      tabId,
      path: 'src/sidepanel/default.html',
    });
  }
});
```

### React Sidepanel with Tab Tracking

```jsx
// sidepanel/App.jsx
import { useState, useEffect } from 'react';

function useTabInfo() {
  const [tabInfo, setTabInfo] = useState({ url: '', title: '', tabId: null });

  useEffect(() => {
    const updateTab = async () => {
      const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
      if (tab) {
        setTabInfo({ url: tab.url, title: tab.title, tabId: tab.id });
      }
    };

    updateTab();
    chrome.tabs.onActivated.addListener(updateTab);
    chrome.tabs.onUpdated.addListener((_, changeInfo) => {
      if (changeInfo.status === 'complete') updateTab();
    });

    return () => {
      chrome.tabs.onActivated.removeListener(updateTab);
      chrome.tabs.onUpdated.removeListener(updateTab);
    };
  }, []);

  return tabInfo;
}

export default function App() {
  const { url, title, tabId } = useTabInfo();

  return (
    <div>
      <h2>Side Panel</h2>
      <p>Viewing: {title}</p>
      <p>URL: {url}</p>
    </div>
  );
}
```

### Sidepanel Tips

- **Designed for persistence.** Unlike popups, sidepanels survive navigation. Use this for dashboards, logs, tools.
- **Width is fixed by the browser.** You cannot control the sidebar width — design for ~400px.
- **Receives messages like any extension page.** Use `chrome.runtime.onMessage` to receive updates from content scripts via the background.

---

## Options Page {#options-page}

A settings page for the extension, accessible from `chrome://extensions` or the extension's context menu.

### Manifest

```json
"options_ui": {
  "page": "src/options/index.html",
  "open_in_tab": true
}
```

- `open_in_tab: true` — Opens as a full tab (recommended for complex settings)
- `open_in_tab: false` — Opens embedded in the chrome://extensions page (limited space)

### React Options Example

```jsx
// options/App.jsx
import { useState, useEffect } from 'react';

const DEFAULT_SETTINGS = {
  theme: 'system',
  notifications: true,
  blockedSites: [],
  refreshInterval: 30,
};

export default function App() {
  const [settings, setSettings] = useState(DEFAULT_SETTINGS);
  const [saved, setSaved] = useState(false);

  useEffect(() => {
    chrome.storage.sync.get(DEFAULT_SETTINGS).then(setSettings);
  }, []);

  const updateSetting = (key, value) => {
    setSettings(prev => ({ ...prev, [key]: value }));
    setSaved(false);
  };

  const save = async () => {
    await chrome.storage.sync.set(settings);
    setSaved(true);
    setTimeout(() => setSaved(false), 2000);
  };

  return (
    <div style={{ maxWidth: 600, margin: '40px auto', padding: 20 }}>
      <h1>Extension Settings</h1>

      <label>
        Theme:
        <select value={settings.theme} onChange={e => updateSetting('theme', e.target.value)}>
          <option value="system">System</option>
          <option value="light">Light</option>
          <option value="dark">Dark</option>
        </select>
      </label>

      <label>
        <input
          type="checkbox"
          checked={settings.notifications}
          onChange={e => updateSetting('notifications', e.target.checked)}
        />
        Enable notifications
      </label>

      <button onClick={save}>Save Settings</button>
      {saved && <span>Saved!</span>}
    </div>
  );
}
```

### Options Tips

- **Use `chrome.storage.sync`** for settings — they sync across the user's devices.
- **Provide defaults.** Always pass default values to `chrome.storage.get()`.
- **Show save confirmation.** Users expect feedback when settings are saved.

---

## DevTools Panel {#devtools-panel}

Add a custom panel inside Chrome DevTools (like the Elements or Network panels).

### Manifest

```json
"devtools_page": "src/devtools/index.html"
```

### DevTools Entry Point

The devtools page creates panels but has no visible UI itself:

```html
<!-- src/devtools/index.html -->
<!DOCTYPE html>
<html>
<body>
  <script src="./devtools.js"></script>
</body>
</html>
```

```javascript
// src/devtools/devtools.js
chrome.devtools.panels.create(
  'My Panel',                      // Panel title in DevTools tab bar
  'icons/icon-16.png',             // Icon
  'src/devtools/panel.html',       // Panel page
  (panel) => {
    // Panel created — optionally track shown/hidden state
    panel.onShown.addListener((panelWindow) => {
      // Panel is visible — panelWindow is the panel's Window object
    });
    panel.onHidden.addListener(() => {
      // Panel is hidden
    });
  }
);
```

### DevTools Panel Page

```html
<!-- src/devtools/panel.html -->
<!DOCTYPE html>
<html>
<head>
  <style>
    body { font-family: monospace; font-size: 12px; }
  </style>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="./panel.jsx"></script>
</body>
</html>
```

### DevTools API Access

DevTools panels have access to special APIs:

```javascript
// Evaluate JS in the inspected page's context
chrome.devtools.inspectedWindow.eval(
  'document.querySelectorAll("a").length',
  (result, error) => {
    if (!error) console.log(`Page has ${result} links`);
  }
);

// Get the inspected tab ID
const tabId = chrome.devtools.inspectedWindow.tabId;

// Access network events
chrome.devtools.network.onRequestFinished.addListener((request) => {
  console.log(request.request.url, request.response.status);
});

// Create a sidebar in the Elements panel
chrome.devtools.panels.elements.createSidebarPane('My Sidebar', (sidebar) => {
  sidebar.setPage('src/devtools/sidebar.html');
});
```

### DevTools Tips

- **DevTools panels cannot use most chrome.* APIs directly.** Communicate with the background service worker via messaging.
- **Style to match DevTools.** Use monospace fonts, dark backgrounds, compact spacing.
- **Use `chrome.devtools.inspectedWindow.eval()` sparingly.** It runs code in the page context.

---

## New Tab Override {#new-tab}

Replace Chrome's default new tab page with your own.

### Manifest

```json
"chrome_url_overrides": {
  "newtab": "src/newtab/index.html"
}
```

### Example

```html
<!-- src/newtab/index.html -->
<!DOCTYPE html>
<html>
<head>
  <title>New Tab</title>
  <style>
    body {
      margin: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      font-family: system-ui;
      background: #1a1a1a;
      color: #fff;
    }
  </style>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="./main.jsx"></script>
</body>
</html>
```

### New Tab Tips

- **Full chrome.* API access.** This is an extension page, so all APIs are available.
- **Load fast.** Users open new tabs constantly — a slow new tab page is extremely annoying.
- **Only one extension can override the new tab.** If multiple try, Chrome asks the user to choose.
- **You can also override:** `bookmarks` and `history` pages (same manifest field).

---

## Content Script UI Injection {#content-ui}

Inject floating UI elements (tooltips, panels, overlays) directly into web pages.

### Shadow DOM (Recommended)

Use Shadow DOM to prevent style conflicts between your UI and the host page:

```javascript
// content/modules/inject-ui.js
export function injectUI(htmlContent, styles) {
  // Create a container
  const container = document.createElement('div');
  container.id = 'my-extension-root';

  // Attach shadow DOM for style isolation
  const shadow = container.attachShadow({ mode: 'closed' });

  // Add styles inside the shadow
  const styleEl = document.createElement('style');
  styleEl.textContent = styles;
  shadow.appendChild(styleEl);

  // Add content
  const wrapper = document.createElement('div');
  wrapper.innerHTML = htmlContent;
  shadow.appendChild(wrapper);

  // Add to page
  document.body.appendChild(container);

  return { container, shadow, wrapper };
}
```

### Floating Widget Example

```javascript
// content/isolated-world.js
const styles = `
  .widget {
    position: fixed;
    bottom: 20px;
    right: 20px;
    width: 300px;
    padding: 16px;
    background: white;
    border-radius: 12px;
    box-shadow: 0 4px 24px rgba(0,0,0,0.15);
    font-family: system-ui, sans-serif;
    z-index: 2147483647; /* max z-index */
    transition: transform 0.2s ease;
  }
  .widget.collapsed {
    transform: translateY(calc(100% - 40px));
  }
  .widget-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    cursor: pointer;
  }
  .widget-body {
    margin-top: 12px;
  }
`;

const html = `
  <div class="widget" id="widget">
    <div class="widget-header" id="toggle">
      <strong>My Extension</strong>
      <span>▼</span>
    </div>
    <div class="widget-body">
      <p>Extension content goes here</p>
    </div>
  </div>
`;

// Inject with shadow DOM isolation
const container = document.createElement('div');
const shadow = container.attachShadow({ mode: 'closed' });

const style = document.createElement('style');
style.textContent = styles;
shadow.appendChild(style);

const wrapper = document.createElement('div');
wrapper.innerHTML = html;
shadow.appendChild(wrapper);

document.body.appendChild(container);

// Add interactivity
shadow.getElementById('toggle').addEventListener('click', () => {
  shadow.getElementById('widget').classList.toggle('collapsed');
});
```

### React in Content Scripts

You can mount a React app inside a shadow DOM:

```javascript
// content/isolated-world.js
import { createRoot } from 'react-dom/client';
import ContentApp from './ContentApp.jsx';

const container = document.createElement('div');
const shadow = container.attachShadow({ mode: 'closed' });

const mountPoint = document.createElement('div');
shadow.appendChild(mountPoint);

document.body.appendChild(container);

const root = createRoot(mountPoint);
root.render(<ContentApp />);
```

### Web Components in Content Scripts

Web Components are a natural fit for content-injected UI because they have built-in shadow DOM:

```javascript
// content/modules/my-widget.js
class MyExtensionWidget extends HTMLElement {
  constructor() {
    super();
    const shadow = this.attachShadow({ mode: 'closed' });

    shadow.innerHTML = `
      <style>
        :host {
          position: fixed;
          bottom: 20px;
          right: 20px;
          z-index: 2147483647;
        }
        .panel {
          background: white;
          border-radius: 12px;
          padding: 16px;
          box-shadow: 0 4px 24px rgba(0,0,0,0.15);
          font-family: system-ui;
        }
      </style>
      <div class="panel">
        <h3>My Extension</h3>
        <slot></slot>
      </div>
    `;
  }
}

customElements.define('my-extension-widget', MyExtensionWidget);
```

```javascript
// content/isolated-world.js
import './modules/my-widget.js';

const widget = document.createElement('my-extension-widget');
widget.innerHTML = '<p>Content here</p>';
document.body.appendChild(widget);
```

### Content UI Tips

- **Always use Shadow DOM.** Without it, the page's CSS will break your UI and your CSS will break the page.
- **Use `z-index: 2147483647`** (max 32-bit integer) for overlays to stay on top.
- **Use `mode: 'closed'`** for shadow DOM to prevent pages from accessing your UI's internals.
- **Clean up on removal.** Remove event listeners and DOM nodes when the extension is disabled or the content script is invalidated.
- **Avoid `document.write()`** — it replaces the entire page.

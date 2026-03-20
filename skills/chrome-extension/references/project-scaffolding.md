# Project Scaffolding

## Table of Contents
1. [Quick Start — Vite + CRXJS](#quick-start)
2. [Vanilla JS Setup (No Bundler)](#vanilla-js-setup)
3. [Project Structure](#project-structure)
4. [Build Configuration](#build-configuration)
5. [Development Workflow](#development-workflow)

---

## Quick Start — Vite + CRXJS {#quick-start}

This is the recommended setup for any extension with more than a single popup page.

### 1. Create the Project

```bash
npm create vite@latest my-extension -- --template react
cd my-extension
```

### 2. Install Extension Dependencies

```bash
npm install @crxjs/vite-plugin@latest
npm install -D @types/chrome
```

For React projects, also install:
```bash
npm install react react-dom
npm install -D @vitejs/plugin-react
```

For Tailwind CSS (optional but recommended for extension UIs):
```bash
npm install -D tailwindcss @tailwindcss/vite
```

### 3. Create manifest.config.js

Using `defineManifest()` gives type checking and allows dynamic values:

```javascript
import { defineManifest } from '@crxjs/vite-plugin';
import packageJson from './package.json';

const { version, name, description } = packageJson;

export default defineManifest({
  manifest_version: 3,
  name: name,
  version: version,
  description: description,
  permissions: [],        // Add as needed — start empty
  host_permissions: [],   // Add as needed — start empty
  action: {
    default_popup: 'src/popup/index.html',
    default_icon: {
      16: 'public/icons/icon-16.png',
      32: 'public/icons/icon-32.png',
      48: 'public/icons/icon-48.png',
      128: 'public/icons/icon-128.png',
    },
  },
  icons: {
    16: 'public/icons/icon-16.png',
    32: 'public/icons/icon-32.png',
    48: 'public/icons/icon-48.png',
    128: 'public/icons/icon-128.png',
  },
  background: {
    service_worker: 'src/background/index.js',
    type: 'module',
  },
});
```

### 4. Configure Vite

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import crx from '@crxjs/vite-plugin';
import manifest from './manifest.config.js';

// Add framework plugin if using one
// import react from '@vitejs/plugin-react';
// import tailwindcss from '@tailwindcss/vite';

export default defineConfig(({ mode }) => ({
  plugins: [
    // tailwindcss(),
    // react(),
    crx({ manifest }),
  ],
  build: {
    // Extensions use relative paths, not absolute
    base: './',
    // Disable source maps in production
    sourcemap: mode === 'development',
  },
  server: {
    // Allow the extension to connect to the dev server
    cors: {
      origin: ['chrome-extension://*'],
    },
  },
  // Compile-time feature flags (optional)
  define: {
    __DEBUG_MODE__: JSON.stringify(mode === 'development'),
  },
}));
```

### 5. Create Entry Files

At minimum, create the files referenced in your manifest:

```bash
mkdir -p src/background src/popup public/icons
touch src/background/index.js
```

Create `src/popup/index.html`:
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=400">
  <title>My Extension</title>
  <link rel="stylesheet" href="./styles.css">
</head>
<body>
  <div id="root"></div>
  <script type="module" src="./main.jsx"></script>
</body>
</html>
```

### 6. Add Icons

Extensions need four icon sizes. Place them in `public/icons/`:
- `icon-16.png` — favicon, context menus
- `icon-32.png` — Windows taskbar
- `icon-48.png` — extensions management page
- `icon-128.png` — Chrome Web Store, install dialog

For development, you can generate placeholder icons or use any 128x128 PNG and let the browser scale it.

### 7. Package Scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "zip": "vite build && cd dist && zip -r ../release/extension.zip .",
    "test": "vitest run",
    "test:watch": "vitest",
    "lint": "eslint src/"
  }
}
```

---

## Vanilla JS Setup (No Bundler) {#vanilla-js-setup}

For very simple extensions (popup-only, no content scripts, no framework):

```
my-extension/
├── manifest.json
├── popup/
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
├── background/
│   └── service-worker.js
└── icons/
    ├── icon-16.png
    ├── icon-32.png
    ├── icon-48.png
    └── icon-128.png
```

```json
// manifest.json
{
  "manifest_version": 3,
  "name": "My Extension",
  "version": "1.0.0",
  "description": "A simple Chrome extension",
  "action": {
    "default_popup": "popup/popup.html",
    "default_icon": {
      "16": "icons/icon-16.png",
      "128": "icons/icon-128.png"
    }
  },
  "icons": {
    "16": "icons/icon-16.png",
    "48": "icons/icon-48.png",
    "128": "icons/icon-128.png"
  }
}
```

To load this in Chrome: go to `chrome://extensions`, enable "Developer mode", click "Load unpacked", select your extension folder.

---

## Project Structure {#project-structure}

### Recommended Structure (Vite + CRXJS)

Every distinct concern gets its own file. Entry files are thin orchestrators that import modules — they should not contain business logic directly. When a directory grows beyond 5-6 files, introduce subdirectories to group related modules.

```
my-extension/
├── manifest.config.js          # Manifest definition (type-safe)
├── vite.config.js               # Build configuration
├── package.json
├── eslint.config.js             # Linting rules
│
├── public/                      # Static assets (copied as-is to dist/)
│   ├── icons/                   # Extension icons
│   │   ├── icon-16.png
│   │   ├── icon-32.png
│   │   ├── icon-48.png
│   │   └── icon-128.png
│   └── _locales/                # i18n strings (optional)
│       └── en/
│           └── messages.json
│
├── src/
│   ├── background/              # Service worker
│   │   ├── index.js             # Entry: imports handlers, sets up router
│   │   └── handlers/            # One file per handler domain
│   │       ├── network.js       # Network request caching & forwarding
│   │       ├── dom.js           # DOM tree caching & forwarding
│   │       ├── storage.js       # Storage proxy for content scripts
│   │       └── [feature].js     # Each new feature = new handler file
│   │
│   ├── content/                 # Content scripts
│   │   ├── isolated-world.js    # ISOLATED world entry (thin: imports + wires)
│   │   ├── main-world.js        # MAIN world entry (thin: imports + wires)
│   │   └── modules/             # Each interceptor/observer = own file
│   │       ├── bridge.js        # MAIN ↔ ISOLATED communication
│   │       ├── fetch-interceptor.js   # Monkey-patches window.fetch
│   │       ├── xhr-interceptor.js     # Monkey-patches XMLHttpRequest
│   │       ├── dom-observer.js        # MutationObserver wrapper
│   │       ├── element-finder.js      # DOM query utilities
│   │       └── [feature].js           # Each concern = own module
│   │
│   ├── popup/                   # Browser action popup
│   │   ├── index.html
│   │   ├── main.jsx             # React entry (or main.js for vanilla)
│   │   ├── App.jsx              # Root component (layout + routing)
│   │   └── components/          # Popup-specific components
│   │       ├── StatusCard.jsx
│   │       └── ActionButton.jsx
│   │
│   ├── sidepanel/              # Side panel (Chrome 114+)
│   │   ├── index.html
│   │   ├── main.jsx            # React mount point
│   │   ├── App.jsx             # Root: tab navigation, layout
│   │   ├── components/         # One file per component
│   │   │   ├── ui/             # Reusable design system components
│   │   │   │   ├── Button.jsx
│   │   │   │   ├── Card.jsx
│   │   │   │   ├── Badge.jsx
│   │   │   │   ├── TabNav.jsx
│   │   │   │   ├── StatusMessage.jsx
│   │   │   │   ├── Skeleton.jsx
│   │   │   │   └── ErrorBoundary.jsx
│   │   │   ├── NetworkPanel.jsx      # Feature: network request list
│   │   │   ├── RequestRow.jsx        # Single request display
│   │   │   ├── FilterBar.jsx         # Request filtering controls
│   │   │   ├── DOMPanel.jsx          # Feature: DOM tree viewer
│   │   │   ├── DashboardPanel.jsx    # Feature: overview stats
│   │   │   └── Header.jsx            # App header
│   │   ├── hooks/              # One file per hook
│   │   │   ├── useMessages.js  # Subscribe to chrome.runtime messages
│   │   │   ├── useTabInfo.js   # Track active tab URL/title/id
│   │   │   └── useStorage.js   # Reactive chrome.storage hook
│   │   └── contexts/           # One file per context provider
│   │       ├── ThemeContext.jsx
│   │       └── ToastContext.jsx
│   │
│   ├── options/                # Options/settings page
│   │   ├── index.html
│   │   ├── main.jsx
│   │   ├── App.jsx
│   │   └── components/
│   │       ├── SettingsForm.jsx
│   │       └── PermissionsPanel.jsx
│   │
│   ├── utils/                  # Shared utilities (one concern per file)
│   │   ├── messaging.js        # Message type constants + send helpers
│   │   ├── storage.js          # Storage get/set/watch wrappers
│   │   ├── logger.js           # Debug-gated console wrapper
│   │   ├── security.js         # HTML/URL sanitization, input validation
│   │   └── formatting.js       # Date/number/URL formatting helpers
│   │
│   ├── config/                 # Build-time configuration
│   │   └── featureFlags.js     # Compile-time feature toggles
│   │
│   └── styles/                 # Shared styles
│       └── global.css          # Theme variables, animations, base styles
│
├── tests/                      # Mirror src/ structure
│   ├── setup.js                # Chrome API mocks
│   ├── background/
│   │   ├── router.test.js
│   │   └── handlers/
│   │       ├── network.test.js
│   │       └── storage.test.js
│   ├── content/
│   │   └── modules/
│   │       ├── bridge.test.js
│   │       └── fetch-interceptor.test.js
│   ├── hooks/
│   │   ├── useStorage.test.js
│   │   └── useTabInfo.test.js
│   └── utils/
│       └── messaging.test.js
│
├── dist/                       # Built extension (generated)
└── release/                    # Zipped for distribution (generated)
```

### Key Conventions

- **One module, one job.** A fetch interceptor and an XHR interceptor are separate files — never combine unrelated concerns. If you're tempted to name a file `helpers.js` or `utils.js` with many unrelated functions, split it.
- **Entry files are thin.** `index.js`, `main.jsx`, `isolated-world.js`, `main-world.js` should import modules and wire them together — not contain business logic. If an entry file grows past ~30 lines of logic, extract modules.
- **Handlers are individual files.** Each message handler domain (network, DOM, storage, auth) gets its own file under `background/handlers/`. The router in `index.js` imports and aggregates them.
- **Components are individual files.** Every React component, Web Component, or UI panel gets its own file. Separate reusable UI primitives (`ui/`) from feature components.
- **Hooks and contexts are separate files.** Each custom hook and context provider lives in its own file under `hooks/` and `contexts/` respectively.
- **Tests mirror source structure.** `tests/background/handlers/network.test.js` tests `src/background/handlers/network.js`. This makes it obvious where to find tests.
- **Utils are context-agnostic.** The `utils/` folder contains code that can run in any context (background, content, UI). Each utility gets its own file.
- **Styles are scoped.** Global styles go in `styles/`. Component-level styles stay with their component (CSS modules, inline styles, or co-located CSS files).

---

## Build Configuration {#build-configuration}

### CRXJS Plugin Options

```javascript
crx({
  manifest,
  // Content script HMR (disable if causing issues)
  contentScripts: {
    injectCss: true,
  },
})
```

### Common Vite Adjustments for Extensions

```javascript
export default defineConfig({
  build: {
    // Extensions must use relative paths
    base: './',

    // Increase chunk size warning (extensions bundle differently)
    chunkSizeWarningLimit: 1000,

    rollupOptions: {
      output: {
        // Prevent code splitting for content scripts
        // (each content script must be a single file)
        manualChunks: undefined,
      },
    },
  },
});
```

### Auto-Zip on Build

```bash
npm install -D vite-plugin-zip-pack
```

```javascript
import zipPack from 'vite-plugin-zip-pack';

export default defineConfig({
  plugins: [
    crx({ manifest }),
    zipPack({
      inDir: 'dist',
      outDir: 'release',
      outFileName: 'extension.zip',
    }),
  ],
});
```

---

## Development Workflow {#development-workflow}

### Starting Development

```bash
npm run dev
```

This starts Vite's dev server. CRXJS connects the extension to the dev server for HMR.

### Loading the Extension

1. Go to `chrome://extensions`
2. Enable "Developer mode" (toggle in top-right)
3. Click "Load unpacked"
4. Select the `dist/` folder (created by `npm run dev`)
5. The extension is now installed and will auto-reload on code changes

### Debugging

- **Popup/Sidepanel/Options:** Right-click the UI → "Inspect" to open DevTools
- **Background service worker:** Click "service worker" link on `chrome://extensions`
- **Content scripts:** Open the page's DevTools → Console → select extension context from dropdown
- **Errors:** Check `chrome://extensions` for error badges on your extension

### Common Dev Issues

| Issue | Solution |
|-------|---------|
| HMR disconnects | Reload extension on `chrome://extensions` |
| Content script not injecting | Check `matches` pattern in manifest; reload the target page |
| "Cannot read properties of undefined" on chrome.* | You're in MAIN world; chrome APIs only work in ISOLATED world |
| Styles not applying | Check CSS import order; ensure Tailwind is processing your files |
| Port error on dev server | Another Vite instance is running; kill it or change port |

### Building for Production

```bash
npm run build    # Creates dist/ folder
npm run zip      # Creates dist/ + zips to release/extension.zip
```

The production build:
- Minifies all JavaScript and CSS
- Removes source maps
- Eliminates dead code (including disabled feature flags)
- Produces a self-contained `dist/` folder ready to load or submit

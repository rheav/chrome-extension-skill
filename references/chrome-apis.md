# Chrome APIs Reference

## Table of Contents
1. [Storage API](#storage)
2. [Tabs API](#tabs)
3. [Scripting API](#scripting)
4. [Alarms API](#alarms)
5. [Context Menus API](#context-menus)
6. [Notifications API](#notifications)
7. [Action API](#action)
8. [Side Panel API](#side-panel)
9. [Web Request / Declarative Net Request](#web-request)
10. [Identity API (OAuth2)](#identity)
11. [Downloads API](#downloads)
12. [Bookmarks API](#bookmarks)

---

## Storage API {#storage}

**Permission:** `storage`

Three storage areas, each with different behavior:

| Area | Capacity | Synced | Persists | Best For |
|------|----------|--------|----------|----------|
| `local` | 10 MB (unlimited with permission) | No | Yes | Most data |
| `sync` | 100 KB | Across devices | Yes | User preferences |
| `session` | 10 MB | No | Until browser closes | Temporary state |

### Basic Operations

```javascript
// SET — stores key-value pairs
await chrome.storage.local.set({ theme: 'dark', count: 42 });

// GET — retrieves values (with optional defaults)
const { theme, count } = await chrome.storage.local.get({
  theme: 'light',   // default if not set
  count: 0,
});

// GET ALL
const everything = await chrome.storage.local.get(null);

// REMOVE
await chrome.storage.local.remove('theme');
await chrome.storage.local.remove(['theme', 'count']); // multiple keys

// CLEAR all data
await chrome.storage.local.clear();

// CHECK usage
const bytes = await chrome.storage.local.getBytesInUse(null);
```

### Watching for Changes

Works across ALL extension contexts — when one context writes, others are notified:

```javascript
chrome.storage.onChanged.addListener((changes, areaName) => {
  if (areaName !== 'local') return;

  for (const [key, { oldValue, newValue }] of Object.entries(changes)) {
    console.log(`${key}: ${oldValue} → ${newValue}`);
  }
});
```

### Storage Wrapper Utility

```javascript
// utils/storage.js
export async function getStorage(key, defaultValue = null) {
  const result = await chrome.storage.local.get({ [key]: defaultValue });
  return result[key];
}

export async function setStorage(key, value) {
  await chrome.storage.local.set({ [key]: value });
}

export function watchStorage(key, callback) {
  const listener = (changes, area) => {
    if (area === 'local' && changes[key]) {
      callback(changes[key].newValue, changes[key].oldValue);
    }
  };
  chrome.storage.onChanged.addListener(listener);
  return () => chrome.storage.onChanged.removeListener(listener);
}
```

---

## Tabs API {#tabs}

**Permission:** `tabs` (for reading URLs/titles; basic tab operations work without it)

```javascript
// GET current active tab
const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
// tab = { id, url, title, favIconUrl, windowId, index, ... }

// QUERY tabs by various criteria
const gmailTabs = await chrome.tabs.query({ url: 'https://mail.google.com/*' });
const allTabs = await chrome.tabs.query({});
const pinnedTabs = await chrome.tabs.query({ pinned: true });

// CREATE a new tab
const newTab = await chrome.tabs.create({
  url: 'https://example.com',
  active: true,  // bring to focus
});

// UPDATE a tab
await chrome.tabs.update(tabId, { url: 'https://example.com' });
await chrome.tabs.update(tabId, { pinned: true });

// REMOVE (close) a tab
await chrome.tabs.remove(tabId);
await chrome.tabs.remove([tabId1, tabId2]); // multiple

// RELOAD a tab
await chrome.tabs.reload(tabId);

// SEND MESSAGE to a tab's content script
const response = await chrome.tabs.sendMessage(tabId, {
  type: 'DO_SOMETHING',
  data: { foo: 'bar' },
});
```

### Tab Events

```javascript
// Tab activated (user switched tabs)
chrome.tabs.onActivated.addListener(({ tabId, windowId }) => {
  console.log(`Switched to tab ${tabId}`);
});

// Tab updated (URL changed, loading state changed)
chrome.tabs.onUpdated.addListener((tabId, changeInfo, tab) => {
  if (changeInfo.status === 'complete') {
    console.log(`Tab ${tabId} finished loading: ${tab.url}`);
  }
});

// Tab removed (closed)
chrome.tabs.onRemoved.addListener((tabId, removeInfo) => {
  // Clean up any per-tab data
});

// Tab created
chrome.tabs.onCreated.addListener((tab) => {
  console.log(`New tab created: ${tab.id}`);
});
```

---

## Scripting API {#scripting}

**Permission:** `scripting` + (`activeTab` or host permissions)

```javascript
// Inject a script file
await chrome.scripting.executeScript({
  target: { tabId: tab.id },
  files: ['src/content/injected.js'],
});

// Inject an inline function
const results = await chrome.scripting.executeScript({
  target: { tabId: tab.id },
  func: () => {
    return document.title;
  },
});
console.log(results[0].result); // the page title

// Pass arguments to injected function
await chrome.scripting.executeScript({
  target: { tabId: tab.id },
  func: (color) => {
    document.body.style.backgroundColor = color;
  },
  args: ['red'],
});

// Inject into MAIN world (access page's JS)
await chrome.scripting.executeScript({
  target: { tabId: tab.id },
  func: () => window.somePageVariable,
  world: 'MAIN',
});

// Inject CSS
await chrome.scripting.insertCSS({
  target: { tabId: tab.id },
  css: 'body { background: yellow !important; }',
});

// Remove injected CSS
await chrome.scripting.removeCSS({
  target: { tabId: tab.id },
  css: 'body { background: yellow !important; }',
});
```

---

## Alarms API {#alarms}

**Permission:** `alarms`

Schedule tasks that run even when the service worker is idle:

```javascript
// CREATE a one-time alarm (fires after 5 minutes)
await chrome.alarms.create('check-updates', {
  delayInMinutes: 5,
});

// CREATE a recurring alarm (fires every 30 minutes)
await chrome.alarms.create('sync-data', {
  periodInMinutes: 30,
});

// CREATE with specific start time
await chrome.alarms.create('daily-check', {
  when: Date.now() + 60000,  // 1 minute from now
  periodInMinutes: 1440,     // then every 24 hours
});

// LISTEN for alarm events
chrome.alarms.onAlarm.addListener((alarm) => {
  switch (alarm.name) {
    case 'check-updates':
      checkForUpdates();
      break;
    case 'sync-data':
      syncData();
      break;
  }
});

// GET existing alarm
const alarm = await chrome.alarms.get('check-updates');

// CLEAR an alarm
await chrome.alarms.clear('check-updates');

// CLEAR ALL alarms
await chrome.alarms.clearAll();
```

Note: Minimum alarm period is 30 seconds in development, 1 minute in production.

---

## Context Menus API {#context-menus}

**Permission:** `contextMenus`

Add items to right-click menus:

```javascript
// CREATE context menu items (usually in service worker onInstalled)
chrome.runtime.onInstalled.addListener(() => {
  chrome.contextMenus.create({
    id: 'lookup-word',
    title: 'Look up "%s"',        // %s = selected text
    contexts: ['selection'],       // Only show when text is selected
  });

  chrome.contextMenus.create({
    id: 'save-image',
    title: 'Save to collection',
    contexts: ['image'],          // Only show on images
  });

  chrome.contextMenus.create({
    id: 'analyze-page',
    title: 'Analyze this page',
    contexts: ['page'],           // Show on page background
  });
});

// HANDLE clicks
chrome.contextMenus.onClicked.addListener((info, tab) => {
  switch (info.menuItemId) {
    case 'lookup-word':
      lookupWord(info.selectionText);
      break;
    case 'save-image':
      saveImage(info.srcUrl);
      break;
    case 'analyze-page':
      analyzePage(tab.url);
      break;
  }
});
```

Context types: `all`, `page`, `frame`, `selection`, `link`, `editable`, `image`, `video`, `audio`, `launcher`, `browser_action`, `action`.

---

## Notifications API {#notifications}

**Permission:** `notifications`

```javascript
// CREATE a notification
const notificationId = await chrome.notifications.create('my-notification', {
  type: 'basic',
  iconUrl: chrome.runtime.getURL('icons/icon-128.png'),
  title: 'Extension Alert',
  message: 'Something happened!',
  priority: 2,    // -2 to 2
});

// PROGRESS notification
await chrome.notifications.create('download-progress', {
  type: 'progress',
  iconUrl: chrome.runtime.getURL('icons/icon-128.png'),
  title: 'Downloading...',
  message: 'file.zip',
  progress: 45,   // 0-100
});

// UPDATE notification
await chrome.notifications.update('download-progress', {
  progress: 75,
});

// CLEAR
await chrome.notifications.clear('my-notification');

// HANDLE clicks
chrome.notifications.onClicked.addListener((notificationId) => {
  if (notificationId === 'my-notification') {
    chrome.tabs.create({ url: 'https://example.com' });
  }
});

// HANDLE button clicks
chrome.notifications.onButtonClicked.addListener((notificationId, buttonIndex) => {
  // buttonIndex: 0 or 1
});
```

---

## Action API {#action}

**No special permission** (requires `"action": {}` in manifest)

Controls the extension's toolbar icon:

```javascript
// SET badge text (small label on icon)
await chrome.action.setBadgeText({ text: '5' });
await chrome.action.setBadgeText({ text: '5', tabId: tab.id }); // per-tab

// SET badge color
await chrome.action.setBadgeBackgroundColor({ color: '#FF0000' });
await chrome.action.setBadgeBackgroundColor({ color: [255, 0, 0, 255] });

// SET icon dynamically
await chrome.action.setIcon({
  path: { 16: 'icons/active-16.png', 32: 'icons/active-32.png' },
});

// SET title (tooltip)
await chrome.action.setTitle({ title: 'Extension is active' });

// DISABLE/ENABLE the icon
await chrome.action.disable(tabId);
await chrome.action.enable(tabId);

// HANDLE icon click (only if no popup is set)
chrome.action.onClicked.addListener((tab) => {
  // This does NOT fire if a popup is configured
  console.log(`Icon clicked on tab ${tab.id}`);
});

// OPEN popup programmatically (Chrome 127+)
await chrome.action.openPopup();
```

---

## Side Panel API {#side-panel}

**Permission:** `sidePanel`

```javascript
// OPEN the side panel for a specific tab
await chrome.sidePanel.open({ tabId: tab.id });

// SET the panel page dynamically
await chrome.sidePanel.setOptions({
  tabId: tab.id,
  path: 'src/sidepanel/detail.html',
  enabled: true,
});

// DISABLE side panel for a specific tab
await chrome.sidePanel.setOptions({
  tabId: tab.id,
  enabled: false,
});

// SET behavior — open on action click instead of popup
await chrome.sidePanel.setPanelBehavior({
  openPanelOnActionClick: true,
});

// GET current options
const options = await chrome.sidePanel.getOptions({ tabId: tab.id });
```

---

## Web Request / Declarative Net Request {#web-request}

### Observing Requests (webRequest)

**Permission:** `webRequest` + host permissions

```javascript
// OBSERVE requests (read-only in MV3)
chrome.webRequest.onBeforeRequest.addListener(
  (details) => {
    console.log(`Request to: ${details.url}`);
  },
  { urls: ['<all_urls>'] }
);

chrome.webRequest.onCompleted.addListener(
  (details) => {
    console.log(`Response from: ${details.url}, status: ${details.statusCode}`);
  },
  { urls: ['https://api.example.com/*'] }
);
```

### Blocking/Modifying Requests (declarativeNetRequest)

**Permission:** `declarativeNetRequest`

MV3 uses declarative rules instead of blocking callbacks:

```javascript
// Add a rule dynamically
await chrome.declarativeNetRequest.updateDynamicRules({
  addRules: [
    {
      id: 1,
      priority: 1,
      action: { type: 'block' },
      condition: {
        urlFilter: 'ads.example.com',
        resourceTypes: ['script', 'image'],
      },
    },
  ],
  removeRuleIds: [], // IDs to remove first
});

// Redirect rule
await chrome.declarativeNetRequest.updateDynamicRules({
  addRules: [
    {
      id: 2,
      priority: 1,
      action: {
        type: 'redirect',
        redirect: { url: 'https://new.example.com' },
      },
      condition: {
        urlFilter: 'old.example.com',
        resourceTypes: ['main_frame'],
      },
    },
  ],
});

// Modify headers
await chrome.declarativeNetRequest.updateDynamicRules({
  addRules: [
    {
      id: 3,
      priority: 1,
      action: {
        type: 'modifyHeaders',
        requestHeaders: [
          { header: 'X-Custom', operation: 'set', value: 'hello' },
        ],
      },
      condition: {
        urlFilter: 'api.example.com',
        resourceTypes: ['xmlhttprequest'],
      },
    },
  ],
});
```

---

## Identity API (OAuth2) {#identity}

**Permission:** `identity`

```javascript
// GET an OAuth2 token
const token = await chrome.identity.getAuthToken({
  interactive: true, // show sign-in UI if needed
});

// USE the token
const response = await fetch('https://www.googleapis.com/oauth2/v1/userinfo', {
  headers: { Authorization: `Bearer ${token.token}` },
});

// REMOVE cached token (for sign-out)
await chrome.identity.removeCachedAuthToken({ token: token.token });

// For non-Google OAuth, use launchWebAuthFlow
const redirectUrl = await chrome.identity.launchWebAuthFlow({
  url: `https://provider.com/auth?client_id=xxx&redirect_uri=${
    chrome.identity.getRedirectURL()
  }`,
  interactive: true,
});
// Parse the token from redirectUrl
```

Requires `oauth2` configuration in manifest:
```json
"oauth2": {
  "client_id": "YOUR_CLIENT_ID.apps.googleusercontent.com",
  "scopes": ["https://www.googleapis.com/auth/userinfo.email"]
}
```

---

## Downloads API {#downloads}

**Permission:** `downloads`

```javascript
// START a download
const downloadId = await chrome.downloads.download({
  url: 'https://example.com/file.pdf',
  filename: 'my-file.pdf',    // relative to Downloads folder
  saveAs: false,               // true = show Save As dialog
});

// MONITOR progress
chrome.downloads.onChanged.addListener((delta) => {
  if (delta.id === downloadId && delta.state) {
    console.log(`Download ${delta.state.current}`); // in_progress, complete, interrupted
  }
});

// SEARCH downloads
const items = await chrome.downloads.search({
  query: ['report'],
  limit: 10,
});

// OPEN downloaded file
await chrome.downloads.open(downloadId);

// SHOW in folder
await chrome.downloads.show(downloadId);
```

---

## Bookmarks API {#bookmarks}

**Permission:** `bookmarks`

```javascript
// GET bookmark tree
const tree = await chrome.bookmarks.getTree();

// CREATE a bookmark
const bookmark = await chrome.bookmarks.create({
  parentId: '1',   // '1' = Bookmarks Bar, '2' = Other Bookmarks
  title: 'My Page',
  url: 'https://example.com',
});

// CREATE a folder
const folder = await chrome.bookmarks.create({
  parentId: '1',
  title: 'My Folder',
});

// SEARCH bookmarks
const results = await chrome.bookmarks.search('example');

// UPDATE
await chrome.bookmarks.update(bookmark.id, {
  title: 'New Title',
  url: 'https://new-url.com',
});

// REMOVE
await chrome.bookmarks.remove(bookmark.id);
await chrome.bookmarks.removeTree(folderId); // folder + contents

// LISTEN for changes
chrome.bookmarks.onCreated.addListener((id, bookmark) => { });
chrome.bookmarks.onRemoved.addListener((id, removeInfo) => { });
chrome.bookmarks.onChanged.addListener((id, changeInfo) => { });
```

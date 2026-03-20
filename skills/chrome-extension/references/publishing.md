# Packaging and Publishing

## Table of Contents
1. [Building for Production](#building)
2. [Creating the ZIP Package](#packaging)
3. [Chrome Web Store Submission](#submission)
4. [Store Listing Optimization](#listing)
5. [Update Process](#updates)
6. [Self-Distribution (Sideloading)](#sideloading)

---

## Building for Production {#building}

### With Vite + CRXJS

```bash
npm run build
```

This creates a `dist/` folder containing the complete extension ready to load or zip.

**What the build does:**
- Bundles and minifies all JavaScript
- Processes CSS (Tailwind, PostCSS)
- Copies static assets (icons, _locales)
- Generates the final `manifest.json`
- Eliminates dead code (including disabled feature flags)
- Removes source maps

### Without a Build Tool (Vanilla JS)

No build step needed — the project folder IS the extension. Just make sure all files referenced in `manifest.json` exist.

### Pre-Build Checklist

- [ ] Version number updated in `package.json` (or `manifest.json`)
- [ ] All `console.log` removed or gated behind debug flag
- [ ] Feature flags set to production values
- [ ] No development-only permissions in manifest
- [ ] Icons exist at all specified sizes
- [ ] Description is under 132 characters (Chrome Web Store limit)

---

## Creating the ZIP Package {#packaging}

### Automated (with vite-plugin-zip-pack)

```bash
npm run zip
# Output: release/extension.zip
```

### Manual

```bash
# Build first
npm run build

# Create zip from dist folder
cd dist
zip -r ../release/extension.zip .
cd ..
```

### What Goes in the ZIP

The ZIP should contain the **contents** of `dist/`, not the `dist/` folder itself:

```
extension.zip
├── manifest.json        ← at the root of the ZIP
├── src/
│   ├── background/
│   ├── popup/
│   └── ...
├── icons/
└── _locales/
```

**NOT like this:**
```
extension.zip
└── dist/                ← wrong! manifest.json must be at root
    ├── manifest.json
    └── ...
```

---

## Chrome Web Store Submission {#submission}

### First-Time Setup

1. **Register as a Chrome Web Store developer**
   - Go to https://chrome.google.com/webstore/devconsole
   - Pay the one-time $5 developer registration fee
   - Verify your email address

2. **Prepare store assets**
   - Extension icon: 128x128 PNG (already in your project)
   - Store icon: 128x128 PNG
   - Screenshots: at least 1, recommended 3-5 (1280x800 or 640x400)
   - Promotional images (optional):
     - Small: 440x280
     - Large: 920x680
     - Marquee: 1400x560

### Submission Steps

1. Go to https://chrome.google.com/webstore/devconsole
2. Click "New Item"
3. Upload your `extension.zip`
4. Fill in the store listing:
   - **Name**: Your extension name (max 75 characters)
   - **Summary**: Brief description (max 132 characters)
   - **Description**: Detailed description (supports limited HTML)
   - **Category**: Choose the most appropriate category
   - **Language**: Primary language
   - **Screenshots**: Upload your screenshots
5. Fill in the privacy practices:
   - **Single Purpose**: Describe the single purpose of your extension
   - **Permission Justifications**: Explain why each permission is needed
   - **Data Usage**: Declare what data you collect and how
   - **Privacy Policy URL**: Required if you collect user data
6. Submit for review

### Review Process

- **Timeline**: Usually 1-3 business days, can take longer
- **Common rejection reasons**:
  - Missing or inadequate permission justifications
  - Functionality doesn't match description
  - Excessive permissions for stated functionality
  - Policy violations (spam, deceptive behavior)
  - Missing privacy policy when collecting data

### Permission Justifications

For each permission, provide a clear, specific justification:

| Permission | Example Justification |
|-----------|----------------------|
| `storage` | "Used to save user preferences (theme, display settings) locally" |
| `activeTab` | "Used to read the current page's content when user clicks the extension icon" |
| `tabs` | "Used to display open tab titles in the extension's dashboard" |
| `scripting` | "Used to inject content scripts for analyzing page structure" |
| `sidePanel` | "Used to display a persistent analysis panel alongside web pages" |

Be specific. "Needed for the extension to work" will be rejected.

---

## Store Listing Optimization {#listing}

### Writing a Good Description

```
# First paragraph — what it does (users scan this)
[Extension Name] helps you [specific benefit] by [how it works].

# Feature list — scannable bullets
Features:
• [Feature 1] — [brief benefit]
• [Feature 2] — [brief benefit]
• [Feature 3] — [brief benefit]

# How to use — reduce friction
Getting Started:
1. Click the extension icon
2. [Step 2]
3. [Step 3]

# Privacy — build trust
Privacy:
This extension does not collect, store, or transmit any personal data.
All data stays on your device.
```

### Screenshot Tips

- Show the extension in action, not just the UI
- Include captions explaining what's happening
- Show different features in different screenshots
- Use a clean browser profile (no distracting tabs/extensions)
- Light and dark mode screenshots if supported

---

## Update Process {#updates}

### Updating an Existing Extension

1. Increment the version number in `package.json` or `manifest.json`:
   ```json
   "version": "1.0.0"  →  "version": "1.1.0"
   ```

2. Build and zip:
   ```bash
   npm run zip
   ```

3. Go to the Developer Console
4. Click your extension
5. Click "Package" → "Upload new package"
6. Upload the new ZIP
7. Submit for review

### Version Numbering

Chrome uses [major].[minor].[patch] or [major].[minor].[patch].[build]:

- **Patch** (1.0.0 → 1.0.1): Bug fixes
- **Minor** (1.0.0 → 1.1.0): New features
- **Major** (1.0.0 → 2.0.0): Breaking changes, major rewrites

### Auto-Update Behavior

Chrome auto-updates extensions every few hours. Users don't need to do anything. When an update arrives:
- The new service worker replaces the old one
- Content scripts on existing pages remain until the page is refreshed
- `chrome.runtime.onInstalled` fires with `reason: 'update'`

```javascript
chrome.runtime.onInstalled.addListener((details) => {
  if (details.reason === 'install') {
    // First install — show onboarding
    chrome.tabs.create({ url: 'src/welcome/index.html' });
  } else if (details.reason === 'update') {
    // Updated — migrate data if needed
    const previousVersion = details.previousVersion;
    console.log(`Updated from ${previousVersion} to ${chrome.runtime.getManifest().version}`);
  }
});
```

---

## Self-Distribution (Sideloading) {#sideloading}

For internal tools, development, or distribution outside the Chrome Web Store.

### Loading Unpacked (Development)

1. Go to `chrome://extensions`
2. Enable "Developer mode"
3. Click "Load unpacked"
4. Select the `dist/` folder

### Distributing a CRX File

Chrome no longer allows installing .crx files from outside the Web Store for security reasons. Options for internal distribution:

1. **Enterprise policy**: Force-install via Chrome Enterprise policy (requires Google Workspace admin)
2. **Chrome Web Store (unlisted)**: Publish as unlisted — only people with the direct link can find it
3. **Developer mode**: Users enable developer mode and load unpacked

### Unlisted Web Store Listing

When publishing to the Chrome Web Store, set visibility to "Unlisted":
- Anyone with the direct URL can install it
- It won't appear in search results
- Still goes through review
- Good for internal tools, beta testing, or private distribution

# Chrome Extension Skill for Claude Code

A comprehensive [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that teaches Claude how to build Chrome extensions from scratch using **Manifest V3**. Covers the full extension development lifecycle — from project scaffolding to Chrome Web Store publishing — with emphasis on modular architecture and best practices.

## What Is This?

Claude Code **skills** are markdown instruction files that give Claude domain-specific knowledge and workflows. When you install this skill, Claude gains deep expertise in Chrome extension development and can:

- Scaffold new extensions with the right build tooling for your complexity level
- Configure Manifest V3 with correct permissions, content scripts, and UI surfaces
- Write modular, production-quality extension code across all execution contexts
- Set up cross-context messaging (content scripts, background, popup, sidepanel)
- Implement advanced patterns like MAIN/ISOLATED world bridges, network interception, and DOM observation
- Create tests with Chrome API mocks
- Package and publish to the Chrome Web Store

## Installation

### Option 1: Install as a Plugin (Recommended)

```bash
claude plugin add rheav/chrome-extension-skill
```

This installs the skill as a Claude Code plugin, making it available in all sessions.

### Option 2: Clone to your global skills directory

```bash
git clone https://github.com/rheav/chrome-extension-skill.git ~/.claude/skills/chrome-extension
```

The skill is immediately available in all Claude Code sessions.

### Option 3: Clone to a specific project

```bash
git clone https://github.com/rheav/chrome-extension-skill.git .claude/skills/chrome-extension
```

The skill is only available when working in that project.

### Verify Installation

Start a Claude Code session and ask something like:

> "Build me a Chrome extension that highlights all links on a page"

Claude should reference the skill and follow its architecture patterns automatically.

---

## What's Inside

```
chrome-extension-skill/
├── .claude-plugin/
│   └── plugin.json                    # Plugin metadata for marketplace
│
├── skills/
│   └── chrome-extension/
│       ├── SKILL.md                   # Core skill file (338 lines)
│       │                               # Architecture, workflow, principles,
│       │                               # common patterns, troubleshooting
│       │
│       ├── references/                 # Deep-dive reference docs (3,650 lines)
│       │   ├── project-scaffolding.md  # Project setup, structure, build config
│       │   ├── manifest-v3.md          # Manifest config, permissions, CSP, i18n
│       │   ├── chrome-apis.md          # 12 Chrome API references with examples
│       │   ├── messaging-patterns.md   # Cross-context communication patterns
│       │   ├── ui-surfaces.md          # All 6 UI surfaces with code examples
│       │   ├── testing.md              # Vitest setup, mocks, testing strategies
│       │   ├── security.md             # CSP, sanitization, common vulnerabilities
│       │   └── publishing.md           # Packaging, CWS submission, updates
│       │
│       └── evals/
│           └── evals.json             # Test prompts for skill evaluation
│
├── README.md
└── LICENSE
```

### How the Skill Loads

Claude Code uses a **progressive disclosure** system:

1. **Always in context** (~100 words): The skill's `name` and `description` from the YAML frontmatter — this is what Claude uses to decide whether to activate the skill
2. **Loaded when triggered** (~338 lines): The full `SKILL.md` body — architecture overview, workflow, principles, patterns, troubleshooting
3. **Loaded on demand** (varies): Individual reference files — Claude reads only the ones relevant to the current task

This keeps Claude's context window efficient. A simple popup extension won't load the DevTools panel reference. A publishing question won't load the testing guide.

---

## Architecture Overview

The skill teaches Claude the four execution contexts of a Chrome extension and when to use each:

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

| Context | What It Can Do | What It Can't Do |
|---------|---------------|-----------------|
| **Background Service Worker** | Handle events, manage state, coordinate contexts, use all chrome.* APIs | Show UI, run persistently (terminates when idle) |
| **Extension UI Pages** | Render HTML/CSS/JS, use chrome.* APIs | Access web page content directly |
| **Content Script (ISOLATED)** | Read/modify page DOM, use chrome.* APIs | Access page's JavaScript variables |
| **Content Script (MAIN)** | Access page's JS, intercept fetch/XHR | Use chrome.* APIs |

---

## What the Skill Covers

### Core Skill File (`skills/chrome-extension/SKILL.md`)

The main skill file that Claude loads when it recognizes a Chrome extension task:

- **Architecture diagram** — The four execution contexts and how they communicate
- **Context decision table** — "I want to do X" → "Use context Y"
- **7-step build workflow** — Clarify → Scaffold → Manifest → Features → Messaging → Test → Publish
- **7 key principles** — MV3 only, ephemeral service workers, least privilege, sandboxed content scripts, message passing, security, modular by default
- **Common patterns** — Message router, content script communication, feature flags, reactive storage
- **Troubleshooting table** — 8 common problems with causes and fixes
- **Framework decision guide** — React vs. Vanilla JS vs. Web Components comparison

### Reference Files

Each reference file is a deep-dive on a specific topic. Claude reads them selectively based on what the task requires.

---

#### `skills/chrome-extension/references/project-scaffolding.md` (454 lines)

Everything needed to set up a new extension project.

**Sections:**
- Quick Start with Vite + CRXJS (step-by-step)
- Vanilla JS setup (no bundler)
- Recommended project structure (granular, modular layout)
- Build configuration (CRXJS options, Vite adjustments, auto-zip)
- Development workflow (loading, debugging, HMR, common issues)

**Project structure highlights:**

```
src/
├── background/
│   ├── index.js                    # Thin entry — imports + router
│   └── handlers/                   # One file per handler domain
│       ├── network.js
│       ├── dom.js
│       └── storage.js
├── content/
│   ├── isolated-world.js           # Thin entry — imports + wiring
│   ├── main-world.js               # Thin entry — imports + wiring
│   └── modules/                    # One file per concern
│       ├── bridge.js
│       ├── fetch-interceptor.js
│       ├── xhr-interceptor.js
│       ├── dom-observer.js
│       └── element-finder.js
├── sidepanel/
│   ├── App.jsx
│   ├── components/
│   │   ├── ui/                     # Reusable design system
│   │   │   ├── Button.jsx
│   │   │   ├── Card.jsx
│   │   │   └── ...
│   │   ├── NetworkPanel.jsx
│   │   ├── RequestRow.jsx
│   │   └── FilterBar.jsx
│   ├── hooks/
│   │   ├── useMessages.js
│   │   ├── useTabInfo.js
│   │   └── useStorage.js
│   └── contexts/
│       ├── ThemeContext.jsx
│       └── ToastContext.jsx
└── utils/                          # One concern per file
    ├── messaging.js
    ├── storage.js
    ├── logger.js
    ├── security.js
    └── formatting.js
```

**Key conventions enforced:**
- One module, one job — never combine unrelated concerns
- Entry files are thin orchestrators (~30 lines of logic max)
- Handlers, components, hooks, and contexts each get their own file
- Tests mirror source structure

---

#### `skills/chrome-extension/references/manifest-v3.md` (424 lines)

Complete Manifest V3 configuration reference.

**Sections:**
- Full manifest structure (every field with comments)
- Permissions guide:
  - Permission types (`permissions`, `optional_permissions`, `host_permissions`, `optional_host_permissions`)
  - 20+ common permissions with descriptions and use cases
  - Host permission patterns (`<all_urls>`, specific domains, subdomains, paths)
  - Runtime permission requests with code examples
  - Permission selection strategy (least privilege)
- Content scripts configuration:
  - Match patterns (all URLs, specific domains, exclusions)
  - Run timing (`document_start`, `document_idle`, `document_end`)
  - World configuration (MAIN vs. ISOLATED)
  - Programmatic injection via `chrome.scripting`
- Background service worker lifecycle and implications
- UI surface declarations (popup, sidepanel, options, devtools, new tab)
- Web accessible resources (scoping, access patterns)
- Content Security Policy (what's blocked, customization, limitations)
- Internationalization (i18n setup, placeholders, multiple languages)

---

#### `skills/chrome-extension/references/chrome-apis.md` (625 lines)

Practical reference for 12 Chrome APIs, each with working code examples.

**APIs covered:**

| API | Permission | Key Operations |
|-----|-----------|---------------|
| **Storage** | `storage` | get, set, remove, clear, watch changes, quota tracking |
| **Tabs** | `tabs` | query, create, update, remove, events (activated, updated, removed) |
| **Scripting** | `scripting` | executeScript (file/inline/MAIN world), insertCSS, removeCSS |
| **Alarms** | `alarms` | one-time, recurring, specific start time, event handling |
| **Context Menus** | `contextMenus` | create items, handle clicks, context types |
| **Notifications** | `notifications` | basic, progress, update, button clicks |
| **Action** | (none) | badge text/color, dynamic icon, title, enable/disable |
| **Side Panel** | `sidePanel` | open, setOptions, setPanelBehavior, per-tab content |
| **Web Request** | `webRequest` | observe requests (read-only in MV3) |
| **Declarative Net Request** | `declarativeNetRequest` | block, redirect, modify headers (MV3 replacement) |
| **Identity** | `identity` | OAuth2 tokens, Google auth, web auth flow |
| **Downloads** | `downloads` | start, monitor, search, open, show in folder |
| **Bookmarks** | `bookmarks` | tree, create, search, update, remove, events |

Each API section includes:
- Required permission
- Basic CRUD operations with async/await
- Event listeners
- Real-world usage patterns
- Common gotchas

---

#### `skills/chrome-extension/references/messaging-patterns.md` (501 lines)

Cross-context communication — the most complex and error-prone part of extension development.

**Sections:**
- Message flow overview (visual diagram + method lookup table)
- Basic messaging (send, receive, sync vs. async responses)
- **Message router pattern** — Modular handler aggregation with tab cleanup hooks
- **MAIN ↔ ISOLATED bridge pattern** — Nonce-based handshake via `window.postMessage` for secure cross-world communication
- Long-lived connections (ports) — When to use ports vs. one-shot messages
- Tab-specific messaging — Sending to specific tabs, broadcasting, forwarding between contexts
- Message type constants — Centralized type definitions with defensive send helpers
- Error handling — Common errors table, defensive messaging wrapper

**Bridge pattern explained:**

```
Page JS ←→ MAIN World Script ←bridge→ ISOLATED World Script ←chrome.runtime→ Background
```

The bridge uses a random nonce (one-time code) so that other scripts on the page can't impersonate extension messages. The skill provides a complete, copy-paste-ready bridge implementation.

---

#### `skills/chrome-extension/references/ui-surfaces.md` (646 lines)

Detailed guide for all 6 extension UI surfaces.

**Surfaces covered:**

| Surface | Persistent? | Size | Best For |
|---------|------------|------|----------|
| **Popup** | No (closes on blur) | ~400x600px | Quick actions, status |
| **Side Panel** | Yes | Sidebar width | Dashboards, tools |
| **Options Page** | Yes (full tab) | Full page | Settings |
| **DevTools Panel** | Yes (while DevTools open) | Full panel | Developer tools |
| **New Tab Override** | Yes (full tab) | Full page | Dashboard, start page |
| **Content Script UI** | Yes (while page open) | Custom | In-page overlays, widgets |

Each surface includes:
- Manifest configuration
- HTML template
- React and/or Vanilla JS example
- Framework-specific tips and gotchas

**Content Script UI** has additional coverage for:
- Shadow DOM for style isolation (recommended approach)
- Floating widget pattern with collapse/expand
- Mounting React inside Shadow DOM
- Web Components as a natural fit for page-injected UI
- Z-index strategy, cleanup patterns, `mode: 'closed'` for security

---

#### `skills/chrome-extension/references/testing.md` (454 lines)

Testing Chrome extensions with Vitest and jsdom.

**Sections:**
- Vitest configuration for extensions
- **Comprehensive Chrome API mocks** — Complete mock implementation for `chrome.runtime`, `chrome.storage` (local/sync/session with real get/set behavior), `chrome.tabs`, `chrome.action`, `chrome.sidePanel`, `chrome.scripting`, `chrome.contextMenus`, `chrome.notifications`, `chrome.alarms`, `chrome.i18n`
- Mock reset between tests
- Testing background handlers (unit tests for message handlers)
- Testing the message router (dispatch, validation, error handling)
- Testing React components (with `@testing-library/react`, mocked chrome APIs)
- Testing content scripts (DOM manipulation with jsdom, MutationObserver)
- Testing storage logic (defaults, writes, change subscriptions)
- Integration testing (message flow end-to-end)
- Manual testing checklist (12 items)

---

#### `skills/chrome-extension/references/security.md` (280 lines)

Extension security best practices and common vulnerabilities.

**Sections:**
- Content Security Policy — what MV3 blocks (eval, inline scripts, remote code, document.write), custom CSP for connect-src
- Input sanitization — never trust page content, URL validation, storage sanitization
- Permission scoping — `activeTab` vs. `host_permissions` comparison, optional permissions strategy
- Message validation — shape validation, sender verification, bridge nonce authentication
- Secure storage — what to store where, never hardcoding secrets (extension source is NOT private)
- **5 common vulnerabilities** with vulnerable/safe code examples:
  1. XSS via innerHTML
  2. Message spoofing
  3. Excessive permissions
  4. Data leakage via web accessible resources
  5. Prototype pollution in message handlers
- Pre-publish security checklist (10 items)

---

#### `skills/chrome-extension/references/publishing.md` (266 lines)

From build to Chrome Web Store.

**Sections:**
- Building for production (Vite + CRXJS and vanilla)
- Pre-build checklist (6 items)
- Creating the ZIP package (automated and manual, correct structure)
- Chrome Web Store submission:
  - Developer account setup ($5 fee)
  - Required assets and dimensions
  - Step-by-step submission walkthrough
  - Privacy practices and permission justifications
  - Review process and common rejection reasons
- Store listing optimization (description template, screenshot tips)
- Update process (versioning, auto-update behavior, `onInstalled` handler)
- Self-distribution (sideloading, enterprise policy, unlisted listings)

---

## Supported Tech Stack

The skill supports three frontend approaches and recommends based on complexity:

| Extension Complexity | Recommended Setup |
|---------------------|-------------------|
| Simple (popup-only, no build step) | Vanilla JS, no bundler |
| Moderate (1-2 UI surfaces, some APIs) | Vite + CRXJS + Vanilla JS or Web Components |
| Complex (multiple UIs, content scripts, messaging) | Vite + CRXJS + React |

**Default build stack:**
- [Vite](https://vitejs.dev/) — Fast build tool with HMR
- [CRXJS](https://crxjs.dev/vite-plugin/) — Vite plugin that understands Chrome extension structure
- [React 19](https://react.dev/) — For complex UIs (optional)
- [Tailwind CSS 4](https://tailwindcss.com/) — For styling (optional)
- [Vitest](https://vitest.dev/) — For testing with Chrome API mocks

---

## Key Design Decisions

### Why Modular by Default?

Chrome extensions are inherently multi-context — code runs in the background, in content scripts, in popups, in sidepanels, sometimes across multiple worlds within the same page. Without strict modularity, the codebase becomes an untangleable web of cross-context concerns.

The skill enforces:
- **One file, one job** — `fetch-interceptor.js` and `xhr-interceptor.js` are separate files, not a single `network.js`
- **Thin entry points** — `index.js`, `main-world.js`, `isolated-world.js` import and wire modules; they don't contain logic
- **Handlers as individual files** — Each message handler domain gets its own file under `handlers/`
- **Components as individual files** — Each UI component, hook, and context provider gets its own file

### Why Progressive Loading?

Extensions range from a 3-file popup to a 50-file development tool. Loading the entire 4,000-line skill for a simple popup wastes context. The three-level system (metadata → SKILL.md → references) ensures Claude loads only what's needed.

### Why Beginner-Focused?

The skill explains concepts like "what is a service worker" and "what is Shadow DOM" rather than assuming prior extension development experience. This makes it useful for developers who are strong in web development but new to the Chrome extension model.

---

## Evaluation Results

The skill was tested against 3 realistic prompts with side-by-side comparison (with skill vs. without skill):

| Test Case | Complexity | With Skill | Without Skill |
|-----------|-----------|------------|---------------|
| Link Highlighter | Simple | 74s, 30K tokens | 50s, 12K tokens |
| Network Inspector | Complex | **151s**, 54K tokens | **356s**, 81K tokens |
| Text Clipper | Medium | 90s, 45K tokens | 88s, 15K tokens |

**Key findings:**
- The complex test (Network Inspector) was **58% faster** with the skill — architectural guidance eliminated exploration time
- The skill version consistently produced: input sanitization, storage size limits, badge management, nonce-based bridge security, message type constants, and tab cleanup patterns
- Simple tasks have minimal benefit (both versions produce correct code), but the skill adds consistent quality patterns

---

## Customization

### Adding New Chrome APIs

Create a new section in `skills/chrome-extension/references/chrome-apis.md` following the existing pattern:

```markdown
## New API Name {#new-api}

**Permission:** `permissionName`

### Basic Operations

\`\`\`javascript
// Example code
\`\`\`
```

### Adding New UI Surfaces

Add a new section in `skills/chrome-extension/references/ui-surfaces.md` with:
- Manifest configuration
- HTML template
- React and Vanilla JS examples
- Tips and gotchas

### Modifying Principles

Edit the "Key Principles" section in `skills/chrome-extension/SKILL.md`. Each principle is numbered and self-contained.

### Adjusting the Default Stack

Edit `skills/chrome-extension/SKILL.md` Step 2 ("Scaffold the Project") and `skills/chrome-extension/references/project-scaffolding.md` to change the recommended build tools, frameworks, or project structure.

---

## Contributing

Contributions are welcome. When adding content:

1. Keep `skills/chrome-extension/SKILL.md` under 500 lines — it loads into context every time the skill triggers
2. Put detailed content in `skills/chrome-extension/references/` — these load on demand
3. Include working code examples — Claude learns patterns better from examples than from descriptions
4. Follow the existing structure — each reference file has a table of contents with anchor links
5. Test with real prompts — add test cases to `skills/chrome-extension/evals/evals.json`

---

## License

MIT

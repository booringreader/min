Per-Tab SOCKS5 Routing in Min Browser

## Overview

**GhostTabs** is a modified version of [Min Browser](https://github.com/minbrowser/min) designed to support **per-tab SOCKS5 proxy routing**.  
Each browser tab can independently connect through its own proxy or VPN server — allowing users to browse different countries, networks, or accounts side by side.  

Use cases include:
- Privacy and anonymity testing  
- Multi-region QA or scraping  
- Comparing localized versions of websites  
- Network segmentation for security testing  

---

## 1. Architecture Plan

Min Browser uses Electron and Chromium’s network layer. By default, all tabs share one **session** (`session.defaultSession`).  
To isolate traffic per tab, we will:
- Create a unique **Electron session** per tab.
- Assign a **SOCKS5 proxy** to each session.
- Add a **UI layer** for proxy control and visibility.

### Core Modification Points

| Component | File(s) | Purpose |
|------------|----------|---------|
| Tab Management | `js/browser/tabs.js`, `js/state/tabState.js` | Create/destroy tabs, store tab metadata, including per-tab proxy config. |
| Window & Session Setup | `main.js`, `js/browser/mainWindow.js` | Initialize `BrowserView` instances and handle Electron sessions. |
| UI & Controls | `js/browser/navbar/tabBar.js`, `js/browser/navbar/tabView.js`, `js/browser/navbar/tabEditor.js` | Add proxy configuration dialogs and visual indicators. |
| Networking | Electron’s `session` API | Apply per-tab SOCKS5 proxies via `session.setProxy()`. |

---

## 2. Setup

1. Clone and build Min Browser:
   ```bash
   git clone https://github.com/minbrowser/min.git
   cd min
   npm install
   npm start
   ```
2. Verify the build runs correctly before making any modifications.
3. Create a feature branch:
   ```bash
   git checkout -b feature/per-tab-proxy
   ```

---

## 3. Implementation Tasks

### 3.1 Session Isolation

**Goal:** Each tab uses its own isolated Electron session.

- Modify `tabs.create()` in `js/browser/tabs.js`:
  ```js
  const { session } = require('electron');
  const tabSession = session.fromPartition(`persist:tab-${tabId}`);
  const view = new BrowserView({
    webPreferences: { session: tabSession }
  });
  ```
- Verify isolation by opening two tabs, logging into different accounts, and confirming they don’t share cookies or localStorage.

---

### 3.2 Proxy Configuration (Backend)

**Goal:** Enable assigning a unique SOCKS5 proxy per tab.

1. Extend tab state in `js/state/tabState.js`:
   ```js
   {
     id: ...,
     title: ...,
     url: ...,
     proxyConfig: {
       type: "socks5",
       host: "",
       port: "",
       username: "",
       password: ""
     }
   }
   ```

2. Create a new helper file: `js/browser/proxyManager.js`:
   ```js
   const { session } = require('electron');

   module.exports = {
     async applyProxy(tabId, proxyConfig) {
       const tabSession = session.fromPartition(`persist:tab-${tabId}`);
       const rules = `${proxyConfig.type}://${proxyConfig.host}:${proxyConfig.port}`;
       await tabSession.setProxy({ proxyRules: rules });
     }
   };
   ```

3. Hook `applyProxy()` during tab creation and update events.

---

### 3.3 Proxy Configuration (Frontend/UI)

**Goal:** Add user interface controls for proxy setup.

- Add a “Proxy” icon/button in `js/browser/navbar/tabBar.js`.
- On click, open a modal (similar to tab renaming in `tabEditor.js`) to enter:
  - Proxy Type (SOCKS5, HTTP)
  - Host
  - Port
  - Optional Username and Password

- Emit event to main process:
  ```js
  ipcRenderer.send('update-proxy', { tabId, proxyConfig });
  ```

- Handle event in `main.js`:
  ```js
  const proxyManager = require('./js/browser/proxyManager');

  ipcMain.on('update-proxy', async (event, { tabId, proxyConfig }) => {
    await proxyManager.applyProxy(tabId, proxyConfig);
    tabState.update(tabId, { proxyConfig });
  });
  ```

- Add a small icon indicator in the tab to show that a proxy is active.

---

### 3.4 Persistence

**Goal:** Retain proxy settings across browser sessions.

- Modify `tabState.save()` and `tabState.load()` to include `proxyConfig`.
- On startup, reapply proxies to restored tabs.

---

### 3.5 Error Handling

- Wrap proxy application in try/catch:
  ```js
  try {
    await tabSession.setProxy({ proxyRules: rules });
  } catch (e) {
    console.error('Proxy failed:', e);
  }
  ```
- Listen for `did-fail-load` in `BrowserView.webContents`:
  ```js
  view.webContents.on('did-fail-load', () => {
    displayProxyError(tabId);
  });
  ```

---

### 3.6 Debugging & Testing

- Add Developer Menu → “Check Current IP”:
  ```js
  fetch('https://api.ipify.org?format=json')
  ```
- Confirm each tab returns a different IP.
- Test switching proxies mid-session (reload should update traffic).

---

### 3.7 Cleanup

- On tab close:
  ```js
  tabSession.clearCache();
  tabSession.clearStorageData();
  ```
- Verify session memory usage remains stable.

---

## 4. Optional Enhancements

| Feature | Description |
|----------|-------------|
| Proxy Profiles | Save reusable proxies in `~/.config/ghosttabs/proxies.json` |
| Quick-Select Menu | Right-click tab → “Select Proxy” |
| CLI Support | `min --tab-proxy=socks5://127.0.0.1:9050` |
| Diagnostics Panel | Show IP, latency, and proxy connection info per tab |

---

## 5. Testing Checklist

| Test | Expected Result |
|------|-----------------|
| Two tabs, two different proxies | Each shows a unique IP |
| One proxy fails | Only that tab errors |
| Change proxy mid-session | Traffic updates after reload |
| Restart browser | Proxy settings persist |
| Close tab | Session and cache cleared |

---

## 6. Notes

- `session.setProxy()` affects only **new** requests after it’s applied.
- SOCKS5 authentication supports username/password only.
- Avoid modifying `session.defaultSession` globally.
- Electron does not natively handle full VPN tunneling — SOCKS5 proxies are the preferred layer.

---

## 7. Future Work

- Explore per-tab WebRTC routing isolation.
- Integrate region-based automatic proxy assignment.
- Build a proxy pool manager for rotating IPs.

---

**Maintainer:** *GhostTabs Project*  
**Base Repo:** [https://github.com/minbrowser/min](https://github.com/minbrowser/min)

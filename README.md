&lt;div align=&quot;center&quot;&gt;

# 📄 Studocu + Scribd Helper

**Phạm Đức Hiếu イケメン**







> Chrome Extension (Manifest V3) to export **Studocu** and **Scribd** documents to clean, selectable PDFs using the browser's native print engine — zero external servers, zero watermarks.

&lt;/div&gt;

---

## 📌 Overview

| Field | Details |
| :--- | :--- |
| **Extension** | **Phạm Đức Hiếu — Studocu + Scribd Helper** `v2.1.0` |
| **Platform** | Chromium-based browsers (Chrome `>= 119`, Edge, Brave) · Manifest V3 |
| **Supported Sites** | `*.studocu.com` · `*.studocu.vn` · `*.scribd.com` |
| **Core Engine** | Native Browser Print (`window.print()`) + Dynamic `@page` size matching |
| **UI & Styling** | Custom dark-teal popup (`popup.html` / `popup.css`) with SVG mascot & 4-step scroll speed control |
| **Privacy** | 100% local execution — no analytics, no telemetry, no remote uploads |

---

## ✨ Key Features

- **Native Selectable PDF Export:** Uses Chrome's built-in print pipeline so text remains selectable and searchable (`Ctrl+F`) instead of flattening pages into blurry screenshots.
- **Auto-Scroll & Lazy Hydration:**
  - **Studocu (`native-print.js`):** Incrementally scrolls through all `.page-content` nodes, forces lazy images (`loading="lazy"`) to eager-load, strips ads/menus, and measures exact page dimensions.
  - **Scribd (`content.js`):** Locates `.outer_page_container` (even inside nested iframes), hydrates `.outer_page` elements, and generates per-page `@page` rules so mixed-size documents print without clipping or blank pages.
- **4-Level Scroll Speed Control:** Choose between **Chậm (Slow)**, **Vừa (Medium)**, **Nhanh (Fast)**, and **Rất nhanh (Very Fast)** — persisted in `localStorage` for slower connections.
- **One-Click Page Restore:** Restores the original webpage DOM, scroll position, and styles immediately after printing or via the **Khôi phục trang** button.
- **Studocu Cookie Cleaner (`background.js`):** Clears `studocu` cookies and reloads the active tab with automatic popup reconnection — no need to close and reopen the popup.

---

## 🏗️ Project Structure

```text
studocu_downloader/
├── manifest.json       # Chrome Extension Manifest V3 configuration & host permissions
├── background.js       # Service worker handling Studocu cookie cleanup
├── popup.html          # Extension popup UI ("Phạm Đức Hiếu イケメン")
├── popup.css           # Dark-teal theme, range slider, animations & credit footer
├── popup.js            # Popup controller, site detection, speed persistence & frame messaging
├── native-print.js     # Studocu auto-scroll, image hydration, page measurement & print trigger
├── native-print.css    # Studocu print-isolation stylesheet (@media print)
├── content.js          # Scribd iframe/viewer detection, hydration & multi-size @page layout
├── pdf-lib.min.js      # Bundled pdf-lib utility library
└── README.md           # Project documentation
```

---

## 🚀 Installation & Usage

### Installation (Load Unpacked)

1. Clone this repository or download the latest `.zip` from [Releases](https://www.google.com/search?q=https://github.com/phamduchieu3112/studocu_downloader/releases):
   ```bash
   git clone https://github.com/phamduchieu3112/studocu_downloader.git
   ```
2. Open `chrome://extensions` in Chrome / Edge / Brave.
3. Enable **Developer mode** (top-right corner).
4. Click **Load unpacked** and select the `studocu_downloader` folder (containing `manifest.json`).

### How to Use

1. Open any document on `studocu.com`, `studocu.vn`, or `scribd.com`.
2. Click the extension icon to open the popup (the header automatically detects **Studocu → PDF** or **Scribd → PDF**).
3. Adjust the **Tốc độ cuộn** slider if your network is slow.
4. Click **♪ In PDF ♪** and wait for all pages to hydrate.
5. In the browser Print dialog, set:
   - **Destination:** `Save as PDF`
   - **Margins:** `None`
6. Click **Save**, then use **↺ Khôi phục trang** if you want to restore the webpage UI.

> **Tips:**
> - **Studocu:** If a document fails to load or hits a preview limit, click **Xóa cookie Studocu & tải lại** and run **In PDF** again.
> - **Scribd:** Scroll slightly through the document before opening the popup if the viewer hasn't initialized yet.

---

## ⚙️ Permissions

| Permission | Purpose |
| :--- | :--- |
| `activeTab`, `scripting` | Inject `native-print.js` and `native-print.css` into the active Studocu tab |
| `cookies` | Clear Studocu cookies when **Xóa cookie Studocu & tải lại** is clicked |
| `storage` | Store extension state and preferences |
| `webNavigation` | Enumerate tab frames to locate embedded Scribd viewers |
| `*.studocu.com`, `*.studocu.vn`, `*.scribd.com` | Restrict extension execution strictly to supported document domains |

---

## 🛡️ Security & Privacy

- All DOM processing, cookie clearing, and PDF rendering happen **100% locally** inside your browser.
- Zero external API calls, zero tracking scripts, and zero user data collection.
- Intended strictly for personal study and offline archival; please respect document authors' copyrights and platform terms of service.

---

## 📋 Changelog

### `v2.1.0`
- Rebranded UI to **Phạm Đức Hiếu イケメン** with author credit footer.
- Added full **Scribd** support (iframe viewer detection, lazy hydration, dynamic `@page` sizing).
- Fixed `Could not establish connection` error after clearing Studocu cookies via automatic tab-reload reconnection.

### `v2.0.0`
- Rewrote core architecture to use native browser printing (`Manifest V3`) instead of DOM unblurring.
- Added 4-level scroll speed selector, page restore, and cookie cleanup.

---

## 🔗 Author & Links

| Info | Details |
| :--- | :--- |
| **Author** | Phạm Đức Hiếu (`pdhieuuu`) |
| **Website** | [phamduchieu.site](https://phamduchieu.site) |
| **Repository** | [github.com/phamduchieu3112/studocu_downloader](https://github.com/phamduchieu3112/studocu_downloader) |
| **Email** | [phamduchieu.robotics@gmail.com](mailto:phamduchieu.robotics@gmail.com) |
| **Discord** | `pdhieuuu` |

&lt;div align=&quot;center&quot;&gt;

[](https://phamduchieu.site)
[](mailto:phamduchieu.robotics@gmail.com)
[](https://discord.com)

&lt;/div&gt;

# Technical Architecture

For developers and contributors: Under the hood of **Keka Time Capture Pro**.

---

## 🏗️ High-Level Structure

The extension follows the **Manifest V3** architecture required by modern browsers.

### Core Components

1. **Popup (UI)**
   - `popup.html`: The HTML structure of the interface.
   - `popup.js`: The "Brain". Handles data visualization, user interaction, settings logic, and communicates with the content script.
   - `style.css`: All styling, themes (CSS variables), and animations.

2. **Content Script (Data Collector)**
   - `content.js`: Injected ONLY into `*.keka.com`.
   - **Role**: Scrapes the DOM of the attendance page to extract raw data (punch times, logs).
   - **Privacy**: Does not transmit data; only sends it to `popup.js` or storage when requested.

3. **Background Service Worker**
   - `background.js`: Event handler.
   - **Role**: Manages alarms (timers), listens for installation events, and coordinates messaging (though mostly lightweight in V3).

4. **Offscreen Document**
   - `offscreen.html` / `offscreen.js`:
   - **Role**: Specifically for playing audio notifications. Manifest V3 Service Workers cannot play DOM audio, so an offscreen document handles the sound output.

---

## 🔄 Data Flow

1. **User opens Popup**: `popup.js` initializes.
2. **Request Data**: `popup.js` sends message `getAttendanceData` to `activeTab` (`content.js`).
3. **Extraction**: `content.js` parses the Keka DOM table rows.
   - Calculates hours, break times, status.
4. **Response**: `content.js` returns JSON object to `popup.js`.
5. **Processing**: `popup.js` saves to `chrome.storage.local` and calculates Progress/Stats.
6. **Rendering**: UI updates with new values.

---

## 🛠️ Stack & Libraries

- **Language**: Vanilla JavaScript (ES6+)
- **Styling**: Vanilla CSS3 (Flexbox/Grid, CSS Variables)
- **Charts**: [Chart.js](https://www.chartjs.org/) (External lib, bundled locally)
- **Build Tool**: None (Raw source). Makes it easy to audit and edit.

---

## 🔒 Security Measures

- **permissions**: Minimized to `activeTab` (for scraping) and `storage`.
- **CSP**: Content Security Policy restricts external script loading.
- **Isolation**: Content scripts run in an isolated world, separate from the page's JS.

---

[← Back to Wiki Home](Home.md)

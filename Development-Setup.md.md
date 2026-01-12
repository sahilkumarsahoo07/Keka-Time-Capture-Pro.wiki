# Development Setup

Set up your local environment to hack on **Keka Time Capture Pro**.

---

## 🛠️ Prerequisites

- **Git**: For version control.
- **Chrome/Edge Browser**: For running the extension.
- **Code Editor**: VS Code recommended.

---

## 📥 Installation

1. **Clone the Repo**
   ```bash
   git clone https://github.com/sahilkumarsahoo07/Keka-Time-Capture-Pro.git
   cd Keka-Time-Capture-Pro
   ```

2. **Open in Editor**
   ```bash
   code .
   ```

---

## 🏃 loading the Extension

Since this is a "unpacked" extension during dev:

1. Open your browser (Edge or Chrome).
2. Go to Extensions page:
   - Edge: `edge://extensions`
   - Chrome: `chrome://extensions`
3. Enable **Developer Mode** (Toggle in top right/left).
4. Click **Load Unpacked**.
5. Select the `Keka-Time-Capture-Pro` folder (the root of the repo).

✅ **Done!** The extension icon should appear.

---

## 🔄 Development Workflow

1. **Make Changes**: Edit `popup.js`, `style.css`, etc.
2. **Reload Extension**:
   - Go to Extensions page.
   - Click the 🔄 (Refresh) icon on the Keka card.
   - *Note: Changes to `popup.html`/`css` usually update instantly, but `popup.js` logic or `content.js` changes require a reload.*
3. **Test**: Open the Keka attendance page and click the extension icon.

---

[← Back to Wiki Home](Home.md)

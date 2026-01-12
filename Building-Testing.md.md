# Building & Testing

How to verify your build and prepare for release.

---

## 🧪 Testing

### Manual Testing Checklist

Run through these steps before any release:

1. **Clean Install**: Remove extension -> Load Unpacked. Does it start without errors?
2. **Data Sync**: Open Keka page -> Open Extension. Does data load?
3. **Timer**: Watch for 1 minute. Does the timer verify?
4. **Settings**: Change a theme, Close, Reopen. Did it save?
5. **Export**: Run an Excel Export. Check the file.
6. **Alerts**:
   - *Simulate Late*: Set Grace period to 0. Are you marked late?
   - *Simulate Break*: Clock out. Does status change to "On Break"?

### Debugging

- **Console Logs**: Right-click popup -> Inspect.
- **Content Script Logs**: Inspect the Keka page itself -> Console.

---

## 📦 Building for Production

Since the extension uses raw JS/HTML, "building" is mostly about packaging.

### Steps

1. **Clean Up**: Remove any `console.log` used for debugging.
2. **Update Version**:
   - Open `manifest.json`.
   - Increment `version` (e.g., `3.0` -> `3.1`).
   - Update `README.md` changelog.
3. **Zip It**:
   - Select all files in root.
   - **Exclude**: `.git`, `.vscode`, `screenshots`, `wiki`.
   - Create Archive (`keka-time-capture-pro-v3.1.zip`).

### Validation

- Upload the ZIP to [Extension validation tools](https://chrome.google.com/webstore/devconsole/) (or Edge Partner Center) to check for manifest errors before publishing.

---

[← Back to Wiki Home](Home.md)

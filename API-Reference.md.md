# API Reference

**Note**: Keka Time Capture Pro does NOT expose a public external API. This reference documents the **internal message passing API** used between extension components (`popup`, `content`, `background`).

Use this if you are contributing code.

---

## 📨 Message Passing

Communication occurs via `chrome.runtime.sendMessage` and `chrome.tabs.sendMessage`.

### 1. From Popup to Content Script

#### `getAttendanceData`
Requests a fresh scrape of the current Keka page.

- **Request**: `{ action: "getAttendanceData" }`
- **Response**:
  ```json
  {
    "status": "success",
    "data": {
      "today": { ... },     // Current day object
      "week": [ ... ],      // Array of day objects
      "month": [ ... ]      // Full month data
    }
  }
  ```

### 2. From Popup to Background

#### `playNotificationSound`
Triggers an audio alert (routed to offscreen document).

- **Request**: `{ action: "playNotificationSound", sound: "alert" }`
- **Response**: None (Fire and forget)

---

## 💾 Storage Schema

Data stored in `chrome.storage.local`.

### `settings` Object
```json
{
  "shiftHours": 8,           // Number
  "breakHours": "01:00:00",  // String HH:MM:SS
  "theme": "midnight-blue",  // String ID
  "notifications": true,     // Boolean
  "sound": "chime"           // String ID
}
```

### `appData` Object
Cached attendance data to load UI instantly before sync.
```json
{
  "lastUpdated": "ISO_Date_String",
  "today": {
    "hours": 28800000,       // Milliseconds
    "status": "Present",
    "checkIn": "10:00 AM"
  }
}
```

---

## 🧩 Data Models

### Day Object
Standard format for a single day's record.
```javascript
{
  date: "Mon, 12 Jan",
  status: "Present" | "Absent" | "Leave",
  hours: 29500000,         // Work duration in ms
  breakTime: 3600000,      // Break duration in ms
  checkIn: "09:00:00 AM",
  checkOut: "06:00:00 PM",
  isLate: false,
  isMissedSwipe: false
}
```

---

[← Back to Wiki Home](Home.md)

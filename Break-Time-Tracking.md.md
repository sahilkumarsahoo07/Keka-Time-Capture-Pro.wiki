# Break Time Tracking

Manage your breaks effectively with the **Break Time Tracker**.

---

## ☕ Overview

Taking breaks is essential for productivity, but tracking them manually is a hassle. The extension automates this by detecting when you are not working during the day.

---

## ⏱️ How It Works

### Automatic Detection

The extension calculates break time based on the gaps between your punches:

```
Break Time = Current Time - (Check In Time + Actual Work Duration)
```

OR, simply:
```
Total Time Elapsed - Work Time = Break Time
```

### Status Indicator

- **🟢 Working**: Clock is running, work time increasing.
- **🟡 On Break**: You are checked out or idle (if configured), break timer increasing.

---

## 📊 Dashboard Display

### Break Card
The dashboard features a dedicated Break card:
```
☕ BREAK
45m
Used: 45/60m
```

- **Big Number**: Total minutes spent on break today.
- **Small Text**: Usage vs. your configured allowance.

### Color Coding
- **Green**: Within limit (< 80% usage)
- **Orange**: Approaching limit (80-100% usage)
- **Red**: Exceeded limit (> 100% usage)

---

## ⚙️ Configuration

Customize your break experience in **Settings**:

### 1. Set Break Allowance
Default is 60 minutes (1 hour).
- Change to match your company policy (e.g., 30 mins, 45 mins).
- Settings > **Break Hours** > Enter `00:45:00`.

### 2. Break Notifications
Get alerted when your break is over.
- Settings > **Notifications** > Check "Break Time Warnings".

---

## 📝 Best Practices

1. **Clock Out for Breaks**: If your company requires check-out for lunch, do so. The extension will automatically switch status to "On Break".
2. **Monitor the Card**: Glance at the dashboard before extending your lunch to avoid late return.
3. **Stay Within Limits**: Use the color indicators to manage your time.

---

[← Back to Wiki Home](Home.md)

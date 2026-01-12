# Incomplete Hours Tracking

Learn how the **Incomplete Hours Tracking** feature helps you identify and manage workdays falling short of your requirements.

---

## 📉 What are "Incomplete Hours"?

An "Incomplete Day" is flagged when your recorded work hours for a specific day are less than your configured **Shift Hours** (Default: 8 hours).

Even if you are marked "Present", working less than your required limit can impact payroll or attendance records. This feature helps you spot these shortfalls instantly.

---

## ⚙️ How It Works

### The Logic

The extension compares your total effective work hours against your settings:

```
IF Status is "Present" OR "Work From Home"
AND Hours Worked < Shift Hours (e.g., 8h)
THEN Flag as "Incomplete"
```

### Configuration

You can adjust the threshold in Settings:
1. Go to **Settings** -> **Work Configuration**
2. Change **Shift Hours** (e.g., set to `9` if you work 9-hour shifts, or `4` for half-days)
3. The detection logic updates immediately.

---

## 📊 Where to See It

### 1. Analytics Dashboard

In the **Analytics** tab, there is a dedicated section:

```
⚠️ INCOMPLETE HOURS DETAILS
━━━━━━━━━━━━━━━━━━━━━━━━━━━
Fri, 09 Jan
   Target: 8h 00m
   Worked: 7h 45m
   Short by: 15m
   [██████████░] 96%
```

- **Date**: The specific day.
- **Shortage**: Exactly how much more you needed to work.
- **Progress Bar**: Visual representation of how close you were.

### 2. Count Badge

A badge on the Analytics tab header shows the total count of issues:
```
Analytics [⚠️ 2]  (1 Missed Swipe + 1 Incomplete Day)
```

---

## 📥 In Excel Export

The comprehensive Excel export includes detailed data on incomplete hours:

### Daily Details Column
A specific remark is added to the daily row:
```
Date       | Hours   | Remarks
Fri, 09 Jan| 7.45.00 | INCOMPLETE (Short by 0.15.00)
```

### Dedicated Summary Section
A separate table at the bottom of the export lists all incomplete occurrences:
```
INCOMPLETE HOURS DETAILS
Date          | Shortage
Fri, 09 Jan  | 0.15.00
```

---

## 🔧 How to Fix Issues

### 1. Verify Data
Check if the hours are genuinely low or if there was a missed punch. If the punches are wrong, it might be a "Missed Swipe" issue instead.

### 2. Regularizaion
If you actually worked the full hours but forgot to punch:
- Use Keka's **Attendance Regularization** feature to correct the time.
- Once approved and updated in Keka, the extension will remove the "Incomplete" flag upon refresh.

### 3. Leave Adjustment
If you took a half-day leave:
- Ensure the leave is recorded in Keka.
- The extension generally respects "Leave" statuses, but "Half Day" logic depends on how Keka reports the final status.

---

## 💡 Tips

*   **Check Weekly**: Review your incomplete hours every Friday to ensure you meet your weekly quota (e.g., 40 or 45 hours).
*   **Balance It Out**: If your company allows flexible timing, you might work extra the next day to cover a shortfall. The Weekly Stats "Total Hours" helps you track this balance.

---

[← Back to Wiki Home](Home.md)

# Analytics & Reports

Dive deep into your attendance data with the **Analytics** view.

---

## 📊 Overview

The Analytics dashboard provides a comprehensive look at your work habits, attendance trends, and potential issues.

**To Access:**
1. Open the extension
2. Click the **"📊 Analytics"** tab in the bottom navigation

---

## 📈 Weekly Statistics

At the top of the view, you'll see key metrics for the current week:

### Core Metrics

- **Total Hours**
  - Sum of work hours for the week
  - Example: `38h 15m`
  
- **Avg. Hours / Day**
  - Average work duration per working day
  - Helps track consistency
  - Example: `7h 45m`

- **On-Time Arrival**
  - Percentage of days you arrived within the grace period
  - Example: `80%` (4 out of 5 days)

### Weekly Navigation
- Use the **<** and **>** arrows to view past weeks
- Metrics update instantly for the selected week

---

## 📊 Daily Breakdown

A bar chart visualizes your work hours for each day of the week.

### Visuals
- **Bars**: Height represents hours worked
- **Target Line**: Dotted line showing your 8-hour goal
- **Colors**:
  - 🟢 **Green**: Met or exceeded target
  - 🟡 **Yellow**: Close to target
  - 🔴 **Red**: Significantly under target

### Interaction
- Hover over any bar to see the exact time worked (e.g., "Mon: 8h 12m")

---

## ⚠️ Issue Tracking

Two dedicated sections help you identify attendance problems:

### 1. Missed Swipes
Lists days where punch data is missing or incomplete.
- **Red Alert**: Needs immediate attention
- **Details**: Shows date and specific issue (e.g., "Missing check-out")
- [Learn more about Missed Swipes](Missed-Swipe-Detection.md)

### 2. Incomplete Hours
Lists days where you worked less than your required shift hours (default: 8h).
- **Orange Warning**: Potential shortfall
- **Shortage**: Shows exactly how much time you missed (e.g., "Short by 15m")
- **Progress Bar**: Visualizes how close you were

---

## 📅 Monthly Summary

Below the daily charts, find the aggregate data for the entire month:

- **Total Working Days**: Count of present days
- **Late Arrivals**: Total times clocked in late
- **Total Missed Swipes**: Monthly count
- **Total Overtime**: accumulated extra hours

---

## 📥 Export Options

Get your data out of the extension for backup or reporting.

### 1. 📊 Export CSV
- **Best for:** Quick spreadsheets
- **Contains:** Date, Status, Work Hours
- **Format:** Simple comma-separated values

### 2. 📄 Export JSON
- **Best for:** Developers or data analysis
- **Contains:** Raw data structure
- **Format:** JSON file

### 3. 📥 Export Excel
- **Best for:** HR reports and official records
- **Contains:** Everything (Check-in/out, breaks, remarks, etc.)
- **Format:** Detailed CSV formatted for Excel
- [View Excel Export Guide](Excel-Export-Guide.md)

---

## 💡 How to Use Analytics

### Weekly Review
Check the Analytics tab every Friday to:
1. Verify total hours for the week
2. Ensure no missed swipes
3. Check average hours

### Monthly Audit
At the end of the month:
1. Review the Monthly Summary
2. Export the Excel report for your records
3. Check for any "Incomplete Hours" patterns

---

## ❓ Common Questions

**Q: Why don't I see data for today?**
A: Today's data appears in real-time on the Dashboard. Analytics focuses on completed or in-progress days for the week.

**Q: Can I change the week start day?**
A: Currently, weeks start on Sunday. Future updates may allow customization.

**Q: Why is the chart empty?**
A: Ensure you have visited the Keka attendance page for the selected week to sync data.

---

[← Back to Wiki Home](Home.md)

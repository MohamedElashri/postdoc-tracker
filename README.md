# Postdoc Tracker Widget for SiYuan

Track My postdoc job applications process inside SiYuan notes. This replaces my manual markdown tracking file with a fully interactive dashboard.

## Features

- **Pipeline view**: "To Apply" queue before you formally apply
- **Applications table**: all tracked positions with per-field status cells (CV sent, statement sent, inquiry, reply, interview, offer, accepted)
- **Reference letters table**: track which referees have submitted letters for each position
- **Notes panel**: per-position free-text notes
- **Referees manager**: maintain your reference pool
- All data persisted as `custom-postdoc-tracker-data` on the widget block

## Status symbols

| Symbol | Meaning |
|--------|---------|
| ✅ | Done / Yes |
| ⏳ | In progress / Awaiting |
| ❌ | Not done / Rejected |
| 💬 | Contacted / Replied |
| 📅 | Scheduled |
| 🎉 | Positive outcome |
| — | Not applicable |

## Installation

1. Place `postdoc-tracker/` in `{workspace}/data/widgets/`
2. In a SiYuan note, type `/widget` and select **Postdoc Tracker**

## Token

If your SiYuan uses an API token (Settings → About), set `SIYUAN_TOKEN` at the top of `index.html`.

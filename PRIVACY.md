# Privacy Policy for TabSpine

**Effective date:** December 18, 2026

TabSpine is a minimalist Chrome vertical tab manager built to run entirely inside your browser. Your privacy is central to how TabSpine works: **we do not collect, transmit, sell, or share any personal data or browsing data.**

## 1. What Data TabSpine Accesses (Locally Only)
To provide tab management features, TabSpine accesses the following data **strictly on your device**:

- **Open tab metadata (`tabs` permission):** Tab titles, URLs, favicon URLs, tab order/index, window IDs, and pinned, audio/muted, and discarded states. This is used solely to display your open tabs, search/filter them, detect duplicate URLs, update the toolbar badge count, and perform actions you initiate (switch, close, reorder, duplicate, pin, mute, sleep, move to a new window, and undo closed tabs).
- **Saved preferences & session snapshots (`storage` permission):**
  - Theme mode, row density, and duplicate-matching preferences are stored in `chrome.storage.sync` (synced only through your own Google Chrome Sync account if enabled).
  - Named session snapshots (which include tab titles, URLs, and pinned states you explicitly choose to save) and your last window view are stored locally in `chrome.storage.local`.
- **Sidebar display (`sidePanel` permission):** Used solely to render TabSpine in Chrome's Side Panel when you open it.

## 2. Zero External Servers or Tracking
- TabSpine makes **zero** network requests to developer-controlled servers or third-party analytics/ad services.
- No cookies, analytics, telemetry, crash trackers, advertising IDs, or user accounts are used.
- Note: Chrome displays standard site favicons directly from the tab's `favIconUrl` provided by the browser.

## 3. Data Retention & Deletion
All preferences and session snapshots remain on your device (or in your personal Chrome Sync storage) until you delete a snapshot in TabSpine or uninstall the extension, which removes its local data.

## 4. Chrome Web Store Limited Use Compliance
TabSpine's use of information received from Chrome APIs adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements. TabSpine does not sell or transfer user data to third parties, does not use data for purposes unrelated to its single purpose of tab management, and does not use data to determine creditworthiness or for lending purposes.

## 5. Contact & Feedback
If you have questions about this Privacy Policy, please reach out via our support page:
[TabSpine Support & Feedback] https://forms.gle/1wBJPCzfGAvtmnH2A

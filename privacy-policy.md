# Privacy Policy - SmartBookmarkOrganizer

Effective Date: 2026-03-15
Extension Name: SmartBookmarkOrganizer
Publisher: [Your Name or Organization]
Contact: [Support Email or GitHub Issues URL]

## 1. Summary

SmartBookmarkOrganizer is a Chrome extension that helps users detect dead links, identify cold bookmarks, and quickly access frequently used bookmarks.

This extension is privacy-first:
- We do not sell user data.
- We do not transfer user data to the developer.
- We do not use personal data for advertising.
- We do not use personal data for credit or lending purposes.
- We do not run third-party analytics or tracking SDKs.

All extension data is stored locally in the user's Chrome profile, primarily via chrome.storage.local.

## 2. Information We Process

We only process data required for the extension features to work.

### 2.1 Bookmark and Related Metadata

- Bookmark title, URL, folder path, bookmark id, parent folder id
- Used to render bookmark views, detect dead links, archive dead/cold bookmarks, and support repair actions

### 2.2 Local Usage Statistics for Bookmarks

- Visit count, last visited timestamp, first seen timestamp
- Health scan status (for example: ok, dead, redirected, login_required, error)
- Local flags such as pinned, ignored, whitelist
- Used to calculate hot/cold levels and priority recommendations

### 2.3 Extension Settings and UI Preferences

- Scan interval and thresholds
- Notification preference
- New tab layout configuration
- Domain allowlists or trusted rules
- Used to persist user configuration and UI state

### 2.4 Local Backup Snapshots

- Minimal snapshot fields before move/update/delete operations
- Used for local auditability and safer recovery

## 3. What We Do Not Collect

We do not collect or upload:
- Account credentials, passwords, form inputs
- Personal identity documents
- Payment information
- Device fingerprints
- Full browsing content for analytics
- Telemetry tied to an identifiable person

## 4. How Data Is Used

Processed data is used only for core extension functionality:
- Link health checks for bookmarked URLs
- Hot/cold bookmark detection
- Bookmark organization and archive actions
- Displaying data in popup, report, options, and new tab pages

No data is used for advertising, profiling, or resale.

## 5. Data Sharing and Transfer

We do not share user data with third parties.

When health checks run, the extension sends direct network requests to the bookmarked websites themselves to determine availability. Requests are not proxied through developer servers.

## 6. Network Requests

The extension may perform:
- HEAD requests (or fallback GET requests) to bookmarked URLs for availability checks
- A connectivity pre-check request to https://www.google.com/generate_204 before full scans

These requests are technical checks for feature operation and do not send data to any developer-operated endpoint.

## 7. Chrome Permissions and Purpose

- bookmarks: Read and organize bookmarks
- history: Compute visit-based hot/cold signals for bookmarked URLs
- storage: Store settings and feature data locally
- alarms: Schedule periodic scans
- tabs: Open bookmark URLs on user action
- contextMenus: Provide quick-launch entries
- notifications: Show scan completion summaries
- host permission <all_urls>: Check availability of bookmarked URLs

## 8. Data Retention and Deletion

Data retention is local to the user's browser profile.

Users can delete data by:
- Uninstalling the extension (removes extension local storage)
- Clearing extension statistics/settings from the options page (if provided)

We do not keep a remote copy of user data.

## 9. Children's Privacy

This extension is not directed to children under 13.
We do not knowingly collect personal information from children.

## 10. Security

We apply least-privilege design for extension features and keep data local whenever possible.
No method of storage or transmission is 100% secure, but we avoid unnecessary data collection to reduce risk.

## 11. Changes to This Policy

If this policy is updated, the Effective Date will be revised.
Material changes should be reflected before or at the time of release.

## 12. Contact

For privacy questions or requests, contact:
- Support: [iamlizhiyong@outlook.com]
- Issues: [https://github.com/showpune/SmartBookmark/issues]

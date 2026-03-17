# Privacy Policy for Tably

**Last updated: March 17, 2026**

## Overview

Tably is a Chrome Extension that replaces your new tab page with a bookmark dashboard. Your privacy is important to us.

## Data Collection

Tably does **not** collect, transmit, or share any personal data with external servers.

## Data Storage

- **Bookmarks and settings** are stored locally on your device using `chrome.storage.local`.
- **Google Sync** (optional): When enabled, bookmark data (excluding cached favicon icons) is stored in `chrome.storage.sync`, which syncs across your devices via your Google account. This data is managed entirely by Chrome and Google — Tably does not operate any external servers.

## Network Requests

Tably makes the following network requests solely for favicon (site icon) resolution:

- Fetches website HTML to extract favicon URLs
- Fetches `/favicon.ico` from bookmark URLs
- Uses Google's public favicon services (`google.com/s2/favicons`, `gstatic.com/faviconV2`)

These requests are used only to display site icons and no data is collected from them.

## Permissions

- **storage**: Save bookmarks and settings locally and via Chrome Sync
- **contextMenus**: "Add to Tably" right-click menu
- **host_permissions (`<all_urls>`)**: Required for fetching favicons from any bookmarked website

## Third-Party Services

Tably does not use any analytics, tracking, or advertising services.

## Changes

We may update this policy as the extension evolves. Changes will be reflected in this document.

## Contact

For questions about this privacy policy, please open an issue at [https://github.com/polarian/tably/issues](https://github.com/polarian/tably/issues).

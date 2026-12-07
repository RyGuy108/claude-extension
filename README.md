# Task Colors for Claude

A Chrome extension for keeping chat and research tabs together in named, color-coded groups. It uses Chrome's native tab groups. You can save a set of links for later or collapse the other groups while working on one task.

## Install

Use Chrome 116 or newer. Clone or download the repository, open `chrome://extensions`, enable Developer mode, and choose **Load unpacked**. Select the folder containing [`manifest.json`](manifest.json). Pin the extension or use Alt+Shift+C (Option+Shift+C on Mac) to open it. After updating the checkout, click **Reload** on the extension's card.

## How it works

The Manifest V3 [service worker](background.js) handles Chrome tab-group operations and serializes changes so two popup requests cannot create the same group simultaneously. [The popup](popup.js) manages groups, saved collections, and focus mode. Preferences and explicitly saved URLs stay in Chrome local storage. Focus snapshots use session storage so short-lived tab group IDs are discarded across browser restarts.

Optional Claude Insights counts activity events and estimates foreground time locally. Tracking is off until enabled and does not record prompt text or page contents. See the [privacy details](PRIVACY.md) for permissions and retention.

No build or API key is needed to load the extension. To develop it, use Node.js 22+ and run `npm test` and `npm run check`.

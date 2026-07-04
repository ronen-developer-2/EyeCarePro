# Privacy Policy for EyeCare Pro

**Last Updated:** July 4, 2026

Your privacy is our highest priority. **EyeCare Pro** is designed to function with minimal, privacy-respecting data collection. This policy explains how we handle settings data, permissions, and the anonymous telemetry used to improve the extension.

## 1. Local-First Data Storage
All primary settings, preferences (such as your reminder intervals, sound profiles, and smart pausing blacklists), and your daily break counts are stored exclusively on your device. We use the standard `chrome.storage` API:
* **`chrome.storage.sync`**: Used to save settings. If you are signed into Chrome with sync enabled, these settings sync across your own devices via Google's secure sync service.
* **`chrome.storage.local`**: Used for caching and local-only configuration parameters.

We have no access to your settings, blacklists, or local data streams.

## 2. Permissions & Data Usage
EyeCare Pro requires specific browser permissions to provide its vision-health features. We follow the principle of **Least Privilege**:

- **Alarms (`alarms`)**: Used to schedule break intervals. Timing data is processed locally to trigger reminders.
- **Storage (`storage`)**: Used to save your customized preferences locally.
- **Tabs (`tabs`)**: Used exclusively for the **"Smart Pausing"** feature. The extension checks the hostname of the currently active tab against your local blacklist (e.g., streaming or meeting sites) to intelligently delay reminders. **We do not monitor, log, or transmit your browsing history.** The check happens entirely on your device in real-time, and no record of the sites you visit is kept.
- **Notifications (`notifications`)**: Used to send system-level alerts when a break is due.
- **System Display (`system.display`)**: Used to center the break popup on your active monitor.
- **Windows (`windows`)**: Used to create, display, and manage the focus of the break reminder popup window.

## 3. Anonymous Telemetry & External Requests
To help us understand usage patterns and improve EyeCare Pro, the extension transmits minimal, anonymous usage metrics:

- **Google Analytics 4 Measurement Protocol**: The extension sends basic event notifications (such as `break_completed`, `break_skipped`, and `theme_changed`) directly to Google Analytics endpoints.
- **Anonymous Identifier**: The first time the extension loads, it generates a random UUID (`clientId`) stored in your local storage. This identifier does not contain any personal information, email addresses, IP addresses, or browsing history, and is used solely to count active installations.
- **Uninstall Callback**: If you uninstall the extension, you are redirected to a feedback page hosted on our website (`https://lumie.click`) to optionally tell us why you chose to uninstall the extension.

No personal data, web page URLs, or search queries are ever collected, processed, or shared.

## 4. No Advertising & Selling of Data
We do not serve advertisements, use tracking pixels, or sell any user data to third parties. The extension is fully free with all features unlocked.

## 5. Compliance
EyeCare Pro is fully compliant with the **Chrome Web Store User Data Policy**, including the "Limited Use" requirements. We ensure that data access is limited to what is necessary to provide and improve the user-facing features of the extension.

## 6. Contact
If you have questions about this policy or our privacy practices, please contact us at **ronen.developer.2@gmail.com** or through the developer support link on the Chrome Web Store.
